# Spring Data JPA: Transactions & Locking

---

## N+1 Sorunu (En Sık Sorulan!)

```java
// ❌ N+1 Problem:
List<Order> orders = orderRepository.findAll();
// 1 query: SELECT * FROM orders
for (Order order : orders) {
    order.getItems().size();  // Her order için 1 query → N query
}
// Toplam: 1 + N query

// ✅ Çözüm 1: JOIN FETCH
@Query("SELECT o FROM Order o JOIN FETCH o.items WHERE o.userId = :userId")
List<Order> findByUserIdWithItems(@Param("userId") Long userId);

// ✅ Çözüm 2: @EntityGraph
@EntityGraph(attributePaths = {"items", "items.product"})
List<Order> findByUserId(Long userId);

// ✅ Çözüm 3: Batch fetching
@OneToMany(fetch = FetchType.LAZY)
@BatchSize(size = 50)  // 50'lik gruplar halinde fetch
private List<OrderItem> items;

// ✅ Çözüm 4: DTO Projection
@Query("SELECT new com.example.OrderDTO(o.id, o.status, i.name) " +
       "FROM Order o JOIN o.items i WHERE o.userId = :userId")
List<OrderDTO> findOrderSummaryByUserId(@Param("userId") Long userId);
```

---

## Locking Stratejileri

### Optimistic Locking

```java
@Entity
public class Product {
    @Id
    private Long id;

    private int stock;

    @Version  // Hibernate yönetir
    private Long version;
}

// Kullanım:
// Thread A okur: stock=10, version=5
// Thread B okur: stock=10, version=5
// Thread A günceller:
//   UPDATE products SET stock=9, version=6 WHERE id=? AND version=5
//   → Başarılı (version=5 hala mevcut)
// Thread B günceller:
//   UPDATE products SET stock=9, version=6 WHERE id=? AND version=5
//   → BAŞARISIZ (version artık 6) → OptimisticLockException

// Retry Logic
@Retryable(value = OptimisticLockException.class, maxAttempts = 3)
@Transactional
public void decrementStock(Long productId) {
    Product product = productRepository.findById(productId).orElseThrow();
    if (product.getStock() <= 0) throw new OutOfStockException();
    product.setStock(product.getStock() - 1);
    productRepository.save(product);
}
```

### Pessimistic Locking

```java
// PESSIMISTIC_WRITE: SELECT ... FOR UPDATE
// Row'u kilitler, diğer transaction'lar bekler
@Lock(LockModeType.PESSIMISTIC_WRITE)
@Query("SELECT p FROM Product p WHERE p.id = :id")
Optional<Product> findByIdForUpdate(@Param("id") Long id);

// Kullanım:
@Transactional
public void decrementStock(Long productId) {
    Product product = productRepository
        .findByIdForUpdate(productId)  // Row kilitlendi
        .orElseThrow();
    // Diğer thread'ler bu satır için bekler
    product.setStock(product.getStock() - 1);
    productRepository.save(product);
    // Transaction commit → kilit kalkar
}

// Deadlock Riski:
// Thread A: Order lock → Product lock bekleniyor
// Thread B: Product lock → Order lock bekleniyor
// → Deadlock!

// Önlem: Lock sırasını standart yap
// Her zaman: Product → Order (alfabetik veya entity ID sırasıyla)
```

### Atomic Update (En İyi Seçenek)

```java
// DB seviyesinde atomik → lock yok, race condition yok
@Modifying
@Transactional
@Query("UPDATE Product p SET p.stock = p.stock - 1 " +
       "WHERE p.id = :id AND p.stock > 0")
int decrementStock(@Param("id") Long id);

// Kullanım:
int updated = productRepository.decrementStock(productId);
if (updated == 0) {
    throw new OutOfStockException("Product " + productId);
}
```

---

## Transaction Propagation

