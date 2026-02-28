# DDD (Domain-Driven Design) & Hexagonal Architecture

---

## DDD — Ne Zaman Kullanılır?

```
✅ Kullan:
- Complex business domain (Checkout, Order, Finance)
- Frequent business rule değişiklikleri
- Ekip + Business aynı dili konuşmalı (Ubiquitous Language)
- Uzun ömürlü sistem

❌ Kullanma:
- Basit CRUD servisler
- Early-stage startup (hız kritik)
- Küçük, iyi tanımlı domain
- Overkill → over-engineering
```

---

## Core Kavramlar

### 1. Aggregate

```
Consistency boundary. Birlikte güncellenen entity grubu.
Root entity dışarıdan erişim noktası.

Basket Aggregate:
┌────────────────────────────────────┐
│ Basket (Aggregate Root)            │
│   - basketId                       │
│   - userId                         │
│   - status                         │
│   - items: List<BasketItem>        │
│   + addItem(item)                  │
│   + removeItem(itemId)             │
│   + applyDiscount(promo)           │
│   + checkout()                     │
│                                    │
│   BasketItem (Entity)              │
│     - itemId                       │
│     - quantity                     │
│     - price                        │
└────────────────────────────────────┘

Kural: BasketItem'a doğrudan erişme.
Basket üzerinden: basket.addItem(new BasketItem(...))
```

### 2. Value Object

```java
// Primitive Obsession → Value Object
// ❌ Kötü:
public class Order {
    private String status;  // Her string geçebilir
}

// ✅ İyi: Value Object
public enum OrderStatus {
    PENDING, CONFIRMED, DELIVERED, CANCELLED, REFUNDED
}

// Daha zengin Value Object:
@Value  // Lombok - immutable
public class Money {
    BigDecimal amount;
    Currency currency;

    public Money add(Money other) {
        if (!this.currency.equals(other.currency)) {
            throw new CurrencyMismatchException();
        }
        return new Money(this.amount.add(other.amount), this.currency);
    }

    public boolean isPositive() {
        return amount.compareTo(BigDecimal.ZERO) > 0;
    }
}
```

### 3. Domain Service

```java
// İki Aggregate arasındaki business logic
// Entity'e ait değil, service'te yaşar

@DomainService
public class PricingService {
    // Basket + Promotion → Final price
    public Money calculateFinalPrice(Basket basket, List<Promotion> promotions) {
        Money basePrice = basket.getTotalAmount();
        Money discount = promotions.stream()
            .filter(p -> p.isApplicable(basket))
            .map(p -> p.calculateDiscount(basket))
            .reduce(Money.ZERO, Money::add);
        return basePrice.subtract(discount);
    }
}
```

### 4. Domain Event

```java
// Aggregate'te bir şey olduğunda publish edilir
public class Order {
    private List<DomainEvent> events = new ArrayList<>();

    public void confirm() {
        this.status = OrderStatus.CONFIRMED;
        events.add(new OrderConfirmedEvent(this.id, this.userId, Instant.now()));
    }

    public List<DomainEvent> pullEvents() {
        List<DomainEvent> pending = new ArrayList<>(events);
        events.clear();
        return pending;
    }
}

// Repository save sonrası eventleri publish et
@Transactional
public Order confirmOrder(Long orderId) {
    Order order = orderRepository.findById(orderId).orElseThrow();
    order.confirm();
    order = orderRepository.save(order);

    // Domain eventleri Kafka'ya gönder
    order.pullEvents().forEach(eventPublisher::publish);
    return order;
}
```

### 5. Bounded Context

```
Her microservice bir Bounded Context olabilir.

Checkout Context:
- Basket, BasketItem, Promotion, DeliveryFee
- "Product" = basketteki ürün (fiyat, miktar)

Catalog Context:
- Product, Category, Seller
- "Product" = satıştaki ürün (detay, stok)

Aynı kelime, farklı anlam → Context Mapping gerekir
Anti-Corruption Layer (ACL): Context sınırında çeviri yapar
```

---

## Checkout Örneği — Gerçek DDD

