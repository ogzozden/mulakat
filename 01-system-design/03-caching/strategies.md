# Caching Stratejileri

---

## Neden Cache?

```
DB query: 10-100ms
Redis cache: < 1ms

Getir örneği:
Restaurant service: DB'den yükle → 200ms
Redis cache (JSON): → 5ms
→ 40× hız artışı
→ DB yükü %90 azaldı
```

---

## Cache Stratejileri

### 1. Cache-Aside (Lazy Loading) ← En Yaygın

```
Okuma:
App → Cache?
    → HIT: Değeri döndür
    → MISS: DB'den oku → Cache'e yaz → Değeri döndür

Yazma:
App → DB'ye yaz → Cache'i invalidate et (sil)
```

```java
// Spring @Cacheable
@Service
public class RestaurantService {

    @Cacheable(value = "restaurants", key = "#restaurantId",
               unless = "#result == null")
    public Restaurant findById(Long restaurantId) {
        return restaurantRepository.findById(restaurantId).orElseThrow();
    }

    @CacheEvict(value = "restaurants", key = "#restaurant.id")
    public Restaurant update(Restaurant restaurant) {
        return restaurantRepository.save(restaurant);
    }
}

// application.yml
spring:
  cache:
    type: redis
  data:
    redis:
      ttl: 300  # 5 dakika
```

**Artılar:** Sadece kullanılan data cache'lenir. Cache down → DB'den devam.
**Eksiler:** İlk istek yavaş (cold start). Write sonrası stale data.

---

### 2. Write-Through

```
Yazma:
App → DB'ye yaz + Cache'e yaz (sync, aynı anda)

Okuma:
App → Cache? → HIT her zaman (güncel veri)
             → MISS: (teorik, ilk populate'dan sonra)
```

**Artılar:** Cache her zaman güncel.
**Eksiler:** Write latency artar. Yazılmayan data da cache'e girer.

```java
@CachePut(value = "restaurants", key = "#result.id")
public Restaurant update(Restaurant restaurant) {
    return restaurantRepository.save(restaurant);
    // @CachePut: metod çalıştıktan sonra cache günceller
}
```

---

### 3. Write-Behind (Write-Back)

```
Yazma:
App → Cache'e yaz → Async DB'ye yaz (background)

Okuma:
App → Cache'den oku (güncel, hızlı)
```

**Artılar:** Write çok hızlı (async DB).
**Eksiler:** Cache crash → veri kaybı! Karmaşık implementasyon.

**Ne zaman:** Çok yüksek write throughput, küçük veri kaybı kabul edilebilir.
Örn: View counter, like sayısı.

---

### 4. Read-Through

```
App sadece cache'e sorar.
Cache miss → Cache otomatik DB'den yükler (app bilmez)
Cache library halleder.
```

**Artılar:** App DB'yi bilmez. Cache miss şeffaf.
**Eksiler:** Cache library desteği gerekir. İlk istek yavaş.

---

## Cache Invalidation (En Zor Problem!)

```
"There are only two hard things in Computer Science:
 cache invalidation and naming things." — Phil Karlton
```

### Stratejiler

```
1. TTL (Time-To-Live) — En Basit
   Her key için expire süresi.
   TTL sonunda otomatik silinir.
   Artı: Basit. Eksi: Stale data TTL süresince görünebilir.

2. Event-Driven Invalidation
   DB değişti → Event publish → Cache consumer siler.
   Artı: Anlık. Eksi: Event lag olabilir.

3. Write-Through / Write-Behind
   Her write'ta cache güncellenir.
   Artı: Stale yok. Eksi: Write overhead.

4. Cache-Aside + Short TTL
   TTL kısa tut (30s-5min). Stale window küçük.
   Practical çözüm.
```

### Getir Örneği

```
Restaurant cache:
- TTL: 5 dakika (kısa → stale max 5 dakika)
- Restaurant güncellenir → CacheEvict event'i

Tag cache:
- TTL: 30 dakika (tag değişikliği nadir)

ETA cache:
- TTL: 30 saniye (sürekli değişiyor)
- Write-through + TTL kombinasyonu
```

---

## Cache Sorunları

### 1. Cache Stampede (Thundering Herd)

```
Problem:
Popüler key expire oldu → Aynı anda binlerce istek DB'ye gider
DB aniden aşırı yüklendi → Yavaşladı → Daha fazla timeout → Kriz!

Çözümler:

A. Probabilistic Early Expiration (Redis kullanır):
   TTL'den biraz önce rastgele % ihtimalle yenile
   → Key asla tam olarak expire olmaz

B. Mutex Lock:
   Cache miss → Lock al → DB'den fetch → Cache'e yaz → Lock bırak
   Diğerleri lock'u bekler, gelince cache'den okur

C. Background Refresh:
   TTL dolmadan önce arka planda async güncelle
   Key asla expire olmaz, hep güncel
```

