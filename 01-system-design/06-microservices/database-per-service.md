# Database Per Service Pattern

---

## Nedir?

Her microservice kendi veritabanına sahip.
Diğer servisler bu DB'ye doğrudan erişemez.
Veri paylaşımı: API veya Event üzerinden.

```
[Order Service] ─────── [order-db: PostgreSQL]
[Basket Service] ─────── [basket-db: MongoDB]
[Payment Service] ─────── [payment-db: PostgreSQL]
[Restaurant Service] ─── [restaurant-db: MongoDB + Redis]

❌ Direkt DB erişim yok:
Order Service → basket-db     YASAK
Payment Service → order-db    YASAK
```

---

## Ne Zaman Kullanılır?

```
✅ Mantıklı durumlar:
- Büyük ekip, birden fazla team
- Bağımsız deploy gereksinimi
- Her service farklı DB ihtiyacı (SQL vs NoSQL)
- Domain boundary'ler net
- Scale ihtiyaçları farklı

❌ Mantıksız durumlar:
- Startup erken aşama (monolith başla!)
- Küçük ekip (3-5 kişi)
- Yüksek operational overhead kabul edilemiyor
- Complex transactional işlemler çok fazla
```

---

## Trade-offs

### Avantajlar

```
1. Bağımsızlık:
   - Her service bağımsız deploy edilir
   - Schema değişikliği diğerlerini etkilemez
   - DB down → sadece o service etkilenir

2. Teknoloji özgürlüğü:
   - Basket: MongoDB (flexible schema)
   - Order: PostgreSQL (ACID, complex query)
   - Restaurant: Redis (cache) + MongoDB (document)

3. Ölçeklenebilirlik:
   - Her DB bağımsız scale edilir
   - Basket DB yoğunsa sadece onu scale et

4. Güvenlik:
   - Servis kendi datasına erişir
   - Authorization boundary'si net
```

### Dezavantajlar

```
1. Operational Overhead:
   - N servis × DB instance = N DB yönetimi
   - Backup, monitoring, patching, her biri için

2. Maliyet:
   - Her DB instance = maliyet
   - Getir'de cost optimization RFC'leri bu yüzden önemli

3. Cross-service Query:
   - "Tüm PENDING order'ların kullanıcı bilgileri?"
   - Join yok → API call + in-memory join
   - Veya: CQRS ile read model oluştur

4. Distributed Transaction:
   - Saga pattern gerekir
   - 2PC kullanamaz
   - Eventual consistency

5. Development Complexity:
   - Her özellik için multiple service update
   - Integration test karmaşık
```

---

## Cross-Service Data İhtiyacı

```
Scenario: Order service'in kullanıcı adına ihtiyacı var

❌ Kötü: Direkt DB erişim
order_db JOIN user_db → mimari ihlal

✅ Seçenek 1: Sync API call
Order Service → GET /users/:id → User Service
Sorun: Coupling, User Service down → Order etkilenir

✅ Seçenek 2: Event-driven denormalization
User güncellendi → UserUpdatedEvent publish
Order Service dinler → kendi DB'sine user_name depolar
Artık kendi DB'sinden okur (User Service'e bağımlı değil)
Eventual consistency: user name güncellenmesi biraz gecikir

✅ Seçenek 3: CQRS Read Model
Separate read service, multiple DB'den composite view oluşturur
```

---

## Getir Örneği: Servis Birleşimi

```
Başlangıç:
[Checkout Service] → checkout-db
[Order Service]    → order-db
[Çarşı Service]    → çarşı-db

Birleşim sonrası (siz de geçtiniz):
[Order+Checkout+Çarşı] → Aynı domain, farklı bounded context

Trade-off değerlendirmesi:
- Operational overhead azaldı
- Deployment koordinasyonu azaldı
- Ekip büyüklüğüne göre doğru karar
- Veri tutarlılığı kolaylaştı
```

---

## Mülakat Soruları

**S: Database per service her zaman doğru mu?**
C: Hayır. Startup'ta monolith + single DB başla.
   Ekip büyüdükçe, domain'ler netleştikçe, farklı scale ihtiyaçları
   ortaya çıkınca ayrıştır. Erken optimizasyon anti-pattern.

**S: Cross-service transaction nasıl yaparsın?**
C: 2PC kullanma (blocking, availability düşer).
   Saga pattern (choreography veya orchestration) kullan.
   Eventual consistency'yi kabul et.
   Compensating transaction'larla tutarlılık sağla.

**S: Her service ayrı DB ise join nasıl yaparsın?**
C: Event-driven denormalization (tercihli).
   API composition (birden fazla API call → in-memory join).
   CQRS read model (pre-joined data bir read DB'sinde).
   Trade-off: consistency vs. coupling vs. complexity.

**S: Shared database mi yoksa per-service database mi?**
C: Shared DB:
   - Basit, join kolay, transaction kolay
   - Ama: tek schema → tüm ekipler aynı DB'ye bağlı → bağımlılık
   Per-service DB:
   - Bağımsızlık, esneklik, ölçeklenebilirlik
   - Ama: operational overhead, eventual consistency
   Karar: Ekip boyutu, domain complexity, operational maturity.
