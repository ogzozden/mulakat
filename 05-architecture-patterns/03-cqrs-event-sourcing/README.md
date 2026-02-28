# CQRS & Event Sourcing

---

## CQRS (Command Query Responsibility Segregation)

Read ve Write operasyonlarını ayır.

```
Geleneksel (CRUD):
[API] ──▶ [Service] ──▶ [Single DB]
                              ↑
                         Hem read hem write

CQRS:
[Command API] ──▶ [Command Handler] ──▶ [Write DB]
                                              │
                                        Event publish
                                              │
[Query API]  ◀── [Query Handler]  ◀── [Read DB] ← Projection
```

---

## Neden CQRS?

```
Problem 1: Read ve Write'ın farklı gereksinimleri var
  Write: Validation, business rule, transaction
  Read: Join, aggregation, farklı format

Problem 2: Scale asimetrisi
  Read: 100x daha fazla (çoğu sistemde)
  Write: Az ama kritik

CQRS ile:
  Write DB: PostgreSQL (ACID, normalized)
  Read DB: MongoDB/Elasticsearch (denormalized, fast query)
  Her biri bağımsız scale
```

---

## Implementasyon

```java
// Command (Write side)
public record CreateOrderCommand(
    Long userId,
    Long basketId,
    PaymentMethod paymentMethod
) {}

@Component
public class CreateOrderCommandHandler {
    private final OrderRepository writeRepo;
    private final EventBus eventBus;

    public OrderId handle(CreateOrderCommand command) {
        Order order = Order.create(command);  // Domain aggregate
        writeRepo.save(order);
        order.pullEvents().forEach(eventBus::publish);
        return order.getId();
    }
}

// Query (Read side)
public record OrderSummaryQuery(Long userId, int page, int size) {}

@Component
public class OrderSummaryQueryHandler {
    private final OrderReadRepository readRepo;  // Ayrı read model

    public Page<OrderSummaryDTO> handle(OrderSummaryQuery query) {
        return readRepo.findSummariesByUserId(
            query.userId(),
            PageRequest.of(query.page(), query.size())
        );
    }
}

// Read Model (Denormalized)
// JOIN edilmiş, optimize edilmiş
@Document(collection = "order_summaries")
public class OrderSummary {
    private String orderId;
    private String userId;
    private String restaurantName;   // Join edilmiş
    private List<String> itemNames;  // Flatten edilmiş
    private BigDecimal totalAmount;
    private String status;
    private Instant createdAt;
}
```

---

## Projection (Read Model Güncelleme)

```java
// Event gelince read model güncellenir
@Component
public class OrderSummaryProjection {

    @EventHandler
    public void on(OrderCreatedEvent event) {
        OrderSummary summary = OrderSummary.builder()
            .orderId(event.getOrderId())
            .userId(event.getUserId())
            .restaurantName(restaurantService.getName(event.getRestaurantId()))
            .status("PENDING")
            .createdAt(event.getTimestamp())
            .build();
        readRepo.save(summary);
    }

    @EventHandler
    public void on(OrderDeliveredEvent event) {
        readRepo.updateStatus(event.getOrderId(), "DELIVERED");
    }
}
```

---

## Event Sourcing

State yerine event'leri sakla.
Her event DB'ye append edilir (değiştirilemez).
Güncel state = tüm event'lerin replay'i.

```
Geleneksel:
orders table: { id, status: "DELIVERED", updatedAt: ... }
Geçmiş? Bilinmiyor.

Event Sourcing:
order_events table:
  { id:1, type: "OrderCreated",    timestamp: T1, payload: {...} }
  { id:2, type: "PaymentReceived", timestamp: T2, payload: {...} }
  { id:3, type: "OrderConfirmed",  timestamp: T3, payload: {...} }
  { id:4, type: "OrderDelivered",  timestamp: T4, payload: {...} }

Güncel state = T1 + T2 + T3 + T4 olaylarını apply et
```

### Event Sourcing Implementasyonu

