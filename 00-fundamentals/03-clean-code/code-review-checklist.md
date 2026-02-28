# Clean Code & Code Review

---

## Code Review'ın Amacı

```
1. Kalite standardlarını korumak (clean code, maintainability)
2. Bilgi paylaşımı (know-how yayılması, herkes yapmalı)
3. Hataları erken yakalamak (prod öncesi görmek)
4. Takımın ortak dilini oturtmak (naming, logging, error handling)
```

---

## Code Review Checklist

### 1. Doğruluk (Correctness)

```
✅ Acceptance criteria'yı karşılıyor mu?
✅ Edge case'ler düşünülmüş mü?
✅ Race condition riski var mı?
✅ Null pointer / NPE riski?
✅ Boundary condition'lar (sayfa sonu, boş liste, 0 değeri)?
```

### 2. Kod Yapısı (Structure)

```
✅ Kod doğru module/service/class içinde mi?
✅ Anti-pattern var mı?
   - Çok uzun method'lar (> 30 satır kural değil, ama işaret)
   - Duplicate code
   - Unreachable code
   - Gereksiz if-else zincirleri
   - Gereksiz async işlem
   - Infinite loop riski
   - Consumer blocker pattern'lar
   - Blocker kod (synchronous olmayan yerde sync bekleme)
```

### 3. Test (Testing)

```
✅ Unit test var mı?
✅ Integration test var mı?
✅ Coverage yeterli mi? (%80 min, business logic %100)
✅ Edge case'ler test edilmiş mi?
✅ Test isimleri açıklayıcı mı?
   → should_returnError_when_stockIsInsufficient (AAA format)
```

### 4. Güvenlik (Security)

```
✅ SQL injection riski? (Parameterized query kullanılmış mı?)
✅ XSS riski? (Input sanitization var mı?)
✅ Sensitive data loglanıyor mu? (şifre, token, kart no)
✅ Authorization kontrolü var mı?
✅ Rate limiting gerekiyor mu?
✅ OWASP Top 10 kontrolü

// Kötü:
log.info("Login attempt: user={}, password={}", username, password);

// İyi:
log.info("Login attempt: user={}", username);
// password asla loglanmaz
```

### 5. Performance (Performans)

```
✅ O(n²) veya daha kötü loop var mı?
✅ Query'ler doğru mu? N+1 problemi var mı?
✅ Cache ihtiyacı var mı, kullanılmış mı?
✅ Akışa etkisi nasıl? (Happy path + error path)
✅ Büyük dataset için pagination var mı?
✅ Unnecessary serialization/deserialization?
```

### 6. Okunabilirlik (Readability)

```
✅ Kod okunuyor mu?
✅ Naming convention tutarlı mı?
✅ Fonksiyonlar tek bir iş yapıyor mu? (SRP)
✅ PR boyutu çok büyük mü?
   → Büyük PR = risk, review kalitesi düşer
   → İdeal: < 400 satır
✅ Magic number var mı?
   → if (status == 3) kötü
   → if (status == OrderStatus.CANCELLED) iyi
```

### 7. Logging

```
✅ Log'lar service'in kullandığı pattern'da mı?
✅ Structured logging kullanılmış mı?
✅ Doğru log level seçilmiş mi?
   DEBUG: Geliştirme detayları (prod'da kapalı)
   INFO: Business event'ler (order created, payment processed)
   WARN: Beklenmeyen ama handle edilen durum
   ERROR: Handle edilemeyen hata, müdahale gerekiyor
✅ Correlation ID / traceId var mı?
✅ Sensitive data loglanıyor mu? (ASLA)
```

### 8. Dokümantasyon

```
✅ README güncellendi mi? (yeni config, migration script)
✅ Yeni config'ler için example/default var mı?
✅ API değişikliği varsa Swagger/OpenAPI güncellendi mi?
✅ Migration script belgelenmiş mi?
```

---

## Naming Conventions (Java/Spring)

```java
// Class: PascalCase, isim
public class OrderService { }
public class PaymentProcessedException { }

// Method: camelCase, fiil
public Order createOrder() { }
public boolean isEligibleForDiscount() { }
public List<Order> findByUserId() { }

// Constant: SCREAMING_SNAKE_CASE
private static final int MAX_RETRY_COUNT = 3;
private static final String DEFAULT_CURRENCY = "TRY";

// Boolean: is/has/can prefix
private boolean isPaid;
private boolean hasDiscount;
private boolean canRefund;

// Test method: should_action_when_condition
@Test
void should_throwException_when_stockIsInsufficient() { }
void should_returnDiscount_when_promoCodeIsValid() { }
```

---

## Clean Code Prensipleri

### Küçük Fonksiyonlar

