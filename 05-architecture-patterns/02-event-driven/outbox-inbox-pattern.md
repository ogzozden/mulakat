# Outbox & Inbox Pattern

Distributed sistemlerde "DB kaydet + event publish et" atomik değildir.
Bu patternlar bu sorunu çözer.

---

## Problem: Dual Write

```
❌ Naif yaklaşım:
1. DB'ye kaydet        ← başarılı
2. Kafka'ya publish et ← CRASH → event kayboldu!

veya:
1. Kafka'ya publish et ← başarılı
2. DB'ye kaydet        ← CRASH → event gönderildi ama DB'de yok!
```

---

## Çözüm 1: Transactional Outbox Pattern

```
[Order Service]
    │
    ├── BEGIN TRANSACTION
    │   ├── orders tablosuna INSERT
    │   └── outbox tablosuna INSERT (event payload)
    └── COMMIT
         │
         ▼
    [Message Relay / CDC]
    Outbox tablosunu poll eder veya CDC (Debezium) ile dinler
         │
         ▼
    Kafka'ya publish eder
         │
         ▼
    outbox kaydını PROCESSED olarak işaretler
```

### Outbox Tablosu

```sql
CREATE TABLE outbox (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    aggregate_type VARCHAR(50) NOT NULL,  -- 'Order', 'Payment'
    aggregate_id   VARCHAR(50) NOT NULL,  -- orderId
    event_type     VARCHAR(100) NOT NULL, -- 'OrderCreated'
    payload        JSONB NOT NULL,
    created_at     TIMESTAMP DEFAULT NOW(),
    processed_at   TIMESTAMP,
    status         VARCHAR(20) DEFAULT 'PENDING'  -- PENDING, PROCESSED, FAILED
);
```

### Spring Boot Implementasyonu

```java
@Service
@Transactional  // Aynı transaction içinde!
public class OrderService {

    private final OrderRepository orderRepository;
    private final OutboxRepository outboxRepository;

    public Order createOrder(CreateOrderRequest request) {
        // 1. Order kaydet
        Order order = orderRepository.save(new Order(request));

        // 2. Outbox'a event kaydet (AYNI TRANSACTION)
        OutboxEvent event = OutboxEvent.builder()
            .aggregateType("Order")
            .aggregateId(order.getId().toString())
            .eventType("OrderCreated")
            .payload(objectMapper.writeValueAsString(order))
            .build();
        outboxRepository.save(event);

        return order;  // Transaction commit → her ikisi de kaydedildi
    }
}

// Ayrı bir Scheduler - Outbox'ı poll eder
@Scheduled(fixedDelay = 100)  // Her 100ms
@Transactional
public void processOutbox() {
    List<OutboxEvent> pending = outboxRepository.findByStatus("PENDING");
    for (OutboxEvent event : pending) {
        kafkaTemplate.send(event.getEventType(), event.getPayload());
        event.setStatus("PROCESSED");
        event.setProcessedAt(Instant.now());
        outboxRepository.save(event);
    }
}
```

### CDC ile (Debezium - Daha Robust)

```
PostgreSQL WAL → Debezium → Kafka

Avantaj:
- Poll yerine gerçek zamanlı
- Outbox tablosundaki her değişiklik yakalanır
- Service kodunda scheduler yok
```

---

## Çözüm 2: Inbox Pattern (Idempotent Consumer)

**Problem:** At-least-once delivery → aynı mesaj iki kez gelebilir.

```
❌ Naif yaklaşım:
Payment Service → "payment-refunded" event
Finance Service → 2 kez consume → 2 kez iade!
```

```
✅ Inbox Pattern:
Mesaj gelir → inbox tablosunda messageId var mı? → Varsa: skip
                                                  → Yoksa: işle + kaydet
```

### Inbox Tablosu

```sql
CREATE TABLE inbox (
    message_id  VARCHAR(100) PRIMARY KEY,  -- Kafka offset veya UUID
    topic       VARCHAR(100) NOT NULL,
    consumed_at TIMESTAMP DEFAULT NOW()
);
```

### Implementasyon

```java
@KafkaListener(topics = "payment-refunded")
@Transactional
public void handlePaymentRefunded(ConsumerRecord<String, String> record) {
    String messageId = record.topic() + "-" + record.partition() + "-" + record.offset();

    // Idempotency check
    if (inboxRepository.existsById(messageId)) {
        log.info("Already processed: {}", messageId);
        return;
    }

    // İşle
    PaymentRefundedEvent event = objectMapper.readValue(record.value(), PaymentRefundedEvent.class);
    refundService.completeRefund(event.getRefundId());

    // Inbox'a kaydet (AYNI TRANSACTION)
    inboxRepository.save(new InboxMessage(messageId, record.topic()));
}
```

---

## Hangi Pattern Ne Zaman?

| Durum | Pattern |
|-------|---------|
| DB kaydet + event publish et | Outbox |
| Aynı event iki kez işlenmesin | Inbox |
| Her ikisi birlikte | Outbox (producer) + Inbox (consumer) |
| Event sayısı az, basit sistem | Sadece Outbox yeterli |

---

## Getir Gerçek Senaryosu

```
Order Refund akışında:
- Order Service: Outbox ile "order-refund-requested" publish eder
- Refund Service: Inbox ile duplicate check yapar
- Payment Service: Inbox ile duplicate check yapar (ödeme iadesi kritik!)
```

---

## Mülakat Soruları

**S: Outbox pattern olmadan ne olur?**
C: Dual write problemi. DB'ye kaydedilir ama crash sonrası event
   kaybolur. Consumer event'i hiç görmez. Tutarsızlık oluşur.

**S: Outbox pattern at-least-once guarantee sağlar, exactly-once değil.
   Bunu nasıl handle edersin?**
C: Consumer tarafında Inbox pattern ile idempotency. messageId unique
   constraint → duplicate processing imkansız.

**S: Debezium vs Polling hangisi daha iyi?**
C: Debezium daha efektif (WAL-based, gerçek zamanlı). Polling daha
   basit ama lag var ve DB'yi meşgul eder. Production'da Debezium tercih.

**S: Outbox tablosu büyürse ne yaparsın?**
C: PROCESSED kayıtları TTL ile sil (partition by created_at).
   Ya da archive tablosuna taşı.
