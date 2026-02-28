# API Design

---

## REST Prensipleri

```
1. Stateless: Her request bağımsız (session yok)
2. Resource-based URL: isim kullan, fiil değil
3. HTTP method semantiği
4. Uniform interface
5. Cacheable responses
```

### URL Tasarımı

```
✅ İyi:
GET    /orders              → Tüm siparişler
GET    /orders/:id          → Sipariş detayı
POST   /orders              → Yeni sipariş
PUT    /orders/:id          → Sipariş güncelle (tam)
PATCH  /orders/:id          → Sipariş güncelle (kısmi)
DELETE /orders/:id          → Sipariş sil

GET    /users/:id/orders    → Kullanıcının siparişleri
POST   /orders/:id/cancel   → Sipariş iptal (action)

❌ Kötü:
GET /getOrder
POST /createOrder
GET /cancelOrder?id=123
POST /order/doCancel
```

### HTTP Status Codes

```
2xx — Başarı
200 OK          → GET, PUT başarılı
201 Created     → POST başarılı, Location header'da URL
204 No Content  → DELETE başarılı, body yok

3xx — Yönlendirme
301 Moved Permanently → URL değişti, kalıcı (browser cache eder)
302 Found             → Geçici redirect (analytic için 302 kullan!)
304 Not Modified      → Cache hala geçerli

4xx — Client hatası
400 Bad Request       → Invalid request body/params
401 Unauthorized      → Auth gerekli
403 Forbidden         → Auth var ama yetki yok
404 Not Found         → Resource yok
409 Conflict          → State conflict (already exists, version conflict)
422 Unprocessable     → Validation error (400'dan daha spesifik)
429 Too Many Requests → Rate limit aşıldı

5xx — Server hatası
500 Internal Server Error → Beklenmeyen hata
502 Bad Gateway           → Upstream service hata verdi
503 Service Unavailable   → Overload veya maintenance
504 Gateway Timeout       → Upstream timeout
```

---

## API Versioning

```
Yöntemler:

1. URL versioning (en yaygın, açık)
   /v1/orders
   /v2/orders  ← Breaking change

2. Header versioning
   Accept: application/vnd.api.v2+json

3. Query param
   /orders?version=2

Hangisini seç:
URL versioning → Açık, cache dostu, test kolay
Header versioning → URL temiz ama cache zorlaşır

Breaking change ne zaman:
- Request field kaldırma
- Response field tipi değiştirme
- Endpoint kaldırma
- Semantic değişim (status anlamı farklılaşırsa)

Non-breaking (versiyon gerekmez):
- Yeni opsiyonel field ekleme
- Yeni endpoint ekleme
```

---

## Error Response Standardı

```json
{
    "timestamp": "2024-01-15T10:30:00Z",
    "status": 400,
    "error": "Bad Request",
    "code": "ORDER_001",
    "message": "Invalid order: basket is empty",
    "details": [
        {
            "field": "items",
            "message": "At least one item required"
        }
    ],
    "traceId": "abc-123-xyz"
}
```

```java
// Spring Boot global exception handler
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(ValidationException.class)
    public ResponseEntity<ErrorResponse> handleValidation(ValidationException ex,
                                                           HttpServletRequest request) {
        ErrorResponse error = ErrorResponse.builder()
            .timestamp(Instant.now())
            .status(400)
            .error("Bad Request")
            .code(ex.getErrorCode())
            .message(ex.getMessage())
            .traceId(MDC.get("traceId"))
            .build();

        return ResponseEntity.badRequest().body(error);
    }

    @ExceptionHandler(Exception.class)
    public ResponseEntity<ErrorResponse> handleUnexpected(Exception ex) {
        log.error("Unexpected error", ex);  // Stack trace logla
        ErrorResponse error = ErrorResponse.builder()
            .status(500)
            .message("Internal server error")  // Detay gösterme!
            .traceId(MDC.get("traceId"))
            .build();

        return ResponseEntity.internalServerError().body(error);
    }
}
```

---

## Pagination

```java
// Offset-based (basit, ama büyük offset'te yavaş)
GET /orders?page=0&size=20&sort=createdAt,desc

// Cursor-based (büyük dataset, real-time feed için)
GET /orders?cursor=eyJpZCI6MTIzfQ&size=20
// cursor = base64({"id": 123, "createdAt": "2024-01-15"})
// Son sayfanın son item'ından devam et

// Spring Data JPA
@GetMapping("/orders")
public Page<OrderDTO> getOrders(
        @RequestParam Long userId,
        @PageableDefault(size = 20, sort = "createdAt",
                        direction = Sort.Direction.DESC) Pageable pageable) {
    return orderRepository.findByUserId(userId, pageable)
        .map(orderMapper::toDTO);
}

// Response
{
    "content": [...],
    "page": 0,
    "size": 20,
    "totalElements": 847,
    "totalPages": 43,
    "last": false,
    "nextCursor": "eyJpZCI6MTAwfQ"
}
```

