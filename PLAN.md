# Backend Developer Mülakat Hazırlık Müfredatı
> Gerçek production deneyimi + teorik derinlik

---

## Hedef Profil

Getir Yemek'te 3.5 yıl:
- Checkout → Order + Checkout + Çarşı → Zone ekipleri
- Payment entegrasyonları, high-scale optimizasyonlar
- Kotlin/Java + Node.js + Kafka + MongoDB + PostgreSQL

Hedef: Trendyol seviyesi sistem tasarımı + Spring Boot derinliği

---

## Klasör Yapısı

```
ty-çalışma/
├── 00-fundamentals/
│   ├── 01-solid-principles/       ← OOP + SOLID (gerçek kod örnekleriyle)
│   ├── 02-design-patterns/        ← GoF + Enterprise patterns
│   ├── 03-clean-code/             ← Code review pratikleri
│   └── 04-complexity-analysis/    ← Big O, Back-of-Envelope
│
├── 01-system-design/
│   ├── 01-scalability/            ← Scaling Writes Pattern, Sharding
│   ├── 02-availability-reliability/ ← CAP Theorem, SLA
│   ├── 03-caching/                ← Redis stratejileri
│   ├── 04-load-balancing/
│   ├── 05-api-design/             ← REST, gRPC, SSE
│   ├── 06-microservices/          ← Communication patterns
│   └── 07-case-studies/           ← Auction, Cache, URL Shortener, Reserve-Pay-Order
│
├── 02-spring-boot/
│   ├── 01-core-concepts/          ← IoC, AOP, Bean Lifecycle, @Autowired
│   ├── 02-spring-data-jpa/        ← N+1, Transactions, Locks, Optimistic/Pessimistic
│   ├── 03-spring-security/        ← JWT, OAuth2
│   ├── 04-spring-cloud/           ← Config, Eureka, Gateway, Circuit Breaker
│   ├── 05-testing/                ← Unit, Integration, TDD pratiği
│   └── 06-performance-tuning/     ← Connection pooling, async, caching
│
├── 03-databases/
│   ├── 01-relational-postgresql/  ← ACID, Transactions, Locks, Indexing
│   ├── 02-nosql-mongodb/          ← Document model, aggregation, TTL
│   ├── 03-caching-redis/          ← Data structures, eviction, pub/sub
│   ├── 04-time-series-influxdb/
│   ├── 05-graph-neo4j/
│   └── 06-database-design/        ← SQL vs NoSQL seçim kriterleri
│
├── 04-message-queues/
│   ├── 01-kafka/                  ← Partitions, consumer groups, exactly-once
│   ├── 02-rabbitmq/               ← Exchanges, routing, CloudAMQP → AWS migration
│   ├── 03-redis-streams/
│   └── 04-comparison-scenarios/   ← Kafka vs RabbitMQ vs SQS ne zaman?
│
├── 05-architecture-patterns/
│   ├── 01-monolith-vs-microservices/
│   ├── 02-event-driven/           ← Outbox, Inbox pattern
│   ├── 03-cqrs-event-sourcing/
│   ├── 04-saga-pattern/           ← Choreography (Order Refund örneği) + Orchestration
│   ├── 05-hexagonal-ddd/          ← DDD aggregate, value object, bounded context
│   └── 06-resilience-patterns/    ← Circuit Breaker, Retry, DLQ, Timeout
│
├── 06-devops/
│   ├── 01-docker-kubernetes/      ← HPA, Rolling Update, Vault, K9s
│   ├── 02-ci-cd/                  ← GitOps, ArgoCD, Bitbucket Pipeline
│   └── 03-monitoring-observability/ ← New Relic, CloudWatch, Opsgenie
│
└── 07-interview-prep/
    ├── 01-system-design-cases/    ← Soru + cevap yapısı
    ├── 02-common-questions/       ← Davranışsal + teknik
    └── 03-cheat-sheets/           ← Hızlı referans
```

---

## Öğrenme Önceliği

| Öncelik | Konu | Neden |
|---------|------|-------|
| 🔴 Kritik | `05-architecture-patterns` | En çok sorulan, en derin bilgi gerektirir |
| 🔴 Kritik | `01-system-design/07-case-studies` | Her mülakatta var |
| 🔴 Kritik | `03-databases/06-database-design` | Trade-off soruları |
| 🟡 Yüksek | `04-message-queues` | Kafka/Rabbit deneyimin var, derinleştir |
| 🟡 Yüksek | `02-spring-boot` | Trendyol Java-heavy |
| 🟢 Orta | `06-devops` | GitOps deneyimin var, formalize et |
| 🟢 Orta | `00-fundamentals` | Biliyorsun, tazeleme |

---

## İçerik Kaynakları

- Gerçek Getir production deneyimi (notlardan)
- Trendyol engineering blog: [engineering.trendyol.com]
- Netflix Tech Blog, Meta Engineering
- bytebytego.com (system design görseller)
- Excalidraw diyagramları: `.excalidraw` dosyalarını excalidraw.com'da aç
