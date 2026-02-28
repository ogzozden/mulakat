# SOLID Principles — Gerçek Kod Örnekleriyle

---

## S — Single Responsibility Principle

> "Bir class'ın değişmesi için tek bir sebep olmalı"

```java
// ❌ Kötü: OrderService her şeyi yapıyor
@Service
public class OrderService {
    public Order createOrder(CreateOrderRequest request) {
        // Order validasyon
        // Order kaydetme
        // Email gönderme
        // SMS gönderme
        // Log yazma
        // Analytics event push
        // Fatura oluşturma
    }
}
// Fatura formatı değişirse OrderService değişir.
// Email template değişirse OrderService değişir.
// Her değişiklik risk → test yeniden yazılır

// ✅ İyi: Sorumluluklar ayrı
@Service
public class OrderService {
    private final OrderValidator validator;
    private final OrderRepository repository;
    private final OrderEventPublisher eventPublisher;

    public Order createOrder(CreateOrderRequest request) {
        validator.validate(request);
        Order order = repository.save(new Order(request));
        eventPublisher.publish(new OrderCreatedEvent(order));
        return order;
    }
}

@Service
public class NotificationService {
    public void handleOrderCreated(OrderCreatedEvent event) {
        emailService.send(event);
        smsService.send(event);
    }
}

@Service
public class InvoiceService {
    public Invoice createInvoice(OrderCreatedEvent event) { ... }
}
```

---

## O — Open/Closed Principle

> "Genişlemeye açık, değiştirmeye kapalı"

```java
// ❌ Kötü: Yeni ödeme tipi → mevcut kodu değiştir
public class PaymentProcessor {
    public void process(Payment payment) {
        if (payment.getType() == PaymentType.CREDIT_CARD) {
            processCreditCard(payment);
        } else if (payment.getType() == PaymentType.SODEXO) {
            processSodexo(payment);
        }
        // Yeni tip eklemek → bu if-else'e dokunmak gerekiyor!
    }
}

// ✅ İyi: Polimorfizm ile genişlet, dokunma
public interface PaymentStrategy {
    PaymentResult process(Payment payment);
    PaymentType getType();
}

@Component
public class CreditCardStrategy implements PaymentStrategy {
    public PaymentResult process(Payment payment) { ... }
    public PaymentType getType() { return PaymentType.CREDIT_CARD; }
}

@Component
public class SodexoStrategy implements PaymentStrategy {
    public PaymentResult process(Payment payment) { ... }
    public PaymentType getType() { return PaymentType.SODEXO; }
}

// Yeni ödeme tipi → sadece yeni class ekle
@Component
public class MasterpassStrategy implements PaymentStrategy { ... }

@Service
public class PaymentProcessor {
    private final Map<PaymentType, PaymentStrategy> strategies;

    public PaymentProcessor(List<PaymentStrategy> strategyList) {
        strategies = strategyList.stream()
            .collect(Collectors.toMap(PaymentStrategy::getType, s -> s));
    }

    public PaymentResult process(Payment payment) {
        PaymentStrategy strategy = strategies.get(payment.getType());
        return strategy.process(payment);
    }
}
```

---

## L — Liskov Substitution Principle

> "Subclass, parent yerine geçebilmeli"

```java
// ❌ Kötü: Override precondition'ı güçlendiriyor
public class Rectangle {
    protected int width, height;
    public void setWidth(int w) { this.width = w; }
    public void setHeight(int h) { this.height = h; }
    public int area() { return width * height; }
}

public class Square extends Rectangle {
    @Override
    public void setWidth(int w) {
        this.width = w;
        this.height = w;  // ← LSP ihlali! setHeight beklentisi bozuldu
    }
}

// Client kod:
void testArea(Rectangle r) {
    r.setWidth(5);
    r.setHeight(4);
    assert r.area() == 20;  // Square için FAIL! (25 döner)
}

// ✅ İyi: Ortak interface, farklı implementasyon
public interface Shape {
    int area();
}
public class Rectangle implements Shape { ... }
public class Square implements Shape { ... }
```

---

## I — Interface Segregation Principle

> "Client, kullanmadığı method'lara bağlı olmamalı"

```java
// ❌ Kötü: Büyük interface
public interface OrderRepository {
    Order save(Order order);
    Optional<Order> findById(Long id);
    List<Order> findAll();
    void delete(Long id);
    List<Order> generateMonthlyReport();  // ← Repository'ye ait mi?
    void archiveOldOrders();              // ← Repository'ye ait mi?
}

// ✅ İyi: Küçük, odaklı interface'ler
public interface OrderRepository {
    Order save(Order order);
    Optional<Order> findById(Long id);
}

public interface OrderQueryRepository {
    List<Order> findAll();
    List<Order> findByUserId(Long userId);
}

public interface OrderReportRepository {
    List<Order> generateMonthlyReport();
}

// Her class sadece ihtiyacı olanı implement eder
```

---

## D — Dependency Inversion Principle

> "High-level module, low-level module'e bağlanmamalı. İkisi de abstraction'a bağlanmalı."

```java
// ❌ Kötü: High-level (OrderService) concrete class'a bağlı
public class OrderService {
    private MySQLOrderRepository repository;  // Concrete!
    // MySQL → PostgreSQL geçince OrderService değişir

    public OrderService() {
        this.repository = new MySQLOrderRepository();  // new = tight coupling
    }
}

// ✅ İyi: Interface'e bağlı
public class OrderService {
    private final OrderRepository repository;  // Abstraction!

    // Constructor injection → DI framework inject eder
    public OrderService(OrderRepository repository) {
        this.repository = repository;
    }
    // Test'te: new OrderService(new MockOrderRepository())
    // Prod'da: new OrderService(new JpaOrderRepository())
}
```

---

## Checkout Gerçek Örneği — OOP Prensipleri

```
Item (Abstract Base) ← Abstraction
    │
    ├── DefaultItem  ← getMaxQuantity() = 10, VAS item içerir
    ├── DigitalItem  ← getMaxQuantity() = 5, category validasyon
    └── VasItem      ← getMaxQuantity() = 10, seller validasyon

Encapsulation:
- _quantity protected, increaseQuantity() ile erişim
- increaseQuantity() içinde business rule: max quantity check

Polymorphism:
- totalPrice: DefaultItem VAS fiyatları da ekler, DigitalItem basit hesap

Open/Closed:
- Yeni item tipi: yeni class ekle, Item değişmez
- ItemFactory'ye minimal ekleme
```

---

## Mülakat Soruları

**S: SOLID'in en çok kullandığın prensibi?**
C: Open/Closed. Payment stratejileri, notification handler'ları,
   discount calculator'lar hep bu pattern'la tasarlandı.
   Yeni tip eklemek → yeni class, mevcut koda dokunmak yok.

**S: SRP'yi nerede ihlal gördün?**
C: "God class" problemi. Binlerce satır OrderService.
   Her şeyi yapan service → her değişiklikte risk.
   Çözüm: Domain servislere böl, event-driven ile decouple.

**S: DIP neden önemli?**
C: Test edilebilirlik. Concrete class bağımlılığı → mock zor.
   Interface bağımlılığı → test'te mock inject, kolayca test.
   Aynı zamanda teknoloji değişikliğine karşı resilient.
