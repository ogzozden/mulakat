# Redis — Derinlemesine

---

## Veri Yapıları ve Kullanım Senaryoları

### String

```bash
# Basit cache
SET user:123 '{"name":"Ali","email":"ali@test.com"}' EX 3600  # 1 saat TTL
GET user:123

# Counter (atomic)
INCR page:views:home           # 1 arttır
INCRBY order:count:2024-01 10  # 10 arttır
DECR stock:product:456

# Distributed lock
SET lock:order:789 "worker-1" NX PX 5000  # NX: yoksa set, PX: ms TTL
# true → lock alındı, false → başkası almış
DEL lock:order:789  # İşi bitince serbest bırak
```

### Hash

```bash
# Object cache — field bazında güncelleme
HSET user:123 name "Ali" email "ali@test.com" role "USER"
HGET user:123 name         # Ali
HGETALL user:123           # Tüm field'lar
HDEL user:123 role         # Bir field sil
HINCRBY user:123 loginCount 1  # Atomic artır

# Getir: Restoran bilgileri cache
HSET restaurant:456 name "Burger King" rating "4.5" deliveryFee "9.90"
```

### List

```bash
# Queue (FIFO)
RPUSH notification:queue '{"userId":1,"message":"Order confirmed"}'  # Sona ekle
BLPOP notification:queue 0   # Soldan çek (blocking, 0=sonsuza bekle)

# Stack (LIFO)
LPUSH undo:history action1   # Başa ekle
LPOP undo:history            # Baştan çek

# Capped list (son N item)
LPUSH activity:user:123 "login"
LTRIM activity:user:123 0 99  # Sadece son 100 item tut

# Getir: Notification queue
```

### Sorted Set

```bash
# Leaderboard
ZADD leaderboard 1500 "user:123"
ZADD leaderboard 2300 "user:456"
ZADD leaderboard 900 "user:789"

ZREVRANGE leaderboard 0 9 WITHSCORES  # Top 10 (yüksekten düşüğe)
ZRANK leaderboard "user:123"           # Kaçıncı sırada?
ZINCRBY leaderboard 100 "user:123"     # Score arttır

# Rate Limiting (sliding window)
# Her request: timestamp'i score olarak ekle
ZADD rate:user:123 1705000000000 "req1"
# Son 1 dakikadaki request sayısı
ZCOUNT rate:user:123 (now-60000) now
# Eski entry'leri temizle
ZREMRANGEBYSCORE rate:user:123 -inf (now-60000)

# Getir: Restaurant rating sort
```

### Set

```bash
# Benzersiz koleksiyon
SADD online:users "user:123" "user:456"
SISMEMBER online:users "user:123"  # Var mı? → 1 veya 0
SMEMBERS online:users              # Tümü
SCARD online:users                 # Kaç tane?

# Set operasyonları
SINTERSTORE common:followers result_set setA setB  # Kesişim
SUNIONSTORE all:followers result_set setA setB     # Birleşim
SDIFFSTORE unique:followers result_set setA setB   # Fark

# Getir: Online kullanıcılar, bir restoranı takip edenler
```

### Stream (Kafka-lite)

```bash
# Append-only log
XADD order:events * orderId ORD-123 status CREATED userId 456
# * → otomatik ID (timestamp-sequence)

# Consumer group ile process
XGROUP CREATE order:events notifications-group $ MKSTREAM
XREADGROUP GROUP notifications-group worker1 COUNT 10 STREAMS order:events >
# > → işlenmemiş mesajlar

XACK order:events notifications-group msg-id  # İşlendiğini onayla
```

---

## Pub/Sub

```bash
# Publisher
PUBLISH channel:bids '{"auctionId":1,"bid":150}'

# Subscriber (blocking)
SUBSCRIBE channel:bids
# → Her PUBLISH'te mesaj alır
```

