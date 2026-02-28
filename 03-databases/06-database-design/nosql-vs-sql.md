# NoSQL vs SQL — Seçim Kriterleri

---

## Karar Çerçevesi (3 Soru)

```
1. Data modeli nasıl?
   ├── Complex relations, joins → SQL
   └── Simple lookup, nested doc → NoSQL

2. Consistency ihtiyacı?
   ├── Strong (finans, stok) → SQL / DynamoDB strongly consistent
   └── Eventual kabul → NoSQL

3. Query pattern'ı nasıl?
   ├── Complex joins, range query, aggregation → SQL
   └── ID ile fetch + update, document okuma → NoSQL
```

---

## SQL (PostgreSQL)

**Ne zaman:**
- ACID transaction kritik (ödeme, muhasebe)
- Complex join'ler gerekli (raporlama)
- Şema stabil ve iyi tanımlı
- Strong consistency şart

**Getir örneği:** Finance, Order (arşiv öncesi)

### ACID Detayları

```
A — Atomicity
    "Ya hep ya hiç"
    A hesabından 100₺ çık, B hesabına 100₺ gir.
    Crash olursa ikisi de geri alınır.

C — Consistency
    Transaction sonrası data valid kalır.
    Stok negatife düşemez (check constraint).

I — Isolation
    Eşzamanlı transaction'lar birbirini görmez.
    İki kullanıcı aynı stoğu aynı anda alamaz.
    Isolation levels:
    ├── READ UNCOMMITTED (dirty read var)
    ├── READ COMMITTED (default)
    ├── REPEATABLE READ
    └── SERIALIZABLE (en güçlü, en yavaş)

D — Durability
    Commit → disk'e yazıldı. Elektrik gitse bile data kaybolmaz.
    WAL (Write-Ahead Log) ile sağlanır.
```

### PostgreSQL Lock Stratejileri

```java
// Optimistic Lock — Yüksek throughput, retry gerekir
@Entity
public class Product {
    @Version
    private Long version;  // Hibernate otomatik yönetir
}

// Kullanımı:
// UPDATE products SET stock=stock-1, version=6
//   WHERE id=? AND version=5
// Etkilenen satır 0 → OptimisticLockException → retry

// Pessimistic Lock — Düşük throughput, deadlock riski
@Lock(LockModeType.PESSIMISTIC_WRITE)
@Query("SELECT p FROM Product p WHERE p.id = :id")
Optional<Product> findByIdForUpdate(@Param("id") Long id);
// SELECT ... FOR UPDATE → row kilitlenir

// Atomic Update — En iyi seçenek
@Modifying
@Query("UPDATE Product p SET p.stock = p.stock - 1 " +
       "WHERE p.id = :id AND p.stock > 0")
int decrementStock(@Param("id") Long id);
// Etkilenen satır 0 → stok tükendi
```

---

## NoSQL — MongoDB

**Ne zaman:**
- Flexible schema (sık değişiyor)
- Document bazlı okuma (joinsize)
- High write throughput
- Horizontal scale ihtiyacı

**Getir örneği:** Basket (40GB, 20M kayıt), Audit log

### Document Model Avantajı

```javascript
// SQL'de 3 join:
// orders + order_items + products

// MongoDB'de tek document:
{
    _id: ObjectId("..."),
    orderId: "ORD-12345",
    userId: "USR-456",
    items: [
        { productId: "P1", name: "Burger", price: 75, qty: 2 },
        { productId: "P2", name: "Kola", price: 15, qty: 1 }
    ],
    totalAmount: 165,
    status: "DELIVERED",
    createdAt: ISODate("2024-01-15"),
    expiresAt: ISODate("2024-02-15")  // TTL Index ile
}
```

### Atomik Update (Stok)

```javascript
const result = await db.collection("products").findOneAndUpdate(
    { _id: productId, stock: { $gte: 1 } },  // Koşul: stok > 0
    { $inc: { stock: -1 } },                   // Atomik azalt
    { returnDocument: "after" }
);

if (!result.value) {
    throw new Error("Stok tükendi");
}
```

