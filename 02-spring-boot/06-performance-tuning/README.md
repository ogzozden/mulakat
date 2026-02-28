# Spring Boot Performance Tuning

---

## Connection Pool (HikariCP)

```yaml
# application.yml — HikariCP (Spring Boot default)
spring:
  datasource:
    hikari:
      maximum-pool-size: 20        # Max bağlantı sayısı
      minimum-idle: 5              # Min idle bağlantı
      connection-timeout: 3000     # Bağlantı bekleme timeout (ms)
      idle-timeout: 600000         # Idle bağlantı kapatma (10 dk)
      max-lifetime: 1800000        # Bağlantı max ömrü (30 dk)
      leak-detection-threshold: 2000 # Leak uyarısı (2 sn)
```

### Pool Size Belirleme

```
Formül: pool_size = (core_count × 2) + disk_count
Örn: 4 core CPU, 1 SSD → pool_size = 4 × 2 + 1 = 9

CPU-intensive işler için daha az pool
I/O-intensive (DB heavy) için biraz daha fazla

Getir pratik: Load test → P99 < 100ms olana kadar ayarla
```

---

## Async Processing

```java
// application.yml
spring:
  task:
    execution:
      pool:
        core-size: 10
        max-size: 20
        queue-capacity: 100

// Config
@Configuration
@EnableAsync
public class AsyncConfig {
    @Bean("notificationExecutor")
    public TaskExecutor notificationExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(5);
        executor.setMaxPoolSize(10);
        executor.setQueueCapacity(50);
        executor.setThreadNamePrefix("notification-");
        executor.initialize();
        return executor;
    }
}

// Kullanım
@Service
public class OrderService {

    @Async("notificationExecutor")  // Ayrı thread pool'da
    public CompletableFuture<Void> sendNotification(Order order) {
        notificationClient.send(order);
        return CompletableFuture.completedFuture(null);
    }

    // Parallel execution
    public OrderSummary getOrderSummary(Long orderId) {
        CompletableFuture<Order> orderFuture =
            CompletableFuture.supplyAsync(() -> orderRepository.findById(orderId));
        CompletableFuture<List<OrderItem>> itemsFuture =
            CompletableFuture.supplyAsync(() -> itemRepository.findByOrderId(orderId));
        CompletableFuture<User> userFuture =
            CompletableFuture.supplyAsync(() -> userClient.getUser(orderId));

        // Paralel bekle
        CompletableFuture.allOf(orderFuture, itemsFuture, userFuture).join();

        return new OrderSummary(orderFuture.get(), itemsFuture.get(), userFuture.get());
    }
}
```

---

## Caching with Spring Cache

```java
// Caffeine (in-memory) + Redis (distributed) kombinasyonu
@Configuration
public class CacheConfig {
    @Bean
    public CacheManager cacheManager(RedisConnectionFactory factory) {
        // L1: Local Caffeine
        CaffeineCacheManager local = new CaffeineCacheManager();
        local.setCaffeine(Caffeine.newBuilder()
            .maximumSize(1000)
            .expireAfterWrite(1, TimeUnit.MINUTES));

        // L2: Redis
        RedisCacheManager redis = RedisCacheManager.builder(factory)
            .cacheDefaults(RedisCacheConfiguration.defaultCacheConfig()
                .entryTtl(Duration.ofMinutes(5)))
            .build();

        // L1 hit → hızlı, L2 hit → yavaş ama distributed, L3 → DB
        return new CompositeCacheManager(local, redis);
    }
}
```

---

## JVM Tuning

```bash
# Temel JVM flags
java -jar app.jar \
  -Xms512m           # Initial heap size
  -Xmx2g             # Max heap size
  -XX:+UseG1GC       # G1 GC (Java 9+ default, büyük heap için iyi)
  -XX:MaxGCPauseMillis=200  # GC pause target
  -XX:+HeapDumpOnOutOfMemoryError  # OOM'da dump al
  -XX:HeapDumpPath=/tmp/heapdump.hprof
  -Dspring.profiles.active=prod

# GC Log (performance analizi için)
  -Xlog:gc*:file=/var/log/gc.log:time,uptime:filecount=5,filesize=10m
```

