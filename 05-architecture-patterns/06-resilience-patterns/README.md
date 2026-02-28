# Resilience Patterns

Dağıtık sistemlerde servisler düşer, ağ yavaşlar, mesajlar kaybolur.
Bu patternlar sistemi bunlara karşı dayanıklı yapar.

---

## 1. Timeout

**Problem:** Servis cevap vermezse thread sonsuza kadar bekler.
Bekleyen thread'ler birikir → thread pool tükenir → cascade failure.

```java
// Spring Boot - RestTemplate
RestTemplate restTemplate = new RestTemplateBuilder()
    .connectTimeout(Duration.ofSeconds(2))
    .readTimeout(Duration.ofSeconds(5))
    .build();

// Spring Boot - WebClient (reactive)
WebClient.builder()
    .baseUrl("http://payment-service")
    .build()
    .get()
    .uri("/validate")
    .retrieve()
    .bodyToMono(String.class)
    .timeout(Duration.ofSeconds(5));
```

**Getir örneği:** Checkout → Payment servis çağrısında 5s timeout.
Timeout olursa kullanıcıya "tekrar dene" gösterilir.

---

## 2. Retry + Exponential Backoff

**Problem:** Geçici ağ hatası (blip). Hemen retry → aşırı yük.

```java
// Spring Retry
@Retryable(
    value = {TransientException.class},
    maxAttempts = 3,
    backoff = @Backoff(delay = 1000, multiplier = 2)  // 1s, 2s, 4s
)
public PaymentResult charge(PaymentRequest request) {
    return paymentClient.charge(request);
}

// Retry sadece transient hataları yakalamalı!
// 4xx (validation error) → retry etme
// 5xx, timeout, connection error → retry et
```

**Backoff zamanları:** 1s → 2s → 4s → jitter ekle (rastgele ±500ms)
Jitter olmadan tüm instance'lar aynı anda retry → thundering herd.

---

## 3. Circuit Breaker

**Problem:** Downstream servis sürekli fail oluyorsa neden denemeye devam et?
Her deneme zaman kaybı + downstream'i daha da zorluyor.

```
[CLOSED] → Normal çalışma, tüm istekler geçer
    │
    │ Hata eşiği aşılır (örn: 5 saniyede 5 hata)
    ▼
[OPEN] → Tüm istekleri hemen reddeder (fallback çalışır)
    │
    │ Bekleme süresi geçer (örn: 30s)
    ▼
[HALF-OPEN] → Birkaç istek geçer, test eder
    │               │
    │ Başarılı       │ Başarısız
    ▼               ▼
[CLOSED]        [OPEN]
```

```java
// Spring Cloud Circuit Breaker (Resilience4j)
@CircuitBreaker(name = "paymentService", fallbackMethod = "paymentFallback")
public PaymentResult charge(PaymentRequest request) {
    return paymentClient.charge(request);
}

public PaymentResult paymentFallback(PaymentRequest request, Exception ex) {
    // Cache'den son sonuç, default değer, veya hata mesajı
    return PaymentResult.pendingResult(request.getOrderId());
}
```

```yaml
# application.yml
resilience4j:
  circuitbreaker:
    instances:
      paymentService:
        failure-rate-threshold: 50          # %50 hata → OPEN
        wait-duration-in-open-state: 30s
        sliding-window-size: 10             # Son 10 istek
```

**Getir örneği:** Checkout → Restaurant servis. Restaurant down ise
Circuit Breaker açılır, fallback olarak cached data döner.

---

## 4. Fallback

Circuit Breaker açıkken ne yaparsın?

| Senaryo | Fallback Stratejisi |
|---------|-------------------|
| Öneri servisi down | Cache'den eski öneri göster |
| Fiyat servisi down | DB'deki son bilinen fiyat |
| ETA servisi down | "30-45 dk" default değer |
| Ödeme validasyon down | İstemci tarafında validasyon |

**Hiçbir zaman:** "Service unavailable" hata sayfası göstermek.
**Her zaman:** Kullanıcıya bir şeyler göster, degraded mode çalış.

---

## 5. Dead Letter Queue (DLQ)

**Problem:** Bir mesaj işlenemiyorsa (poison pill) consumer'ı bloklar.

```
Normal Queue → Consumer → Fail (3 kez)
                              │
                              ▼
                         Dead Letter Queue
                              │
                              ▼
                    Manuel inceleme / alert / replay
```

```java
// RabbitMQ - Spring AMQP
@Bean
public Queue mainQueue() {
    return QueueBuilder.durable("order.created")
        .withArgument("x-dead-letter-exchange", "dlx")
        .withArgument("x-dead-letter-routing-key", "order.created.dlq")
        .withArgument("x-message-ttl", 60000)  // 1 dakika sonra DLQ'ya
        .build();
}

// Kafka - Spring Kafka
@KafkaListener(topics = "order-events")
public void consume(OrderEvent event) {
    try {
        processEvent(event);
    } catch (NonRetryableException e) {
        // DLT'ye gönder (Dead Letter Topic)
        kafkaTemplate.send("order-events.DLT", event);
    }
}
```

**Getir örneği:** Kafka consumer retry 3 kez sonra DLQ'ya düşer.
Alarm çalar, on-call developer mesajı inceler.

---

## 6. Bulkhead (İzolasyon)

**Problem:** Tek bir yavaş servis tüm thread pool'u tüketiyor.

```
❌ Kötü: Tüm servisler aynı thread pool
Payment ──┐
Search ───┤── [Thread Pool: 100 thread] ──▶ Tüm tükenir
Order  ───┘

✅ İyi: Her servis kendi pool'unda
Payment ──▶ [Thread Pool: 20]
Search  ──▶ [Thread Pool: 30]
Order   ──▶ [Thread Pool: 50]
```

```java
// Resilience4j Bulkhead
@Bulkhead(name = "paymentService", type = Bulkhead.Type.THREADPOOL)
public CompletableFuture<PaymentResult> chargeAsync(PaymentRequest request) {
    return CompletableFuture.supplyAsync(() -> paymentClient.charge(request));
}
```

---

## Pattern'ların Kombinasyonu

Gerçek sistemlerde bunlar birlikte kullanılır:

```
Request
    │
    ▼
[Timeout: 5s]
    │
    ▼
[Circuit Breaker: Open?] ──YES──▶ [Fallback]
    │ NO
    ▼
[Retry: max 3, backoff]
    │
    ▼
Downstream Service
    │
    ▼
[Bulkhead: kendi pool'u]
```

---

## Mülakat Soruları

**S: Circuit Breaker olmadan retry yeterli değil mi?**
C: Retry downstream'i daha da zorlar. Circuit Breaker "dur, dinlen"
   der. Retry + Circuit Breaker birlikte: önce retry, eşik aşılınca
   Circuit Breaker açılır.

**S: Timeout değerini nasıl belirlersin?**
C: P99 latency ölç + buffer ekle. Örn: P99 = 2s ise timeout = 3-4s.
   Çok kısa: false positive. Çok uzun: cascade failure riski.

**S: Poisoned message'ı nasıl handle edersin?**
C: DLQ'ya at, alert kur, logla. Mesajı sil değil — replay gerekebilir.
   Root cause bul, fix'i deploy et, DLQ'yu replay et.

**S: Getir'de circuit breaker kullandın mı?**
C: Evet, özellikle external payment gateway çağrılarında. Gateway
   down olunca circuit açılır, kullanıcıya "teknik sorun" gösterilir,
   gateway recover olunca otomatik kapanır.