### TTL Index

```javascript
// TTL Index — expiresAt geçince otomatik sil
db.baskets.createIndex(
    { expiresAt: 1 },
    { expireAfterSeconds: 0 }
);

// Getir'de basket'lar 30 gün sonra otomatik siliniyor
// 90M eski kayıt → TTL implementasyonu → 40GB tasarruf
```

---

## BASE (NoSQL Consistency Modeli)

```
BA — Basically Available
     Availability öncelikli. Bazı node'lar down olsa bile
     sistem cevap vermeye devam eder.

S  — Soft State
     Data geçici olarak outdated olabilir.
     Replica'dan okuyorsan lag olabilir.

E  — Eventually Consistent
     Tüm node'lar sonuçta aynı data'ya ulaşır.
     MongoDB'de readConcern ile kontrol edilir:
     ├── "local" (default): Primary'den oku, hızlı, stale olabilir
     ├── "majority": Majority node'dan oku, daha güvenli
     └── "linearizable": En güçlü, en yavaş
```

---

## Diğer DB Tipleri

### Redis (Cache + Data Structure Store)

```java
// String — Session, simple cache
redisTemplate.opsForValue().set("session:" + userId, token, 1, TimeUnit.HOURS);

// Hash — Object cache
redisTemplate.opsForHash().put("user:" + userId, "name", "Ali");

// Sorted Set — Leaderboard, rate limiting
redisTemplate.opsForZSet().add("leaderboard", userId, score);

// List — Queue, activity feed
redisTemplate.opsForList().rightPush("notifications:" + userId, notification);

// Pub/Sub — Real-time events
redisTemplate.convertAndSend("bid-updates", newBidEvent);
```

### DynamoDB

```
Ne zaman:
- Single-digit ms latency şart (P99 < 5ms)
- Serverless, managed istiyorsun
- Access pattern belirli (Key-Value veya Range query)
- Auto-scaling kritik

Dezavantaj:
- Complex query yok (scan pahalı)
- Access pattern'ı önceden bilmen gerekir
- Join yok

Getir: Bazı read-heavy lookup tablolarında DynamoDB kullanılıyor
```

### Cassandra

```
Ne zaman:
- Çok yüksek write throughput (IoT, log, time-series)
- Multi-region replication
- Linear horizontal scale

Dezavantaj:
- Eventual consistency (tunable)
- Read'ler write'tan yavaş
- Data modeling çok spesifik (query-first approach)
```

---

## Seçim Matrisi

| İhtiyaç | DB |
|---------|-----|
| ACID + Complex Join | PostgreSQL |
| Flexible schema + High write | MongoDB |
| Sub-ms latency + Cache | Redis |
| Serverless + Auto-scale | DynamoDB |
| Time-series data | InfluxDB / TimescaleDB |
| Graph relations | Neo4j |
| Write-heavy + Linear scale | Cassandra |
| Full-text search | Elasticsearch |

---

## Mülakat Soruları

**S: Basket için MongoDB seçiminin sebebi?**
C: Basket içeriği dinamik (farklı item tipleri), sık değişen schema,
   nested document okuma (tek query), TTL desteği, yüksek write.
   PostgreSQL ile join'ler gerekir, schema sık migrate edilir.

**S: 400M order kaydı var, performans nasıl?**
C: Index optimizasyonu, partitioning, archiving. PENDING/ACTIVE
   order'lar hot table'da, eski order'lar archive tablosunda.
   Cold data S3'e taşındı. Bu inisiyatifi lead ettim.

**S: Read replica ne zaman kullanırsın?**
C: Read-heavy workload'da primary'yi yormamak için. Reporting query'leri,
   analytics read'leri replica'dan. Stale data kabul edilebilir durumda.

**S: Deadlock'u nasıl önlersin?**
C: Lock sırası tutarlı olsun. Transaction süreleri kısa olsun.
   Birden fazla tablo lock yerine bağımsız adımlara böl.
   `@Transactional(timeout=5)` ile timeout ekle.
   PostgreSQL: `SET lock_timeout = '5s'`