### GC Seçimi

```
G1GC (default Java 9+):
- Büyük heap (4GB+)
- Öngörülebilir pause time
- Genel kullanım

ZGC (Java 15+):
- Sub-millisecond pause (< 1ms)
- Çok büyük heap (100GB+)
- Low latency kritikse

ParallelGC:
- Yüksek throughput
- Batch işlemler için
- Pause time önemli değilse
```

---

## Actuator & Metrics

```yaml
# application.yml
management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics,prometheus,loggers
  endpoint:
    health:
      show-details: always

# Prometheus endpoint: /actuator/prometheus
# Grafana ile dashboard
```

```java
// Custom Metrics
@Service
@RequiredArgsConstructor
public class OrderService {
    private final MeterRegistry meterRegistry;

    public Order createOrder(CreateOrderRequest request) {
        // Counter
        meterRegistry.counter("orders.created",
            "paymentMethod", request.getPaymentMethod().name()).increment();

        // Timer
        return meterRegistry.timer("orders.create.duration").record(() -> {
            return doCreateOrder(request);
        });
    }
}

// Gauge — anlık değer (queue depth, active sessions)
Gauge.builder("basket.active.count", basketService, BasketService::getActiveCount)
    .register(meterRegistry);
```

---

## Slow Endpoint Analizi

```java
// Spring AOP ile otomatik timing
@Aspect
@Component
@Slf4j
public class PerformanceAspect {

    @Around("@annotation(org.springframework.web.bind.annotation.RequestMapping) || "
          + "@annotation(org.springframework.web.bind.annotation.GetMapping)")
    public Object measureTime(ProceedingJoinPoint pjp) throws Throwable {
        long start = System.currentTimeMillis();
        Object result = pjp.proceed();
        long duration = System.currentTimeMillis() - start;

        if (duration > 500) {  // 500ms üzeri uyar
            log.warn("SLOW ENDPOINT: {} took {}ms",
                pjp.getSignature().toShortString(), duration);
        }

        return result;
    }
}
```

---

## Getir Performans İyileştirmeleri

```
Calculate Checkout Amounts: %30-40 hızlanma
Sebep: N+1 query, sequential servis çağrıları
Çözüm: Batch fetch, paralel async çağrılar

Update-Basket-Amounts: 500ms → 90ms
Sebep: Her item için ayrı servis çağrısı
Çözüm: Batch API + caching

Change-Product: 900ms → 190ms
Sebep: Gereksiz data fetch
Çözüm: Projection kullan, sadece gerekli field'lar

App açılışı:
Restaurant + tag servisler: Redis JSON cache
Search endpoint: DB index + cache
delivery-types: Migration + cache → 350ms tasarruf
```

---

## Mülakat Soruları

**S: Servisin yavaşladı, nasıl analiz edersin?**
C: 1) P99 latency spike mi yoksa sustained yavaşlık mı?
   2) Son deployment var mı?
   3) New Relic: hangi endpoint yavaş?
   4) Slow query log: DB sorunu mu?
   5) Thread dump: thread'ler bloke mi?
   6) GC log: Full GC spike mi?
   7) External dependency (payment gateway) yavaş mı?

**S: Connection pool neden kritik?**
C: Az pool → thread'ler bağlantı bekler → latency artar → timeout → hata.
   Çok pool → DB bağlantı limiti aşılır → DB çöker.
   Doğru değer: load test + monitoring ile bul.
   Getir'de Redis connection pool krizini yaşadık → restart + limit artırıldı.

**S: Heap OOM nasıl debug edersin?**
C: HeapDumpOnOutOfMemoryError ile dump al.
   JVisualVM veya Eclipse MAT ile analiz.
   Memory leak: tutulmaya devam eden obje → GC root chain'i bul.
   Çözüm: Büyük collection'ları temizle, cache size limitle, pagination ekle.
