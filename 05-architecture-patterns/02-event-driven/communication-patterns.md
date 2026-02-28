# Microservice Communication Patterns

---

## 3 Temel Pattern

### 1. Request-Response (Sync)

```
[Order Service] ──HTTP/gRPC──▶ [Finance Service]
                ◀─────────────
```

**Ne zaman:** Anında cevap gerektiğinde (kullanıcı bekliyor)
**Örnek:** Order → Finance: "Bu tutarı tahsil edebilir miyim?"

**Avantajlar:**
- Basit
- Anında feedback
- Debugging kolay

**Dezavantajlar:**
- Coupling yüksek
- Finance down → Order da fail
- Doğru timeout'lar yoksa → Cascading Failure

```java
// RestTemplate ile
try {
    FinanceResponse response = restTemplate.postForObject(
        "http://finance-service/validate",
        orderRequest,
        FinanceResponse.class
    );
} catch (ResourceAccessException e) {
    // Timeout veya connection error
    throw new DownstreamServiceException("Finance service unavailable");
}
```

---

### 2. Message Queue (Async Command)

```
[Order Service] ──publish──▶ [Queue] ──consume──▶ [Notification Service]
```

**Yapı:** Command-oriented. "Bunu yap" diyorsun.
**Örnek:** Order created → Notification Service'e "SMS gönder" komutu

**Avantajlar:**
- Decoupling (producer queue'ya yazar, consumer'ı bilmez)
- Load leveling (burst traffic queue'da bekler)
- Producer down olsa da mesaj güvende

**Dezavantajlar:**
- Latency (mesaj biraz bekler)
- Eventual consistency
- Hata durumunda retry/DLQ mekanizması gerekir

```java
// Spring AMQP ile RabbitMQ
@Service
public class OrderService {
    private final RabbitTemplate rabbitTemplate;

    public void createOrder(Order order) {
        // Kaydet
        orderRepository.save(order);
        // Notification'a command gönder
        rabbitTemplate.convertAndSend(
            "order.exchange",
            "order.created",
            new OrderCreatedEvent(order.getId())
        );
    }
}
```

---

### 3. Event-Driven (Async Broadcast)

```
[Payment Service] ──publish──▶ [Kafka Topic: payment-completed]
                                    │
                     ┌──────────────┼──────────────┐
                     ▼              ▼              ▼
              [Order Service] [Promo Service] [Analytics Service]
```

**Yapı:** Fact-oriented. "Şu oldu" diyorsun.
**Örnek:** "Ödeme tamamlandı" → Kim ilgileniyorsa dinlesin.

**Avantajlar:**
- Maximum decoupling (publisher listener'larını bilmez)
- Future-proof (yeni servis ekle, publisher değişmez)
- Broadcasting (birden fazla consumer)
- Extensibility

**Dezavantajlar:**
- Latency
- Eventual consistency
- Event schema versioning zor
- Debug/trace zor (Distributed tracing gerekir)

```java
// Spring Kafka ile
@Service
public class PaymentService {
    private final KafkaTemplate<String, PaymentCompletedEvent> kafkaTemplate;

    public void processPayment(Payment payment) {
        // Outbox ile birlikte kullan!
        paymentRepository.save(payment);

        PaymentCompletedEvent event = new PaymentCompletedEvent(
            payment.getId(),
            payment.getOrderId(),
            payment.getAmount()
        );
        kafkaTemplate.send("payment-completed", payment.getOrderId(), event);
    }
}
```

---

## Karşılaştırma Tablosu

| Özellik | Request-Response | Message Queue | Event-Driven |
|---------|-----------------|---------------|--------------|
| Coupling | Yüksek | Orta | Düşük |
| Latency | Düşük | Orta | Orta |
| Consistency | Strong | Eventual | Eventual |
| Debugging | Kolay | Orta | Zor |
| Scalability | Orta | Yüksek | Yüksek |
| Use Case | Kullanıcı bekliyor | Command, task | Broadcast, fact |

---

## Gerçek Sistemde Kombinasyon

```
Kullanıcı sipariş oluşturur
    │
    ▼ SYNC (kullanıcı bekliyor)
[Checkout Service] ──HTTP──▶ [Payment Service]
    │                              │
    │ Payment OK                   │ publish event (ASYNC)
    │                              ▼
    │                    [payment-completed topic]
    │                         │         │
    │                         ▼         ▼
    │                  [Order Svc]  [Promo Svc]
    │
    ▼ ASYNC (kullanıcıya "sipariş alındı" göster)
[Notification Queue] → SMS/Push
```

**Hybrid yaklaşım:** Kullanıcıya anında feedback için sync,
arka plan işlemleri için async.

---

## Mülakat Soruları

**S: Microservice'ler arasında hangi iletişim yöntemini seçersin?**
C: Trade-off'lara göre:
   - Kullanıcı bekliyor + anında cevap → Sync
   - Bağımsız işlem, load spike var → Queue
   - Birden fazla servis dinleyecek → Event-driven
   Çoğu zaman hybrid kullanırız.

**S: Sync çağrıda bağımlı servis down olursa?**
C: Circuit Breaker + Fallback. Down servis için cached data veya
   degraded mode. Cascade failure'ı önlemek için timeout kritik.

**S: Async sistemde bir şeyin gerçekleştiğini nasıl anlarsın?**
C: Event consume edildi mi → consumer log. Event'in işlenip
   işlenmediği → Saga state machine veya status field.
   Kullanıcıya polling veya WebSocket/SSE ile bildir.