```java
// ❌ Kötü: Her şeyi yapan fonksiyon
public void processOrder(Order order) {
    // Validate
    if (order.getItems().isEmpty()) throw new EmptyOrderException();
    if (order.getUserId() == null) throw new InvalidUserException();
    // Stock check
    for (OrderItem item : order.getItems()) {
        int stock = stockService.getStock(item.getProductId());
        if (stock < item.getQuantity()) throw new OutOfStockException();
    }
    // Save
    order.setStatus(OrderStatus.CONFIRMED);
    orderRepository.save(order);
    // Notify
    emailService.sendConfirmation(order);
    smsService.sendConfirmation(order);
}

// ✅ İyi: Her fonksiyon tek iş
public void processOrder(Order order) {
    validateOrder(order);
    checkStock(order);
    confirmOrder(order);
    notifyUser(order);
}

private void validateOrder(Order order) { ... }
private void checkStock(Order order) { ... }
private void confirmOrder(Order order) { ... }
private void notifyUser(Order order) { ... }
```

### Meaningful Names

```java
// ❌ Kötü
int d;  // elapsed time in days
List<int[]> list1;
void calc() { }

// ✅ İyi
int elapsedTimeInDays;
List<Cell> gameBoard;
void calculateCheckoutTotal() { }
```

### Guard Clauses (Early Return)

```java
// ❌ Kötü: Nested if
public PaymentResult processPayment(PaymentRequest request) {
    if (request != null) {
        if (request.getAmount().isPositive()) {
            if (userService.canPay(request.getUserId())) {
                return gateway.charge(request);
            }
        }
    }
    return PaymentResult.failed();
}

// ✅ İyi: Guard clause
public PaymentResult processPayment(PaymentRequest request) {
    if (request == null) return PaymentResult.failed();
    if (!request.getAmount().isPositive()) return PaymentResult.failed();
    if (!userService.canPay(request.getUserId())) return PaymentResult.failed();

    return gateway.charge(request);
}
```

---

## TDD (Test-Driven Development)

```
Red → Green → Refactor döngüsü:

1. RED: Testi yaz (henüz implementasyon yok → fail)
2. GREEN: Testi geçen minimum kodu yaz
3. REFACTOR: Kodu optimize et, test hala geçmeli

Faydaları:
- Acceptance criteria = test case → delivery confidence
- Testler = living documentation
- Regression'ı önler
- Debug kolaylaşır

Ne zaman uygulanmaz:
- İlk setup zaman alır (mevcut repoda test suite yoksa)
- Complex işi isolate eden test yazmak bazen zor
- Çok baskılı timeline'larda

Getir örneği:
Zone geliştirmeleri TDD ile. Önceki domainleri destekleyen
sistem olduğu için geçmesi gereken testler önceden netti.
```

### Test Anatomisi (AAA)

```java
@Test
void should_applyDiscount_when_validPromoCodeProvided() {
    // ARRANGE (Given)
    Basket basket = createBasketWithTotal(Money.of(100));
    Promotion promo = new PercentagePromotion("SUMMER10", 10);

    // ACT (When)
    basket.applyPromotion(promo);

    // ASSERT (Then)
    assertThat(basket.getTotalAmount()).isEqualTo(Money.of(90));
    assertThat(basket.getAppliedPromotion()).isEqualTo(promo);
}

@Test
void should_throwException_when_invalidPromoCode() {
    Basket basket = createBasketWithTotal(Money.of(100));
    Promotion expiredPromo = new PercentagePromotion("EXPIRED", 10);
    expiredPromo.expire();

    assertThatThrownBy(() -> basket.applyPromotion(expiredPromo))
        .isInstanceOf(PromotionExpiredException.class)
        .hasMessageContaining("EXPIRED");
}
```

---

## Mülakat Soruları

**S: Code review'da en çok ne ararsın?**
C: Önce doğruluk ve güvenlik (kritik). Sonra performance
   (N+1, quadratic loop). Sonra okunabilirlik.
   Özellikle: sensitive data log, race condition, missing edge case.

**S: Büyük PR gelirse ne yaparsın?**
C: Reviewi ertelerim, yazara küçük parçalara bölmesini söylerim.
   Büyük PR = review kalitesi düşer, merge conflict riski artar.
   Ekibimizde unwritten kural: 400 satırın üzeri PR'ı bölüyoruz.

**S: Junior'ın yanlış yaklaşımını nasıl ele alırsın?**
C: Hatayı belirtirken neden'i de açıklarım. "Bu N+1 problemi,
   şunu okursan anlarsın" değil, "Şu sebepten N+1 oluyor,
   JOIN FETCH ile çözebilirsin, şu linke bak."
   Sadece hata değil, öğretme fırsatı.
