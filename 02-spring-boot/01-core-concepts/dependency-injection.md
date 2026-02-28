# Spring Boot Core: Dependency Injection & Bean Lifecycle

---

## IoC (Inversion of Control)

```
Geleneksel: Sen objeyi yaratırsın
    OrderService service = new OrderService(new OrderRepository());

Spring IoC: Spring yaratır, sana verir
    @Service OrderService → Spring yönetir
    @Autowired ile istersen → Spring inject eder
```

---

## @Autowired — 3 Yöntem

### 1. Field Injection (Kullanma!)

```java
@Service
public class OrderService {
    @Autowired
    private OrderRepository orderRepository;  // ❌ Kötü

    // Sorunları:
    // - Test'te mock inject etmek zor
    // - final olamaz (immutable değil)
    // - Circular dependency'yi gizler
    // - Spring olmadan instantiate edilemez
}
```

### 2. Setter Injection (Opsiyonel dependency için)

```java
@Service
public class OrderService {
    private NotificationService notificationService;

    @Autowired(required = false)  // Opsiyonel dependency
    public void setNotificationService(NotificationService notificationService) {
        this.notificationService = notificationService;
    }
}
```

### 3. Constructor Injection (Best Practice!)

```java
@Service
public class OrderService {
    private final OrderRepository orderRepository;
    private final PaymentService paymentService;

    // @Autowired opsiyonel (Spring 4.3+, tek constructor varsa otomatik)
    public OrderService(OrderRepository orderRepository,
                        PaymentService paymentService) {
        this.orderRepository = orderRepository;
        this.paymentService = paymentService;
    }

    // Avantajlar:
    // ✅ final field → immutable → thread-safe
    // ✅ Test'te new OrderService(mockRepo, mockPayment) — kolay
    // ✅ Circular dependency → fail-fast (startup'ta hata)
    // ✅ Dependency'ler açıkça görünür
}

// Lombok ile daha temiz:
@Service
@RequiredArgsConstructor  // final field'lar için constructor üretir
public class OrderService {
    private final OrderRepository orderRepository;
    private final PaymentService paymentService;
}
```

---

## Bean Scopes

```java
// Singleton (default) — Uygulama boyunca tek instance
@Service  // veya @Component, @Repository, @Controller
public class OrderService { }

// Prototype — Her inject'te yeni instance
@Component
@Scope("prototype")
public class ReportGenerator { }

// Request — Her HTTP request için yeni (web uygulamalarında)
@Component
@Scope(value = WebApplicationContext.SCOPE_REQUEST,
       proxyMode = ScopedProxyMode.TARGET_CLASS)
public class RequestContext { }

// Session — Her kullanıcı session'ı için
@Component
@Scope(value = WebApplicationContext.SCOPE_SESSION,
       proxyMode = ScopedProxyMode.TARGET_CLASS)
public class UserPreferences { }
```

---

## Bean Lifecycle

```
1. Bean Definition okuması
   @ComponentScan → class'ları tarar
   @Bean method'ları bulur

2. BeanDefinition register
   ApplicationContext'e kaydedilir

3. Instantiation
   Constructor çağrılır

4. Dependency Injection
   @Autowired, constructor injection

5. @PostConstruct
   İlk kullanımdan önce initialization

6. Bean ready → Kullanılabilir

7. ApplicationContext kapanırken: @PreDestroy
```

```java
@Service
@RequiredArgsConstructor
public class CacheService {
    private final RedisTemplate<String, Object> redisTemplate;
    private final CacheLoader cacheLoader;

    @PostConstruct
    public void init() {
        // Bean hazır, dependency'ler inject edildi
        // Warm-up cache, connection test, vb.
        log.info("CacheService initialized, warming up...");
        cacheLoader.warmUp();
    }

    @PreDestroy
    public void cleanup() {
        // Uygulama kapanırken
        // Connection'ları kapat, resource'ları temizle
        log.info("CacheService shutting down...");
        redisTemplate.getConnectionFactory().getConnection().close();
    }
}
```

---

## AOP (Aspect-Oriented Programming)

Cross-cutting concern'leri (logging, security, transaction) merkezi hale getirme.

