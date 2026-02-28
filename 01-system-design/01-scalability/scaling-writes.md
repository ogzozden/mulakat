# Scaling Writes Pattern

Yüksek yazma yükünü handle etme stratejileri.
Adım adım: önce basitten karmaşığa.

---

## Problem: Write Yükü Artıyor

Örnek senaryo: POS entegrasyonu — binlerce POS cihazı aynı anda veri yolluyor.
Ya da: Her sipariş için ETA güncellemesi → saniyede binlerce update.

---

## Adım 1: Vertical Scaling

```
Mevcut server'ı güçlendir.
CPU: 8 core → 32 core
RAM: 32GB → 256GB
SSD: NVMe ekle

Artı:
- Basit, hızlı
- Application değişmez

Eksi:
- Limit var (tek makine)
- Pahalı
- Single point of failure
```

**Ne zaman yeter:** Küçük-orta ölçek. 100k write/gün gibi.

---

## Adım 2: Doğru DB Seçimi

```
Yüksek write throughput için:

Cassandra:
- Append-only log yapısı
- LSM Tree (Log-Structured Merge Tree)
- Write: bellekte tutulur, toplu disk yazısı
- P99 write latency < 5ms
- Trade-off: read yavaş (SSTables merge gerekir)

MongoDB:
- WiredTiger storage engine
- Journal-based write
- Write concern ayarlanabilir

PostgreSQL:
- COPY command ile bulk insert
- Partitioning ile hot/cold ayrımı
- Unlogged tables (crash-unsafe ama çok hızlı) — geçici data için
```

---

## Adım 3: Sharding (Horizontal Scaling)

### Horizontal Sharding (Row-based)

```
Satırları böl → farklı DB'lere dağıt

orderId % 4:
├── Shard 0: orderId 0, 4, 8, 12...
├── Shard 1: orderId 1, 5, 9, 13...
├── Shard 2: orderId 2, 6, 10, 14...
└── Shard 3: orderId 3, 7, 11, 15...

Shard key seçimi kritik!
- Yüksek cardinality (az tekrar)
- Even distribution (hot shard sorunu yok)
- Query pattern ile uyumlu (cross-shard join yok)
```

### Vertical Sharding (Column-based)

```
Sütunları böl → farklı servislere/tablolara al

orders tablosu çok büyüdü:
├── orders (core): id, userId, status, createdAt
├── order_details: orderId, items[], address
└── order_metrics: orderId, eta, deliveryTime, rating

Getir örneği:
- Ana order datası MongoDB'de
- ETA değeri önce ayrı collection → sonra Redis'e taşındı
```

---

## Adım 4: Queue ile Write Buffering

```
❌ Direct Write (burst'te DB yükü):
POS Cihazları ──▶ API ──▶ DB (10k req/s = 10k write/s)

✅ Queue ile:
POS Cihazları ──▶ API ──▶ Queue ──▶ Consumer ──▶ DB
                                    (controlled rate)

⚠️ Önemli:
Queue sadece PEAK'leri için.
Kronik yavaşlığı çözmez — problemi maskeler.
Queue dolmaya devam ederse: root cause bul.
```

---

## Adım 5: Load Shedding

```
Sistem yük altında — bazı işlemleri at.

Örnek: ETA güncellemesi
- Her 10 saniyede bir güncelleniyor
- Yük altında: Her 30 saniyede güncelle
- Aşırı yük: Update'i at (eski ETA göster)
- Kullanıcı etkisi: minimal (ETA zaten tahmini)

Load Shedding kriterleri:
✅ At: Günlük olmayan metric update
✅ At: Cache invalidation (TTL expire olunca güncellenir)
✅ At: Analytics event (biraz kaybedebilirsin)
❌ Atma: Ödeme işlemi
❌ Atma: Stok güncelleme
❌ Atma: Order status değişimi
```

---

## Adım 6: Batch Writing

```java
// Tek tek yazmak yerine batch:

// ❌ Kötü: N ayrı SQL
orders.forEach(order -> orderRepository.save(order));

// ✅ İyi: Batch insert
@Modifying
@Query("INSERT INTO orders VALUES ...")
void batchInsert(List<Order> orders);

// Spring Data JPA batch
@Repository
public interface OrderRepository extends JpaRepository<Order, Long> {
    // application.properties:
    // spring.jpa.properties.hibernate.jdbc.batch_size=50
    // spring.jpa.properties.hibernate.order_inserts=true
}

// JDBC batch (en hızlı)
jdbcTemplate.batchUpdate(
    "INSERT INTO orders (id, status, user_id) VALUES (?, ?, ?)",
    orders,
    50,
    (ps, order) -> {
        ps.setLong(1, order.getId());
        ps.setString(2, order.getStatus());
        ps.setLong(3, order.getUserId());
    }
);
```

---

## Adım 7: Hot Key Problemi ve Çözümü

```
Problem: Çok popüler bir ürün → tek shard aşırı yük

Rehashing (Consistent Hashing):
- Yeni shard ekle
- Dual-write: hem eski hem yeni shard'a yaz
- Read: önce yeni shard, yoksa eski
- Migration tamamlanınca eski shard'dan oku kesil

Hot Key Splitting:
product1Likes → product1Likes-0, product1Likes-1, product1Likes-2
Write: random suffix seç
Read: hepsini oku, topla

Getir örneği:
- Çok popüler restoran → Hot key
- Redis'te shard splitting ile çözüldü
```

---

## Özet: Ne Zaman Ne Kullan?

```
Write yükü artıyor
    │
    ├── İlk adım: Vertical scale (hızlı çözüm)
    │
    ├── DB yanlış seçilmişse: DB değiştir (Cassandra/MongoDB)
    │
    ├── Peak'ler var: Queue ekle (buffer)
    │
    ├── Veri büyüdü: Sharding
    │
    ├── Bazı write'lar önemsiz: Load shedding
    │
    ├── Çok sayıda küçük write: Batch
    │
    └── Hot key: Key splitting / replica
```

---

## Mülakat Soruları

**S: Resharding sırasında downtime olmadan nasıl geçiş yaparsın?**
C: Dual-write. Hem eski hem yeni shard'a yaz. Read'leri yeni shard'a
   yönlendir (yoksa eski). Migration tamamlanınca eski shard'ı kapat.

**S: Sharding vs Read Replica farkı?**
C: Read Replica sadece read yükünü dağıtır. Sharding hem read hem write
   yükünü dağıtır. Write bottleneck varsa Read Replica yetmez.

**S: Queue ne zaman yük sorununu çözmez?**
C: Kronik yavaşlıkta. Queue dolmaya devam ederse consumer yetişmiyor.
   Root cause: DB yavaş, business logic ağır, consumer az.
   Queue sadece peak absorb eder, sistemik sorunu çözmez.