```java
// Spring Redis Pub/Sub
@Configuration
public class RedisConfig {
    @Bean
    public MessageListenerAdapter bidListener(BidUpdateHandler handler) {
        return new MessageListenerAdapter(handler, "handleBidUpdate");
    }

    @Bean
    public RedisMessageListenerContainer listenerContainer(
            RedisConnectionFactory factory,
            MessageListenerAdapter bidListener) {
        RedisMessageListenerContainer container = new RedisMessageListenerContainer();
        container.setConnectionFactory(factory);
        container.addMessageListener(bidListener,
            new PatternTopic("channel:bids"));
        return container;
    }
}

@Component
public class BidUpdateHandler {
    public void handleBidUpdate(String message) {
        BidEvent event = objectMapper.readValue(message, BidEvent.class);
        sseService.broadcast(event);
    }
}
```

---

## Cluster Modu

```
Redis Cluster:
- 16384 hash slot
- Her node → belirli slot range'i
- CLUSTER KEYSLOT mykey → hangi slot?
- {tag} ile aynı node'a zorla: {user:123}:orders

Sharding:
Client → hash(key) % 16384 → Node A/B/C
Cross-slot işlemler → hata!
→ MGET sadece aynı slot'taki key'ler

Sentinel (HA):
Primary + Replica(lar) + Sentinel(lar)
Sentinel primary'yi izler
Primary down → Sentinel vote → Yeni primary elect
```

---

## Eviction Policy

```
memory-policy:

volatile-lru    → TTL'li key'lerden LRU evict (en yaygın)
allkeys-lru     → Tüm key'lerden LRU evict
volatile-ttl    → TTL'si en kısa olan önce evict
volatile-random → TTL'li key'lerden random evict
allkeys-random  → Tüm key'lerden random evict
noeviction      → Dolunca error (dikkatli!)

Getir pratiği: allkeys-lru veya volatile-lru
Cache için: allkeys-lru (tüm key'ler evictable)
Mixed (cache + session): volatile-lru (sadece TTL'liler evict)

Monitoring:
redis-cli INFO stats | grep evicted_keys
# Çok fazla eviction → Memory artır veya key azalt
```

---

## Redis JSON (RedisJSON)

```bash
# Getir: Restaurant service'te kullandık
JSON.SET restaurant:456 $ '{"name":"Burger King","rating":4.5,"tags":["fast-food"]}'
JSON.GET restaurant:456 $
JSON.GET restaurant:456 $.name
JSON.SET restaurant:456 $.rating 4.7  # Partial update (tüm objeyi yeniden set etme)
JSON.ARRAPPEND restaurant:456 $.tags '"american"'
```

---

## Pipeline & Transaction

```java
// Pipeline — Birden fazla command tek roundtrip
List<Object> results = redisTemplate.executePipelined(
    (RedisCallback<Object>) connection -> {
        connection.set("key1".getBytes(), "val1".getBytes());
        connection.set("key2".getBytes(), "val2".getBytes());
        connection.get("key1".getBytes());
        return null;
    }
);

// MULTI/EXEC (Redis Transaction — isolation yok, atomicity var)
SessionCallback<List<Object>> txOps = new SessionCallback<>() {
    public List<Object> execute(RedisOperations ops) {
        ops.multi();
        ops.opsForValue().set("counter", "0");
        ops.opsForValue().increment("counter");
        return ops.exec();
    }
};
redisTemplate.execute(txOps);
```

---

## Mülakat Soruları

**S: Redis'i cache olarak mı, DB olarak mı kullandınız?**
C: İkisi de. Cache: Restaurant, tag, ETA bilgileri (TTL ile).
   Distributed lock: Scheduler'ın tek instance çalışması için.
   Session store: User session (TTL).
   Pub/Sub: SSE broadcast.
   Redis JSON: Karmaşık obje cache (restaurant-tag-service).

**S: Redis down olunca ne oluyor?**
C: Cache-Aside'da: DB'den devam, yavaş ama çalışıyor.
   Circuit breaker ile Redis'i izole et.
   Getir: Redis bağlantı krizinde connection pool limit artırıp restart.
   Ders: Connection pool monitor + alert önemli.

**S: Redis vs Memcached?**
C: Redis: Zengin veri yapıları, persistence, Pub/Sub, Cluster, Lua scripting.
   Memcached: Basit key-value, multi-thread, çok basit cache için.
   Neredeyse her modern sistemde Redis tercih edilir.
