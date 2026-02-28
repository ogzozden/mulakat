# Design Patterns

GoF (Gang of Four) patterns — Backend'de gerçekten kullanılanlar.

---

## Creational Patterns

### Factory Method / Abstract Factory

```java
// Kullanım: Nesne yaratma kararını runtime'a bırak
// Checkout örneği: ItemFactory
public class ItemFactory {
    public static Item create(ItemData data) {
        if (VasItem.isVasItem(data.getCategoryId(), data.getSellerId())) {
            return new VasItem(data);
        }
        if (DigitalItem.isDigitalCategory(data.getCategoryId())) {
            return new DigitalItem(data);
        }
        return new DefaultItem(data);
    }
}

// Spring'de: Abstract Factory
// NotificationFactory → EmailNotification, SMSNotification, PushNotification
public interface NotificationFactory {
    Notification create(NotificationType type);
}
```

### Builder

```java
// Kullanım: Çok parametreli nesne yaratımında
// Lombok @Builder
@Builder
public class OrderRequest {
    private Long userId;
    private List<OrderItem> items;
    private Address deliveryAddress;
    private PaymentMethod paymentMethod;
    private String promoCode;
    private Instant scheduledAt;
}

// Kullanım:
OrderRequest request = OrderRequest.builder()
    .userId(123L)
    .items(items)
    .deliveryAddress(address)
    .paymentMethod(PaymentMethod.CREDIT_CARD)
    .build();

// Spring'de: UriComponentsBuilder, MockMvcRequestBuilders
```

### Singleton

```java
// Spring @Service/@Component → Singleton scope (default)
// Thread-safe, Spring yönetir

// Kendi Singleton'ın (dikkat: Spring dışında):
public class ConfigurationManager {
    private static volatile ConfigurationManager instance;

    private ConfigurationManager() {}

    public static ConfigurationManager getInstance() {
        if (instance == null) {
            synchronized (ConfigurationManager.class) {
                if (instance == null) {
                    instance = new ConfigurationManager();
                }
            }
        }
        return instance;
    }
}
// Double-checked locking + volatile → thread-safe
```

---

## Structural Patterns

### Adapter

```java
// Kullanım: Uyumsuz interface'leri birbirine bağla
// External API response → Internal domain model

// External payment gateway'in döndürdüğü
public class StripePaymentResponse {
    private String charge_id;
    private String payment_status;
    private long amount_received;
}

// Bizim domain modelimiz
public class PaymentResult {
    private String transactionId;
    private PaymentStatus status;
    private Money amount;
}

// Adapter
@Component
public class StripePaymentAdapter {
    public PaymentResult adapt(StripePaymentResponse response) {
        return PaymentResult.builder()
            .transactionId(response.getCharge_id())
            .status(mapStatus(response.getPayment_status()))
            .amount(Money.ofCents(response.getAmount_received()))
            .build();
    }

    private PaymentStatus mapStatus(String stripeStatus) {
        return switch (stripeStatus) {
            case "succeeded" -> PaymentStatus.SUCCESS;
            case "pending" -> PaymentStatus.PENDING;
            default -> PaymentStatus.FAILED;
        };
    }
}
```

### Decorator

```java
// Kullanım: Mevcut davranışı değiştirmeden özellik ekle
// Spring: @Cacheable, @Transactional birer decorator

// Manuel decorator
public interface OrderRepository {
    Order save(Order order);
    Optional<Order> findById(Long id);
}

// Cache decorator
public class CachedOrderRepository implements OrderRepository {
    private final OrderRepository delegate;
    private final Cache<Long, Order> cache;

    @Override
    public Optional<Order> findById(Long id) {
        return Optional.ofNullable(
            cache.get(id, key -> delegate.findById(key).orElse(null))
        );
    }
}

// Logging decorator
public class LoggingOrderRepository implements OrderRepository {
    private final OrderRepository delegate;

    @Override
    public Order save(Order order) {
        log.info("Saving order: {}", order.getId());
        Order saved = delegate.save(order);
        log.info("Saved order: {}", saved.getId());
        return saved;
    }
}
```

### Facade

```java
// Kullanım: Karmaşık sistemi basit interface arkasına sakla

// OrderFacade: Birden fazla service'i koordine eder
@Service
@RequiredArgsConstructor
public class OrderFacade {
    private final BasketService basketService;
    private final PaymentService paymentService;
    private final InventoryService inventoryService;
    private final NotificationService notificationService;

    // Client sadece bunu çağırır, detayları bilmez
    public OrderConfirmation checkout(Long basketId, PaymentRequest paymentReq) {
        Basket basket = basketService.getAndValidate(basketId);
        inventoryService.reserve(basket.getItems());
        PaymentResult payment = paymentService.charge(paymentReq);
        Order order = orderService.create(basket, payment);
        notificationService.sendConfirmation(order);
        return OrderConfirmation.from(order);
    }
}
```

### Proxy

```java
// Kullanım: Lazy loading, access control, logging
// Spring AOP → @Transactional, @Cacheable aslında Proxy

// Virtual Proxy (Lazy loading)
public class LazyOrderDetails implements OrderDetails {
    private final Long orderId;
    private OrderDetails loaded;  // Lazy

    @Override
    public List<OrderItem> getItems() {
        if (loaded == null) {
            loaded = orderRepository.findWithItemsById(orderId);
        }
        return loaded.getItems();
    }
}
```

---

## Behavioral Patterns

### Strategy