---

## Rate Limiting

```
Neden: DDoS koruması, fair usage, maliyet kontrolü

Algoritmalar:
Fixed Window:   100 req/dakika. Dakika başında sıfırla.
                Eksi: Burst attack (dakika sonunda 100 + dakika başında 100)

Sliding Window: Son 60 saniyeye bak, 100'den fazlaysa reddet.
                Daha adil.

Token Bucket:   Her saniye N token ekle (max kapasiteye kadar).
                Her request 1 token tüketir.
                Burst'a izin verir (biriken token'lar).
                AWS API Gateway, Stripe kullanır.

Leaky Bucket:   Constant rate ile process. Burst dursa da.
                Rate limiting değil rate shaping.
```

```java
// Spring + Redis ile rate limiting
@Component
@RequiredArgsConstructor
public class RateLimiter {
    private final RedisTemplate<String, String> redisTemplate;

    public boolean isAllowed(String userId, int maxRequests, int windowSeconds) {
        String key = "rate:" + userId;
        Long count = redisTemplate.opsForValue().increment(key);
        if (count == 1) {
            redisTemplate.expire(key, windowSeconds, TimeUnit.SECONDS);
        }
        return count <= maxRequests;
    }
}

// Filter / Interceptor
if (!rateLimiter.isAllowed(userId, 100, 60)) {
    throw new RateLimitExceededException();
    // HTTP 429 Too Many Requests
    // Retry-After: 30 header ekle
}
```

---

## Idempotency

```
Idempotent: Aynı isteği birden fazla yapsan da sonuç aynı.

GET   → Idempotent (her zaman)
DELETE → Idempotent (2. silme: 404 veya 204)
PUT   → Idempotent (aynı body → aynı sonuç)
POST  → Idempotent DEĞİL (her POST yeni kayıt)
PATCH → Idempotent olabilir (incremental ise değil)

POST'u idempotent yapmak (ödeme gibi kritik):
```

```java
// Idempotency Key
@PostMapping("/payments")
public ResponseEntity<PaymentResult> charge(
        @RequestHeader("Idempotency-Key") String idempotencyKey,
        @RequestBody PaymentRequest request) {

    // Daha önce bu key ile işlem yapıldı mı?
    Optional<PaymentResult> existing =
        idempotencyStore.get(idempotencyKey);

    if (existing.isPresent()) {
        return ResponseEntity.ok(existing.get());  // Aynı sonucu döndür
    }

    PaymentResult result = paymentService.charge(request);
    idempotencyStore.save(idempotencyKey, result, 24, HOURS);
    return ResponseEntity.ok(result);
}
```

---

## gRPC vs REST

```
REST:
✅ Evrensel (browser, mobile, 3rd party)
✅ Human readable (JSON)
✅ HTTP cache uyumlu
✅ Kolay debug (curl)
❌ Verbose (JSON overhead)
❌ HTTP/1.1 multiplexing yok

gRPC:
✅ Performanslı (Protobuf binary, HTTP/2)
✅ Strongly typed (proto schema)
✅ Streaming (server-side, client-side, bidirectional)
✅ Generated client/server code
❌ Browser desteği zayıf
❌ Debug zor
❌ Schema evolution dikkat

Ne zaman gRPC:
- Internal microservice to microservice (high throughput)
- Low latency kritik (mobile-backend gibi değil, service-service)
- Streaming gerekiyor

Ne zaman REST:
- Public API
- Browser / Mobile client
- 3rd party entegrasyon
```

---

## Mülakat Soruları

**S: PUT vs PATCH farkı?**
C: PUT: tüm kaydı değiştirir (eksik field'lar null olur).
   PATCH: sadece gönderilen field'ları değiştirir.
   Partial update için PATCH daha doğru.

**S: Offset vs Cursor pagination farkı?**
C: Offset: sayfa numarası. Basit ama büyük sayfalarda DB tam scan.
   Gerçek zamanlı feed'de sorun: yeni ekleme → offset kayar.
   Cursor: son gördüğün item'dan devam et. Performanslı, tutarlı.
   Sosyal medya feed'leri cursor kullanır.

**S: 429 alındığında client ne yapmalı?**
C: Retry-After header'ına bak. Exponential backoff ile retry yap.
   Client tarafında rate limit tracking (API'yi boğma).