```java
// Basket Aggregate
@AggregateRoot
public class Basket {
    private final BasketId basketId;
    private final UserId userId;
    private List<BasketItem> items;
    private DeliveryFee deliveryFee;

    // Domain behavior — business rule burada
    public void addItem(BasketItem newItem) {
        validateItemLimit();
        validateRestaurantConsistency(newItem.getRestaurantId());

        items.stream()
            .filter(i -> i.getProductId().equals(newItem.getProductId()))
            .findFirst()
            .ifPresentOrElse(
                existing -> existing.increaseQuantity(newItem.getQuantity()),
                () -> items.add(newItem)
            );

        recalculateTotals();
    }

    public void applyPromotion(Promotion promotion) {
        if (!promotion.isApplicable(this)) {
            throw new PromotionNotApplicableException(promotion.getId());
        }
        // Promosyon uygulandı — Value Object ile immutable
        this.appliedPromotion = promotion;
        this.discountAmount = promotion.calculateDiscount(this);
        recalculateTotals();
    }

    // Sodexo sadece RG'de açık, GG'de kapalı business rule:
    public void validateCheckout(PaymentMethod paymentMethod) {
        if (paymentMethod == PaymentMethod.SODEXO
            && this.getRestaurantType() != RestaurantType.GETIR_GURME) {
            throw new PaymentMethodNotAllowedException(paymentMethod);
        }
    }
}
```

---

## Hexagonal Architecture (Ports & Adapters)

```
         [HTTP REST]  [CLI]  [Event Consumer]
              │         │         │
              └─────────┼─────────┘
                        │ Input Adapters
                        ▼
              ┌─────────────────┐
              │  Application    │
              │  Service Layer  │
              │                 │
              │  Domain Layer   │ ← Core (Framework bağımsız)
              │  (Entities,     │
              │   Value Objects,│
              │   Domain Events)│
              └─────────────────┘
                        │ Output Adapters
                        ▼
              [PostgreSQL] [Kafka] [Redis] [External API]
```

```java
// Port (Interface — Domain layer'da tanımlanır)
public interface OrderRepository {
    Order save(Order order);
    Optional<Order> findById(OrderId id);
    List<Order> findByUserId(UserId userId);
}

// Adapter (Infrastructure layer — Spring Data JPA)
@Repository
@RequiredArgsConstructor
public class JpaOrderRepository implements OrderRepository {
    private final SpringDataOrderRepository jpaRepo;
    private final OrderMapper mapper;

    @Override
    public Order save(Order order) {
        OrderJpaEntity entity = mapper.toEntity(order);
        OrderJpaEntity saved = jpaRepo.save(entity);
        return mapper.toDomain(saved);
    }
}

// Domain bu interface'e bağlı, JPA değil
// Test: MockOrderRepository kullan → DB yok
// Değişiklik: MongoDB'ye geç → sadece adapter değişir
```

---

## DDD'nin Test Kolaylığı

```java
// Domain testi — DB, server, framework yok!
@Test
void shouldApplyDiscountCorrectly() {
    // Given
    Basket basket = new Basket(BasketId.new(), UserId.of(1L));
    basket.addItem(new BasketItem(ProductId.of(1L), Quantity.of(2), Money.of(50)));
    Promotion tenPercentOff = new PercentagePromotion(10);

    // When
    basket.applyPromotion(tenPercentOff);

    // Then
    assertThat(basket.getTotalAmount()).isEqualTo(Money.of(90));
    // 100₺ - %10 = 90₺
}

// Sodexo validasyon testi
@Test
void shouldRejectSodexoForNonGurmeRestaurant() {
    Basket basket = createBasketWithRestaurantType(RestaurantType.GETIR_YEMEK);

    assertThatThrownBy(() -> basket.validateCheckout(PaymentMethod.SODEXO))
        .isInstanceOf(PaymentMethodNotAllowedException.class);
}
```

---

## Mülakat Soruları

**S: DDD'yi ne zaman kullandın?**
C: Checkout domain'inde. Basket aggregate, ödeme validasyonu,
   promosyon uygulaması gibi complex business rule'lar.
   Yeni ödeme kısıtlaması geldiğinde doğrudan FoodBasket.validateCheckout()
   metoduna gittim. Business rule'un nerede olduğu belliydi.
   Unit test'ler DB olmadan çalışıyordu.

**S: DDD'nin dezavantajları?**
C: Büyük upfront investment. Çok class. Learning curve.
   Basit CRUD için overkill. Modelleme zamanı alır.
   Ekibin domain'i iyi anlaması gerekir.

**S: Bounded Context'ler arası iletişim?**
C: Async event (Kafka) veya sync API.
   Anti-Corruption Layer: context sınırında model dönüşümü.
   Örn: Catalog'daki Product → Checkout'taki BasketItem map'lenir.
   Catalog değişirse Checkout etkilenmez.