```java
// Kullanım: Algoritmaları değiştirilebilir yap
// Ödeme stratejileri, fiyatlama, sıralama

public interface DiscountStrategy {
    Money calculate(Basket basket);
}

@Component
public class PercentageDiscount implements DiscountStrategy {
    private final BigDecimal percent;
    public Money calculate(Basket basket) {
        return basket.getTotal().multiply(percent).divide(BigDecimal.valueOf(100));
    }
}

@Component
public class FlatDiscount implements DiscountStrategy {
    private final Money amount;
    public Money calculate(Basket basket) {
        return amount;
    }
}

@Component
public class BuyXGetYDiscount implements DiscountStrategy {
    public Money calculate(Basket basket) {
        // Her 2 al 1 bedava mantığı
    }
}

// Runtime'da strateji seç:
@Service
public class PricingService {
    public Money applyPromotion(Basket basket, Promotion promo) {
        DiscountStrategy strategy = promo.getStrategy();  // DI ile inject
        return strategy.calculate(basket);
    }
}
```

### Observer / Event-Driven

```java
// Kullanım: Bir event'te birden fazla işlem tetikle
// Spring Events = Observer Pattern implementasyonu

// Event
public class OrderCreatedEvent {
    private final Order order;
}

// Publisher (Observable)
@Service
public class OrderService {
    private final ApplicationEventPublisher eventPublisher;

    public Order createOrder(CreateOrderRequest req) {
        Order order = orderRepository.save(new Order(req));
        eventPublisher.publishEvent(new OrderCreatedEvent(order));  // broadcast
        return order;
    }
}

// Observers (ayrı class'larda, decouple)
@Component
public class NotificationListener {
    @EventListener
    public void onOrderCreated(OrderCreatedEvent event) {
        smsService.send(event.getOrder());
    }
}

@Component
public class AnalyticsListener {
    @EventListener
    @Async  // Ayrı thread'de
    public void onOrderCreated(OrderCreatedEvent event) {
        analyticsService.track(event.getOrder());
    }
}
```

### Template Method

```java
// Kullanım: Algoritmanın iskeletini tanımla, detayları subclass'a bırak

public abstract class PaymentProcessor {

    // Template method — değişmez iskelet
    public final PaymentResult process(PaymentRequest request) {
        validate(request);
        PaymentResult result = doProcess(request);  // abstract — subclass implement
        audit(result);
        notify(result);
        return result;
    }

    protected abstract PaymentResult doProcess(PaymentRequest request);

    // Opsiyonel override
    protected void validate(PaymentRequest request) {
        if (request.getAmount().isNegative()) throw new InvalidAmountException();
    }

    private void audit(PaymentResult result) { /* ortak */ }
    private void notify(PaymentResult result) { /* ortak */ }
}

@Component
public class CreditCardProcessor extends PaymentProcessor {
    @Override
    protected PaymentResult doProcess(PaymentRequest request) {
        // Credit card specific logic
        return stripeClient.charge(request);
    }
}
```

### Command

```java
// Kullanım: İşlemi nesneye kapsülle (undo, queue, retry)

public interface Command<T> {
    T execute();
    void undo();
}

public class ReserveTicketCommand implements Command<Reservation> {
    private final TicketService ticketService;
    private final Long ticketId;
    private Reservation reservation;

    @Override
    public Reservation execute() {
        reservation = ticketService.reserve(ticketId);
        return reservation;
    }

    @Override
    public void undo() {
        if (reservation != null) {
            ticketService.cancel(reservation.getId());
        }
    }
}

// Saga Orchestrator aslında Command pattern kullanır:
// Her adım bir Command → başarısızsa undo zinciri
```

### Chain of Responsibility

```java
// Kullanım: İsteği zincir boyunca işle
// Spring Security Filter Chain, Servlet Filter

public abstract class OrderValidator {
    private OrderValidator next;

    public OrderValidator setNext(OrderValidator next) {
        this.next = next;
        return next;
    }

    public void validate(Order order) {
        doValidate(order);
        if (next != null) next.validate(order);
    }

    protected abstract void doValidate(Order order);
}

public class StockValidator extends OrderValidator {
    protected void doValidate(Order order) {
        order.getItems().forEach(item -> {
            if (!stockService.isAvailable(item)) throw new OutOfStockException();
        });
    }
}

public class PaymentValidator extends OrderValidator {
    protected void doValidate(Order order) {
        if (!paymentService.canCharge(order.getTotalAmount())) {
            throw new InsufficientFundsException();
        }
    }
}

// Zinciri kur:
OrderValidator chain = new StockValidator();
chain.setNext(new PaymentValidator())
     .setNext(new DeliveryZoneValidator());
chain.validate(order);
```

---

## Mülakat Soruları

**S: En çok kullandığın design pattern?**
C: Strategy — ödeme stratejileri, discount hesaplama, notification.
   Observer/Event — servisler arası decoupling (Spring Events veya Kafka).
   Factory — item tiplerine göre doğru nesne yaratımı.

**S: Design pattern mi, yoksa simple code mu?**
C: Pattern'ı sadece gerektiğinde kullan. "Pattern hunger" anti-pattern.
   3 satır kod için Factory yazmak overkill.
   Complex business logic + multiple variants → pattern değer katar.

**S: Decorator vs Proxy farkı?**
C: Decorator: aynı interface, yeni özellik ekler (davranış zenginleştirme).
   Proxy: aynı interface, erişim kontrolü (lazy load, security, logging).
   Spring AOP ikisi için de Proxy kullanır.
