# Availability & Reliability — CAP Theorem

---

## CAP Theorem

Distributed sistem üçünü birden veremez, en fazla ikisini seçebilirsin.

```
C — Consistency
    Her node aynı anda aynı datayı görür.
    Read → her zaman en güncel write'ı görür.

A — Availability
    Her request cevap alır (başarı veya hata).
    Cevabın en güncel data olması garantisi yok.

P — Partition Tolerance
    Ağ bölünmesi (network partition) olsa bile sistem çalışmaya devam eder.
    İki node birbirini göremeyebilir, ama sistem ayakta.
```

### Neden P vazgeçilmez?

```
Network partition gerçek hayatta oluyor.
Switch arızası, kablo kopması, datacenter bağlantısı...

Distributed sistemde P'den vazgeçmek = tek node'lu sistem
= distributed değil!

Gerçek seçim: C veya A (P'yi elimine edemezsin)
```

---

## CP Sistemler

```
Partition anında: Consistency'yi korumak için Availability'den taviz.
→ Bazı request'ler hata alır (timeout veya error)

Örnekler:
- PostgreSQL, MySQL (RDBMS)
- HBase
- MongoDB (writeConcern: majority)
- Zookeeper (koordinasyon için)

Ne zaman CP:
- Finans: Para transferi ($100 gönderildi → alındı mı?)
- Stok: Aynı ürün iki kez satılmamalı
- Authentication: Kullanıcı session'ı tutarlı olmalı
```

---

## AP Sistemler

```
Partition anında: Availability'yi korumak için Consistency'den taviz.
→ Stale data dönebilir (eventually consistent)

Örnekler:
- Cassandra
- DynamoDB (default)
- CouchDB
- Amazon S3
- DNS

Ne zaman AP:
- Social media: Beğeni sayısı biraz eski olabilir
- E-commerce: Ürün görüntüleme sayısı gecikebilir
- Search index: Yeni ürün birkaç saniye sonra görünür
- Restaurant tag: Birkaç saniye eski versiyon gösterilir (Getir)
```

---

## Gerçek Hayat: PACELC

CAP sadece partition anını anlatır. PACELC daha gerçekçi:

```
Partition varken:     A vs C seçimi (CAP)
Normal operasyonda:   Latency vs Consistency seçimi

P → A → E → L
        ↓   ↓
        C
```

```
Örnek: DynamoDB
- Partition varken: Availability öncelik (AP)
- Normal'de: Low Latency öncelik (Eventually Consistent reads hızlı)
- Strongly Consistent reads: daha yavaş ama güncel

Örnek: PostgreSQL
- Partition varken: Consistency (CP)
- Normal'de: Latency vs Isolation Level seçimi
  SERIALIZABLE: yavaş ama tutarlı
  READ COMMITTED: hızlı, bazı anomaliler
```

---

## Availability Metrics

### SLA / SLO / SLI

```
SLA (Service Level Agreement): Müşteriyle yapılan anlaşma
    "Sistem %99.9 available olacak"

SLO (Service Level Objective): İç hedef
    "%99.95 availability hedefliyoruz"

SLI (Service Level Indicator): Ölçülen gerçek değer
    "Geçen ay %99.97 availability sağladık"
```

### Downtime Hesaplama

```
Yıllık izin verilen downtime:

%99     (2 nines):   3.65 gün/yıl
%99.9   (3 nines):   8.76 saat/yıl
%99.99  (4 nines):   52.6 dakika/yıl   ← Çoğu production hedef
%99.999 (5 nines):   5.26 dakika/yıl   ← Kritik sistemler
%99.9999(6 nines):   31.5 saniye/yıl   ← Çok nadir gerekli
```

### Availability Hesaplama

```
Seri bileşenler (her ikisi çalışmalı):
A = A1 × A2
Örn: %99.9 × %99.9 = %99.8 → Availability düştü!

Paralel bileşenler (en az biri çalışmalı):
A = 1 - (1 - A1) × (1 - A2)
Örn: 1 - (0.001 × 0.001) = 1 - 0.000001 = %99.9999

→ Redundancy ile availability artar!
→ Tek DB yerine Primary + 2 Replica
```

---

## Reliability Patterns

### Health Check

```java
// Spring Boot Actuator
// /actuator/health → {"status": "UP"}

// Custom health check
@Component
public class DatabaseHealthIndicator implements HealthIndicator {
    private final DataSource dataSource;

    @Override
    public Health health() {
        try (Connection connection = dataSource.getConnection()) {
            connection.createStatement().execute("SELECT 1");
            return Health.up().build();
        } catch (Exception e) {
            return Health.down()
                .withDetail("error", e.getMessage())
                .build();
        }
    }
}
```

### Readiness vs Liveness

```
Liveness Probe: "Uygulama canlı mı?"
- Hayır → Pod'u kill et ve restart et
- Evet → Devam et

Readiness Probe: "Uygulama trafik almaya hazır mı?"
- Hayır → Load balancer'dan çıkar (traffic gönderme)
- Evet → Trafiği gönder

Startup sırasında:
Readiness FAIL → LB'den çıkar → DB bağlantısı kurulunca UP

Aşırı yük sırasında:
Readiness FAIL → LB'den çıkar → yük düşünce UP
Liveness OK → Pod ölmez (sadece trafik kesilir)
```

```yaml
# Kubernetes
livenessProbe:
  httpGet:
    path: /actuator/health/liveness
    port: 8080
  initialDelaySeconds: 30
  periodSeconds: 10
  failureThreshold: 3

readinessProbe:
  httpGet:
    path: /actuator/health/readiness
    port: 8080
  initialDelaySeconds: 10
  periodSeconds: 5
  failureThreshold: 3
```

### Graceful Shutdown

```java
// Spring Boot - uygulama kapanırken mevcut requestleri bitir
// application.properties:
server.shutdown=graceful
spring.lifecycle.timeout-per-shutdown-phase=30s

// Bu süre içinde:
// - Yeni request kabul etmez
// - Mevcut request'ler tamamlanır
// - Kafka consumer'lar commit eder
// - DB connection'lar kapanır
```

---

## Mülakat Soruları

**S: Checkout için CP mi AP mi seçersin?**
C: Hybrid. Ödeme ve stok için CP (tutarlılık kritik — aynı stok
   iki kez satılmasın). Restoran görüntüleme, ETA için AP (birkaç
   saniyelik stale data kabul edilebilir, hız öncelikli).

**S: %99.99 availability nasıl sağlanır?**
C: Redundancy: her component için birden fazla instance.
   Health check + load balancer (fail olan instance'tan trafik çek).
   Graceful shutdown (deploy'da request kaybı yok).
   Circuit breaker (downstream fail olunca fallback).
   Multi-AZ deployment (datacenter bazında izolasyon).

**S: Bir service'in SLA'sı %99.9, diğerinin %99.9. İkisi seri bağlıysa?**
C: %99.9 × %99.9 = %99.8. Availability düşer.
   Çözüm: Cache, async decoupling, fallback.
   Mümkünse bağımlılığı async hale getir (event-driven).