```java
// Her method için logging yazmak yerine:
// ❌ Kötü:
public Order createOrder(CreateOrderRequest request) {
    log.info("createOrder started, userId: {}", request.getUserId());
    // ... business logic
    log.info("createOrder completed, orderId: {}", order.getId());
    return order;
}

// ✅ İyi: AOP ile
@Aspect
@Component
public class LoggingAspect {

    @Around("@annotation(Loggable)")
    public Object logMethodCall(ProceedingJoinPoint joinPoint) throws Throwable {
        String methodName = joinPoint.getSignature().getName();
        log.info("{} started with args: {}", methodName, joinPoint.getArgs());
        long start = System.currentTimeMillis();

        Object result = joinPoint.proceed();  // Asıl method'u çağır

        long duration = System.currentTimeMillis() - start;
        log.info("{} completed in {}ms", methodName, duration);
        return result;
    }
}

@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface Loggable { }

// Kullanım
@Service
public class OrderService {
    @Loggable
    public Order createOrder(CreateOrderRequest request) {
        // Sadece business logic
    }
}
```

### Spring'in AOP Kullandığı Yerler

```
@Transactional → Transaction AOP
@Cacheable     → Cache AOP
@Async         → Async execution AOP
@Secured       → Security AOP
@Retryable     → Retry AOP
```

---

## @Transactional Detayları

```java
@Service
public class OrderService {

    // Default: REQUIRED (mevcut transaction varsa kullan, yoksa aç)
    @Transactional
    public Order createOrder(CreateOrderRequest request) {
        Order order = orderRepository.save(new Order(request));
        paymentService.charge(order);  // Bu method da @Transactional ise
                                        // aynı transaction'ı kullanır
        return order;
    }

    // REQUIRES_NEW: Her zaman yeni transaction aç
    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void logAudit(String event) {
        // Ana transaction rollback olsa bile bu commit edilir
        auditRepository.save(new AuditLog(event));
    }

    // Readonly: Read optimizasyonu + accidental write koruması
    @Transactional(readOnly = true)
    public List<Order> getOrders(Long userId) {
        return orderRepository.findByUserId(userId);
    }

    // Timeout
    @Transactional(timeout = 5)  // 5 saniye
    public void processLargeOrder(Order order) { }

    // Isolation level
    @Transactional(isolation = Isolation.SERIALIZABLE)
    public void criticalOperation() { }
}
```

### Self-Invocation Problemi (Sık Sorulan!)

```java
@Service
public class OrderService {

    @Transactional
    public void createOrder(Order order) {
        // ❌ self-invocation — @Transactional çalışmaz!
        this.sendNotification(order);
        // Neden? Spring AOP proxy üzerinden çalışır.
        // this.method() doğrudan çağrı → proxy atlanır → AOP yok
    }

    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void sendNotification(Order order) {
        // Bu transaction açılmaz!
    }
}

// Çözüm 1: Başka bir Bean'e taşı
// Çözüm 2: ApplicationContext.getBean() ile self inject (kötü pratik)
// Çözüm 3: @Async ile farklı thread (farklı transaction otomatik)
```

---

## Mülakat Soruları

**S: @Autowired field vs constructor injection farkı?**
C: Constructor injection tercih edilir. Final field → immutable → thread-safe.
   Test'te Spring olmadan mock inject edilebilir. Circular dependency
   startup'ta yakalar. Field injection anti-pattern.

**S: @Transactional nasıl çalışır?**
C: AOP proxy. Spring method çağrısını intercept eder, transaction açar,
   method'u çalıştırır, commit veya rollback yapar.
   Sadece public method'larda çalışır. Same-class self-invocation'da çalışmaz.

**S: Singleton bean thread-safe mi?**
C: Spring Singleton = tek instance, ama thread-safe değil.
   Shared mutable state'ten kaçın. Instance variable kullanma.
   Stateless bean yaz. Thread-safe olması gerekiyorsa synchronized veya
   ThreadLocal kullan. Service/Repository bean'ler genellikle stateless.

**S: Bean yaratma sırasını kontrol edebilir misin?**
C: @DependsOn, @Lazy, @Order annotation'ları. Ama çok fazla bean
   ordering bağımlılığı design problemi işareti.
