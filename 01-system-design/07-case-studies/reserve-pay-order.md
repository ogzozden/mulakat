# System Design: Reserve → Pay → Order

Checkout sisteminin en kritik akışı: kullanıcı siparişi nasıl oluşturulur?

---

## Problem

```
Kullanıcı "Sipariş ver" der.
1. Ticket/Ürün rezerve et
2. Ödeme al
3. Siparişi oluştur

Sorunlar:
- Ödeme başarılı ama servis crash → ürün rezerveli kaldı, sipariş oluşmadı
- Aynı ürün iki kullanıcıya satıldı (race condition)
- Ödeme iki kez alındı (duplicate processing)
```

---

## Kötü Yaklaşım: Tam Sync

```
User ──▶ Checkout ──sync──▶ Payment ──sync──▶ Order
                               │
                          (Crash olursa?)
                               │
                          Payment alındı
                          Order oluşmadı
                          Ürün rezerveli kaldı
                          Kullanıcı ne oldu bilmiyor
```

---

## İyi Yaklaşım: Hybrid (Fast Failures, Resilient Successes)

```
User ──▶ [Checkout Service]
              │
              ├── 1. Ticket rezerve et
              │   DB: status = PENDING_PAYMENT
              │
              ├── 2. Sync payment call (Fast Lane)
              │   ├── ❌ FAIL (kart yetersiz bakiye, geçersiz)
              │   │      │
              │   │      ├── Rezervasyonu iptal et
              │   │      └── Kullanıcıya anında hata göster
              │   │
              │   └── ✅ SUCCESS
              │          │
              │          ├── Payment Service publishes "PaymentSucceeded" event
              │          └── Checkout'a "success" döner (UI feedback için)
              │
              └── 3. Async processing (Resilient)
                  Queue'dan "PaymentSucceeded" dinle
                  Order oluştur
                  Kullanıcıya "Sipariş alındı" bildir
```

---

## Crash Senaryoları

### Crash 1: Payment'tan önce crash

```
Checkout crash ──▶ Timer ile PENDING_PAYMENT temizlenir
                   (scheduler veya TTL)
```

### Crash 2: Payment başarılı, Checkout crash

```
Payment Service → "PaymentSucceeded" event queue'da bekliyor
Checkout restart → event hala kuyrukta
Checkout event'i consume eder → Order oluşturulur
✅ Hiçbir şey kaybolmadı
```

### Crash 3: Order oluşturma sırasında crash

```
Outbox Pattern + Idempotency
Event tekrar işlenir → orderId unique constraint → duplicate yok
```

---

## Race Condition — Aynı Ürün 2 Kullanıcıya

```java
// PostgreSQL Atomic Update
@Modifying
@Transactional
@Query("UPDATE Ticket t SET t.status = 'RESERVED', t.userId = :userId " +
       "WHERE t.id = :ticketId AND t.status = 'AVAILABLE'")
int reserveTicket(@Param("ticketId") Long ticketId, @Param("userId") Long userId);

// Etkilenen satır 0 → başkası aldı → hata fırlat
if (result == 0) {
    throw new TicketAlreadyReservedException();
}

// MongoDB
const result = await db.tickets.findOneAndUpdate(
    { _id: ticketId, status: "AVAILABLE" },
    { $set: { status: "RESERVED", userId: userId } },
    { returnDocument: "after" }
);
if (!result) throw new TicketAlreadyReservedException();
```

---

## Idempotency — Duplicate Payment Önleme

```java
// Checkout Service idempotency key üretir
String idempotencyKey = UUID.randomUUID().toString();
// Session'da saklar

// Payment çağrısında gönderir
PaymentRequest request = PaymentRequest.builder()
    .orderId(orderId)
    .idempotencyKey(idempotencyKey)  // ← kritik
    .amount(amount)
    .build();

// Payment Service bu key'i DB'de tutar
// Aynı key tekrar gelirse: aynı sonucu döner, işlem tekrarlanmaz
```

---

## Complete Flow Diyagramı

```
[Browser]
    │
    │ POST /checkout/order
    ▼
[Checkout Service]
    │
    ├── DB: INSERT order (status=PENDING_PAYMENT)
    │
    ├── HTTP: POST payment-service/charge
    │   │
    │   │ ❌ Card Declined
    │   ├──────────────────────────────────▶ DB: status=PAYMENT_FAILED
    │   │                                   HTTP: 400 + error message
    │   │
    │   │ ✅ Payment Accepted
    │   └── Payment publishes to Queue: "PaymentSucceeded"
    │       HTTP: 202 Accepted → Browser: "Sipariş işleniyor..."
    │
    │ [ASYNC - Queue Consumer]
    │
    ├── Consume "PaymentSucceeded"
    ├── DB: status=ORDER_CONFIRMED
    ├── Publish "OrderCreated" (Notification, Analytics, etc.)
    └── WebSocket/SSE: "Siparişiniz alındı!" → Browser güncellenir
```

---

## Non-Functional Requirements

```
- Consistency: Strong için ticket rezervasyonu (race condition yok)
- Availability: Async processing → Payment Service down bile order oluşur
- Idempotency: Aynı ödeme iki kez alınmaz
- Observability: Her adımda log + metric
  - PENDING_PAYMENT süreleri
  - Payment success rate
  - Order creation latency
```

---

## Mülakat Soruları

**S: Payment başarılı ama Order Service crash olursa?**
C: Outbox pattern. Payment Service event'i queue'ya atar.
   Order Service restart edince event'i consume eder.
   Idempotency key ile duplicate order oluşmaz.

**S: Kullanıcı "Sipariş ver"e iki kez basarsa?**
C: Frontend disabled yapar butonu. Backend idempotency key kontrol eder.
   Checkout session'ında flag tutulur. DB'de unique constraint (userId + itemId + timeWindow).

**S: Rezervasyon ne kadar süre geçerli?**
C: Business requirement. E-commerce: 15-30 dakika. Konser bileti: 10 dakika.
   TTL ile otomatik expire. Scheduler ile PENDING → EXPIRED.

**S: Getir'deki checkout akışını anlat.**
C: [Gerçek deneyim + bu pattern'ı birleştir]
   Calculate Checkout Amounts → Payment validation → async order creation.
   %30-40 performans iyileştirmesi yaptım. 500ms → 90ms.