```java
// Event Store
public class Order {
    private OrderId id;
    private OrderStatus status;
    private List<DomainEvent> uncommittedEvents = new ArrayList<>();

    // Static factory — Event oluşturur
    public static Order create(CreateOrderCommand cmd) {
        Order order = new Order();
        order.apply(new OrderCreatedEvent(OrderId.generate(), cmd.userId()));
        return order;
    }

    public void confirmPayment(PaymentId paymentId) {
        apply(new PaymentReceivedEvent(this.id, paymentId));
        apply(new OrderConfirmedEvent(this.id));
    }

    // Apply: State güncelle
    private void apply(DomainEvent event) {
        handle(event);
        uncommittedEvents.add(event);
    }

    private void handle(OrderCreatedEvent event) {
        this.id = event.getOrderId();
        this.status = OrderStatus.PENDING;
    }

    private void handle(OrderConfirmedEvent event) {
        this.status = OrderStatus.CONFIRMED;
    }

    // Replay: Event'lerden state reconstruct
    public static Order reconstitute(List<DomainEvent> events) {
        Order order = new Order();
        events.forEach(order::handle);
        return order;
    }
}

// Event Store Repository
@Repository
public class EventStoreOrderRepository {
    private final EventStore eventStore;

    public void save(Order order) {
        List<DomainEvent> events = order.pullUncommittedEvents();
        eventStore.append(order.getId().toString(), events);
    }

    public Order findById(OrderId id) {
        List<DomainEvent> events = eventStore.load(id.toString());
        return Order.reconstitute(events);  // Replay
    }
}
```

---

## Snapshot (Event Sourcing Optimizasyonu)

```
Problem: 1000 event → Her okumada 1000 event replay → yavaş!

Çözüm: Snapshot (belirli aralıkta state'i kaydet)
  Event 1-100 → Snapshot (state-100)
  Event 101-200 → Snapshot (state-200)

Okuma:
  En son snapshot yükle (state-200)
  201-250 arası event'leri apply et
  → Sadece 50 event replay!
```

---

## CQRS + Event Sourcing Karşılaştırma

```
Event Sourcing:
✅ Tam audit trail (ne zaman ne oldu)
✅ Event replay (hata sonrası yeniden işle)
✅ Temporal query (dünkü state neydi?)
✅ CQRS ile doğal uyum
❌ Kompleks
❌ Event schema evolution zor
❌ Snapshot gerekebilir (performans)

CQRS (Event Sourcing olmadan):
✅ Read/Write bağımsız scale
✅ Eventual consistency kabul edilebilir
❌ Eventual consistency lag (write → read DB sync)

Ne zaman hangisi:
Simple API: CRUD yeterli
Read/Write asimetrisi: CQRS
Audit + Replay + Temporal: Event Sourcing
```

---

## Getir Bağlantısı

```
CQRS benzeri kullanım:
- Order status → Write DB (PostgreSQL)
- Order analytics → Read model (separate aggregation)
- Basket → MongoDB (write) + Redis (read cache)

Event Sourcing:
- Order status geçmişi (her status change event olarak)
- Payment event log (audit amaçlı)
- Kafka event'leri de bir nevi event store
```

---

## Mülakat Soruları

**S: CQRS'i ne zaman kullanırsın?**
C: Read ve Write modelleri diverge ettiğinde.
   Read: complex join, denormalize view. Write: validation, business rule.
   Read çok yoğunsa → read DB'yi bağımsız scale et.
   Dezavantaj: Eventual consistency → "az önce yazdım ama göremiyorum"
   senaryosu. Kullanıcıya beklenti yönetimi.

**S: Event Sourcing'de schema değişikliği nasıl yapılır?**
C: Upcaster: Eski event'i yeni schema'ya dönüştür.
   Event versioning: OrderCreatedV1, OrderCreatedV2.
   Asla eski event'leri silme/değiştirme (immutable).
   Forward compatibility: Yeni field opsiyonel, default değerli.

**S: CQRS'de write ve read DB sync gecikirse?**
C: Eventual consistency lag. Genellikle < 1 saniye.
   Kullanıcı "Order submitted" → Read DB henüz güncel değil.
   Çözüm: UI'da "sipariş alındı" mesajı göster (command sonucu).
   Polling veya WebSocket ile query result güncellenir.
   Ya da: Write DB'den immediate read (kritik durum için).
