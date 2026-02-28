# Hızlı Referans Cheat Sheet

---

## Back of Envelope Hesaplamalar

```
Powers of 1000:
1 KB  = 10^3  bytes
1 MB  = 10^6  bytes
1 GB  = 10^9  bytes
1 TB  = 10^12 bytes
1 PB  = 10^15 bytes

Zaman:
1 gün = ~10^5 saniye (86,400 ≈ 100,000)
1 yıl = ~3 × 10^7 saniye

Hızlı hesap:
1M req/gün → 1M/10^5 = ~10 req/s
10M req/gün → ~100 req/s
100M req/gün → ~1000 req/s (1K req/s)
1B req/gün → ~10K req/s

Veri boyutu kestirimi:
UUID: 16 bytes
Timestamp: 8 bytes
Typical row: 100-500 bytes
Image (compressed): 100KB-1MB
Tweet: ~300 bytes
```

---

## CAP Theorem

```
C — Consistency   (her node aynı data'yı görür)
A — Availability  (her request cevap alır)
P — Partition Tolerance (ağ bölünmesi toleransı)

Network partition gerçek hayatta oluyor → P şart
Yani seçim: CP veya AP

CP: PostgreSQL, MongoDB (majority), HBase
    - Partition'da availability düşer
    - Finans, stok için uygun

AP: Cassandra, DynamoDB (default), CouchDB
    - Partition'da eventual consistency
    - High availability öncelikli

NOT: Modern sistemler "mostly available" + "tunable consistency"
```

---

## DB Seçim Hızlı Kılavuz

```
Strong ACID + Complex Join → PostgreSQL
Flexible schema + High Write → MongoDB
Sub-ms + Cache → Redis
Serverless + Auto-scale → DynamoDB
Linear Write Scale → Cassandra
Time-series → InfluxDB / TimescaleDB
Full-text search → Elasticsearch
Graph → Neo4j
```

---

## Message Queue Seçim

```
Kafka:
✅ Event streaming, high throughput
✅ Replay (event sourcing)
✅ Multiple consumer groups
✅ Exactly-once (idempotent producer + transactional)
❌ Karmaşık setup
❌ Message ordering sadece partition içinde

RabbitMQ:
✅ Complex routing (topic, headers, fanout)
✅ Priority queue
✅ Daha kolay setup
❌ Replay yok (message siliniyor)
❌ Yüksek throughput'ta Kafka kadar iyi değil

SQS:
✅ Managed, serverless
✅ AWS entegrasyonu
✅ FIFO guarantee
❌ Replay yok
❌ Max 256KB message

Ne zaman hangisi:
- Event streaming, replay → Kafka
- Task queue, complex routing → RabbitMQ
- AWS ecosystem, serverless → SQS
```

---

## Resilience Pattern Özeti

```
Timeout        → Stuck thread'leri önle
Retry          → Geçici hatalar (transient failures)
Circuit Breaker → Cascading failure'ı önle
Bulkhead       → Thread pool izolasyonu
DLQ           → Poison pill mesajları izole et
Fallback       → Graceful degradation
```

---

## Saga Pattern

```
Choreography:
- Merkezi koordinatör yok
- Servisler event yayar, dinler
- Loose coupling
- Debug zor
- Az servis için iyi

Orchestration:
- Merkezi koordinatör (Step Functions)
- Akış görünür
- Debug kolay
- Uzun akışlar için iyi
```

---

## Kubernetes Hızlı Özet

```
HPA:
- CPU/Memory %70 → scale out
- min/max replica
- Rolling update: maxSurge=%20, maxUnavailable=%10

Secret: Vault → runtime inject (manifestlerde saklanmaz)
Tag: dev=commit-hash, prod=semantic version
Deploy: GitOps → ArgoCD
Debug: K9s
```

---

## CI/CD Pipeline Sırası

```
1. Lint + Type check
2. Security (Gitleaks, SonarQube)
3. Unit test (%80+ coverage)
4. Integration test
5. Build Docker image
6. Push to ECR (commit hash tag)
7. Manifest repo güncelle → ArgoCD deploy eder
```

---

## ACID vs BASE

```
ACID (SQL):
- Atomicity: ya hep ya hiç
- Consistency: valid state korunur
- Isolation: transaction'lar birbirini görmez
- Durability: commit = kalıcı

BASE (NoSQL):
- Basically Available: yüksek availability
- Soft State: geçici stale data
- Eventually Consistent: sonuçta tutarlı
```

---

## OOP Principles Özet

```
Encapsulation: Private field, public method
Inheritance: Base class → Subclass (abstract getMaxQuantity())
Polymorphism: Aynı interface, farklı davranış
Abstraction: Ne yapıldığı değil, ne yapıldığı

SOLID:
S - Single Responsibility: bir class, bir iş
O - Open/Closed: extension için açık, modification için kapalı
L - Liskov Substitution: subclass, parent yerine geçebilir
I - Interface Segregation: küçük interface'ler
D - Dependency Inversion: abstraction'a bağlan
```

---

## Sistem Tasarımı Adımları

```
1. Functional Requirements (feature'lar)
2. Scale (MAU, DAU, req/s)
3. Non-Functional (consistency, availability, latency)
4. API Design
5. Core Entities / Data Model
6. High Level Design
7. Deep Dive (interviewer'ın odaklandığı alan)

Önemli sorular:
- Read heavy mi, write heavy mi?
- Strong consistency mi, eventual mi?
- Latency target (P99 < Xms)?
- Global mi, single region mi?
```

---

## Monitoring Sinyal Hiyerarşisi

```
1. Error rate spike → Anlık müdahale
2. Latency artışı (P99) → Araştır
3. Queue depth artışı → Consumer problemi?
4. Business metric düşüşü → Feature problemi?

Debug sırası:
1. Son deployment var mı? → Rollback?
2. External dependency (payment gateway) sorun mu?
3. K9s → Pod health, resource usage
4. DB → Slow query, connection pool
5. Log → Stack trace, correlation ID ile akış
```
