# Spring Cloud

---

## Bileşenler Haritası

```
Spring Cloud Config  → Merkezi konfigürasyon
Spring Cloud Gateway → API Gateway (routing, filter)
Spring Eureka        → Service Discovery
Spring Cloud OpenFeign → Declarative REST client
Resilience4j         → Circuit Breaker, Retry, Rate Limiter
Spring Cloud Sleuth  → Distributed Tracing
```

---

## 1. API Gateway (Spring Cloud Gateway)

```
Dış dünya → API Gateway → Downstream Services

Görevleri:
- Routing (/orders → order-service)
- Authentication (JWT doğrula)
- Rate limiting
- Request/Response transformation
- CORS
- Logging
```

```yaml
# application.yml
spring:
  cloud:
    gateway:
      routes:
        - id: order-service
          uri: lb://ORDER-SERVICE   # Eureka'dan load balance
          predicates:
            - Path=/api/orders/**
          filters:
            - StripPrefix=1         # /api önekini sil
            - AuthFilter            # Custom JWT filter
            - name: RequestRateLimiter
              args:
                redis-rate-limiter.replenishRate: 100   # token/s
                redis-rate-limiter.burstCapacity: 200
```

```java
// Global Filter (JWT doğrulama)
@Component
public class AuthFilter implements GlobalFilter, Ordered {
    private final JwtUtil jwtUtil;

    @Override
    public Mono<Void> filter(ServerWebExchange exchange, GatewayFilterChain chain) {
        String token = exchange.getRequest().getHeaders()
            .getFirst("Authorization");

        if (token == null || !token.startsWith("Bearer ")) {
            exchange.getResponse().setStatusCode(HttpStatus.UNAUTHORIZED);
            return exchange.getResponse().setComplete();
        }

        try {
            Claims claims = jwtUtil.validate(token.substring(7));
            // Downstream service'e userId gönder
            ServerHttpRequest mutated = exchange.getRequest().mutate()
                .header("X-User-Id", claims.getSubject())
                .build();
            return chain.filter(exchange.mutate().request(mutated).build());
        } catch (JwtException e) {
            exchange.getResponse().setStatusCode(HttpStatus.UNAUTHORIZED);
            return exchange.getResponse().setComplete();
        }
    }

    @Override
    public int getOrder() { return -1; }  // En önce çalış
}
```

---

## 2. OpenFeign (Declarative REST Client)

```java
// HTTP client'ı interface olarak tanımla
@FeignClient(name = "payment-service",
             url = "${payment.service.url}",
             fallback = PaymentClientFallback.class)
public interface PaymentClient {

    @PostMapping("/payments/charge")
    PaymentResult charge(@RequestBody PaymentRequest request);

    @GetMapping("/payments/{id}")
    PaymentDTO getPayment(@PathVariable String id);
}

// Kullanım — HTTP detayı yok!
@Service
@RequiredArgsConstructor
public class OrderService {
    private final PaymentClient paymentClient;

    public Order createOrder(CreateOrderRequest request) {
        PaymentResult result = paymentClient.charge(
            new PaymentRequest(request.getAmount(), request.getUserId())
        );
        // ...
    }
}

// Fallback
@Component
public class PaymentClientFallback implements PaymentClient {
    @Override
    public PaymentResult charge(PaymentRequest request) {
        return PaymentResult.pending(request.getOrderId());
    }
}
```

```yaml
# Feign + Resilience4j
spring:
  cloud:
    openfeign:
      circuitbreaker:
        enabled: true

resilience4j:
  circuitbreaker:
    instances:
      payment-service:
        failure-rate-threshold: 50
        wait-duration-in-open-state: 30s
```

---

## 3. Config Server

```yaml
# Config Server
spring:
  cloud:
    config:
      server:
        git:
          uri: https://github.com/myorg/config-repo

# Client (order-service)
spring:
  config:
    import: "configserver:http://config-server:8888"
  application:
    name: order-service  # config-repo/order-service.yml'ı okur

# Sıralamayla:
order-service.yml          → default
order-service-prod.yml     → prod override
```

```java
// Runtime konfigürasyon değişikliği
@RefreshScope  // Bu bean config değişince yenilenir
@Component
public class FeatureFlags {
    @Value("${feature.new-checkout-flow:false}")
    private boolean newCheckoutFlow;
}

// Trigger: POST /actuator/refresh
// Tüm instance'lar için: Spring Cloud Bus (Kafka/RabbitMQ ile yayın)
```

---

## 4. Distributed Tracing

```java
// Spring Cloud Sleuth (Micrometer Tracing ile)
// Otomatik: traceId + spanId her request'e eklenir

// Log'larda görünür:
// 2024-01-15 10:30:00 [order-service,abc123,def456] INFO ...
//                      service     traceId  spanId

// TraceId downstream service'e de geçer (B3 header)
// Zipkin veya Jaeger'da tüm akış görülebilir

// Manuel span
@Service
public class OrderService {
    private final Tracer tracer;

    public Order createOrder(CreateOrderRequest request) {
        Span span = tracer.nextSpan().name("create-order").start();
        try (Tracer.SpanInScope scope = tracer.withSpan(span)) {
            span.tag("userId", request.getUserId().toString());
            // ...
        } finally {
            span.end();
        }
    }
}
```

---

## 5. Service Discovery (Eureka) — Notluk

```
Modern Kubernetes ortamında Eureka gerekmez.
Kubernetes Service + DNS → Service Discovery sağlar.
service-name.namespace.svc.cluster.local

Eski on-prem veya non-k8s ortamda Eureka kullanılır.
```

---

## Getir Stack ile Karşılaştırma

```
Getir:
- API Gateway: AWS API Gateway veya Nginx (değil Spring Gateway)
- Service Discovery: Kubernetes DNS
- Config: Kubernetes ConfigMap + Vault
- Tracing: Distributed tracing (New Relic APM)
- Circuit Breaker: Custom (Node.js) + Resilience4j (Java servisleri)

Trendyol muhtemelen:
- Spring Cloud Gateway (Java ecosystem)
- Spring Cloud Config
- Resilience4j yaygın
```

---

## Mülakat Soruları

**S: API Gateway pattern'ının avantajları?**
C: Cross-cutting concern'leri tek noktada yönet (auth, rate limit, logging).
   Client'a tek endpoint (microservice'leri gizle).
   Protocol dönüşümü (gRPC ↔ REST).
   Backend for Frontend (BFF): mobile ve web için ayrı gateway.

**S: Circuit Breaker olmadan Feign kullanırsan?**
C: Downstream down → her istek timeout bekler → thread'ler bloke.
   Thread pool tükenir → tüm service yavaşlar → cascade failure.
   Circuit Breaker: threshold aşılınca hızlı fail → fallback.

**S: Config değişikliklerini nasıl yönetiyorsunuz?**
C: Kubernetes'te: ConfigMap (secret değil, env config için).
   Secret: Vault (runtime inject).
   Değişiklik → deployment restart (ConfigMap change).
   Getir'de: Config servisi var, runtime fetch + default değerler.