```java
@Service
public class OrderService {

    // REQUIRED (default): Mevcut transaction varsa kullan, yoksa aç
    @Transactional
    public void createOrder(Order order) {
        orderRepository.save(order);
        auditService.log("order.created");  // Aynı transaction!
        // Rollback olursa audit da rollback
    }

    // REQUIRES_NEW: Her zaman yeni transaction
    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void log(String event) {
        // Ana transaction fail olsa bile bu commit edilir
        // Örn: Audit log'un kaybolmaması için
        auditRepository.save(new AuditLog(event));
    }

    // NOT_SUPPORTED: Transaction olmadan çalış
    @Transactional(propagation = Propagation.NOT_SUPPORTED)
    public void readonlyOperation() { }

    // NEVER: Transaction varsa exception fırlat
    @Transactional(propagation = Propagation.NEVER)
    public void nonTransactionalMethod() { }
}
```

---

## Isolation Levels

```
READ UNCOMMITTED  → Dirty read var (neredeyse hiç kullanılmaz)
READ COMMITTED    → Default (PostgreSQL). Dirty read yok.
REPEATABLE READ   → Same read → same result. MySQL default.
SERIALIZABLE      → En güçlü. Phantom read yok. Çok yavaş.

Phantom Read:
Transaction A: SELECT COUNT(*) FROM orders WHERE status='PENDING' → 10
Transaction B: INSERT INTO orders (PENDING) → commit
Transaction A: SELECT COUNT(*) FROM orders WHERE status='PENDING' → 11  ← Phantom!

Online Auction gibi kritik durumlar için SERIALIZABLE veya
application-level locking (optimistic/pessimistic).
```

---

## Performance İpuçları

```java
// 1. Batch Size (Hibernate)
spring.jpa.properties.hibernate.jdbc.batch_size=50
spring.jpa.properties.hibernate.order_inserts=true
spring.jpa.properties.hibernate.order_updates=true

// 2. Read-only Transaction
@Transactional(readOnly = true)
public List<OrderDTO> getOrders(Long userId) {
    // Hibernate dirty checking devre dışı → hız
    return orderRepository.findByUserId(userId);
}

// 3. Projection (Sadece gerekli field'lar)
public interface OrderSummary {
    Long getId();
    String getStatus();
    BigDecimal getTotalAmount();
}

List<OrderSummary> findByUserId(Long userId);
// SELECT id, status, total_amount FROM orders WHERE user_id=?
// Tüm column'ları çekmiyor

// 4. Pagination
Page<Order> findByUserId(Long userId, Pageable pageable);
// Kullanım:
Pageable page = PageRequest.of(0, 20, Sort.by("createdAt").descending());
Page<Order> orders = orderRepository.findByUserId(userId, page);

// 5. First/Top N
Optional<Order> findFirstByUserIdOrderByCreatedAtDesc(Long userId);
List<Order> findTop5ByUserIdOrderByCreatedAtDesc(Long userId);
```

---

## Mülakat Soruları

**S: N+1 sorunu nedir ve nasıl çözersin?**
C: Bir collection fetch edilirken, her parent için ayrı child query'si
   çalışması. 1 parent query + N child query = N+1.
   Çözüm: JOIN FETCH, @EntityGraph, Batch size, veya DTO projection.
   Production'da: Slow query log + query count metric.

**S: Optimistic vs Pessimistic locking ne zaman?**
C: Optimistic: Low contention (çarpışma az), yüksek throughput,
   retry kabul edilebilir. Read-heavy sistemler için.
   Pessimistic: High contention (çok çarpışma), retry istenmiyor.
   Stok gibi kritik resource'lar için.
   En iyi: Atomic update (WHERE stock > 0).

**S: @Transactional readOnly ne yapar?**
C: Hibernate dirty checking'i devre dışı bırakır (değişen entity'leri
   takip etmez). Performans iyileşir. Read replica'ya yönlendirmeye
   izin verir. Accidental write'ları önler.

**S: Deadlock nasıl önlenir?**
C: Lock sırasını tutarlı yap (her zaman aynı sırayla lock al).
   Transaction süresini kısa tut.
   Gereksiz lock'tan kaçın.
   Timeout ayarla: @Transactional(timeout=5).
   Atomik update kullan (lock'tan kaçın).