```java
// Mutex lock ile Cache Stampede önleme
public Restaurant getRestaurant(Long id) {
    Restaurant cached = redisTemplate.opsForValue().get("restaurant:" + id);
    if (cached != null) return cached;

    // Lock al (expire: 5s — deadlock önleme)
    Boolean locked = redisTemplate.opsForValue()
        .setIfAbsent("lock:restaurant:" + id, "locked", 5, TimeUnit.SECONDS);

    if (Boolean.TRUE.equals(locked)) {
        // Sadece bu thread fetch eder
        Restaurant restaurant = restaurantRepository.findById(id).orElseThrow();
        redisTemplate.opsForValue().set("restaurant:" + id, restaurant,
            5, TimeUnit.MINUTES);
        redisTemplate.delete("lock:restaurant:" + id);
        return restaurant;
    } else {
        // Başkası fetch ediyor, bekle ve cache'den oku
        Thread.sleep(100);
        return getRestaurant(id);  // Retry
    }
}
```

### 2. Cache Penetration (Boş Sonuç)

```
Problem:
Olmayan key sürekli sorgulanıyor → Her seferinde DB hit
DDoS senaryosu: Random olmayan ID'lerle istek yağmuru

Çözüm:
Null value'yu cache'le (TTL kısa, 30s)
redisTemplate.set("product:999999", "NULL", 30, SECONDS)
Bir sonraki istek: "NULL" görür → DB'ye gitmez

Daha iyi: Bloom Filter
Olmayan key'i kesinlikle bilir, var mı bilmez.
Bloom filter "hayır" derse → DB'ye git bile
```

### 3. Hot Key (Tekil Yoğunluk)

```
Çok popüler tek key → Tek Redis node aşırı yük

Çözümler:
A. Local Cache (In-process):
   JVM içinde küçük Caffeine cache
   Hot key → Local → Redis'e bile gitme

B. Read Replicas:
   Hot key → birden fazla Redis replica'ya dağıt

C. Key Splitting:
   restaurant:1 → restaurant:1:shard-0, restaurant:1:shard-1
   Write: hepsine yaz
   Read: random shard seç
```

---

## Redis Veri Yapıları

```java
// String — Basit cache, counter, session
ops.set("session:" + userId, token, 1, HOURS);
ops.increment("page:views:" + pageId);

// Hash — Object cache (field bazında güncelleme)
ops.put("user:" + userId, "name", "Ali");
ops.put("user:" + userId, "email", "ali@test.com");
Map<String, String> user = ops.entries("user:" + userId);

// List — Timeline, queue
ops.rightPush("feed:" + userId, post);
ops.range("feed:" + userId, 0, 9);  // Son 10 post

// Sorted Set — Leaderboard, rate limiting
ops.add("leaderboard", userId, score);
ops.reverseRange("leaderboard", 0, 9);  // Top 10

// Set — Benzersiz koleksiyon
ops.add("online-users", userId);
ops.isMember("online-users", userId);

// JSON (RedisJSON modülü) — Getir'de kullandık
jsonOps.set("restaurant:" + id, "$", restaurant);
Restaurant r = jsonOps.get("restaurant:" + id, Restaurant.class);
```

---

## Mülakat Soruları

**S: Cache invalidation stratejin ne?**
C: Cache-Aside + TTL (primer strateji). TTL süresini iş domainına göre
   seç (restaurant 5dk, ETA 30sn). Write anında CacheEvict.
   Kritik data için event-driven invalidation (Kafka event → cache sil).

**S: Cache hit rate %60'a düştü, ne yaparsın?**
C: Önce monitoring: hangi key'ler miss? TTL çok kısa mı?
   Memory doldu mu, eviction var mı?
   Yeni feature mı eklendi (farklı key pattern)?
   Çözüm: TTL artır veya Memory artır veya Eviction policy değiştir.

**S: Redis down olursa ne olur?**
C: Cache-Aside'da: DB'den devam. DB yükü artar.
   Circuit breaker ile Redis'i izole et — Redis down → direkt DB.
   Monitoring: Cache miss rate arttıysa alert.
   Getir'de: Redis bağlantı hatası krizini yaşadık, connection pool
   tükenmişti → restart + pool limit artırıldı.
