# System Design: Distributed Cache

Scale: 1TB data, 100K req/s

---

## Requirements

```
Functional:
- GET(key) → value
- SET(key, value, ttl?)
- DELETE(key)
- TTL support
- LRU eviction

Non-Functional:
- High availability
- Low latency (< 10ms P99)
- 1TB data, 100K req/s
- Eventual consistency acceptable
```

---

## API

```
GET  /cache/:key          → { value }  veya 404
POST /cache/:key  { value, ttl? }      → 200
DEL  /cache/:key          → 200
```

---

## Core Data Structure

```python
class CacheNode:
    def __init__(self):
        self.data = {}      # key → (value, expiry)

    def get(self, key):
        if key not in self.data:
            return None
        value, expiry = self.data[key]
        if expiry and time.time() > expiry:
            del self.data[key]  # Lazy deletion
            return None
        return value

    def set(self, key, value, ttl=None):
        expiry = time.time() + ttl if ttl else None
        self.data[key] = (value, expiry)

    def delete(self, key):
        self.data.pop(key, None)
```

---

## TTL İmplementasyonu

```
İki yaklaşım:

1. Lazy Deletion (Redis kullanır):
   GET sırasında expire kontrol et
   Artı: Basit, overhead az
   Eksi: Expired key'ler yer kaplar

2. Janitor Process:
   Background thread periyodik temizlik
   Artı: Bellek temiz tutulur
   Eksi: CPU overhead

Redis: Her ikisini birlikte kullanır
- Lazy deletion + periyodik random sample temizliği
```

---

## LRU Eviction

```
Redis Approximate LRU:
- 5 random key seç
- En eski access time'ı olanı evict et
- Gerçek LRU'ya çok yakın, çok daha efektif

Redis eviction policies:
- allkeys-lru: Tüm key'lerden LRU
- volatile-lru: Sadece TTL'li key'lerden LRU
- allkeys-random: Random eviction
- noeviction: Memory dolunca error

volatile-lru kullan: Cache key'lere TTL koy,
LRU eviction sadece onlara uygulansın
```

---

## Scaling: 1TB, 100K req/s

### Capacity Planning

```
50 node × 20GB RAM = 1TB

100K req/s → 100K / 50 node = 2K req/s per node
Read performance sorun değil
```

### Consistent Hashing

```
Problem: Hash ring'e node ekle/çıkar → minimal key migration

Sanal node'lar (vnodes):
Her fiziksel node → N sanal node (uniform distribution)
Node ekle/çıkar → sadece komşu key'ler etkilenir

key → hash → ring'de konumla → hangi node responsible?

GET flow:
Client → Hash(key) → Node A → value döner
```

---

## High Availability

```
Replication Strategies:

1. Primary-Replica (Async):
   Write → Primary → async replicate → Replicas
   Read → Primary veya Replica (staleness risk)
   Primary down → Replica promote (failover)

2. Peer-to-Peer (Gossip Protocol):
   Her node eşit
   Write → herhangi node → gossip ile yayılır
   Cassandra kullanır
   Artı: Single point of failure yok
   Eksi: Consistency zayıf

Getir için öneri: Primary-Replica
Daha az karmaşık, Redis'in native replika yapısı
```

---

## Hot Key Problemi

```
Tek key çok popüler → single shard aşırı yük

Çözüm A: Read Replicas (sadece read hotspot için)
key-hot → Primary + 3 Replica
Read round-robin → 4 node'a dağılım

Çözüm B: Local Cache (Client'ta)
Uygulama instance'ında küçük in-memory cache
Hot key → local cache → network hit yok
Expired TTL → cache yenile

Çözüm C: Key Sharding (Write hotspot için)
key:counter → key:counter-0, key:counter-1, key:counter-2
Write: random suffix seç
Read: hepsini oku, topla (sum/max/merge)
```

---

## Cache Patterns

```
Cache-Aside (Lazy Loading):
App: Cache'e bak → Miss → DB'ye git → Cache'e yaz
Artı: Sadece kullanılan data cache'lenir
Eksi: İlk istek yavaş, stale data riski

Write-Through:
App: DB'ye yaz → Cache'i güncelle (sync)
Artı: Cache her zaman güncel
Eksi: Write latency artar

Write-Behind (Write-Back):
App: Cache'e yaz → Async DB'ye yaz
Artı: Write hızlı
Eksi: Cache crash → data loss riski

Read-Through:
App: Cache'e sor → Miss → Cache DB'den yazar → değer döner
App DB'yi bilmez, cache library halleder
```

---

## Getir Deneyimiyle Bağlantı

```
Restaurant cache (Redis JSON):
- restaurant-service, restaurant-tag-service
- Cache miss → DB'den fetch → Redis'e yaz
- TTL: 5 dakika
- Cache hit rate: %95+
- Sonuç: Uygulama açılışında 350ms iyileştirme

ETA cache:
- Başta ayrı MongoDB collection
- Sonra Redis'e taşındı (read latency dramatik düştü)
- TTL + background update
```

---

## Mülakat Soruları

**S: Cache invalidation nasıl yaparsın?**
C: TTL based (en basit, stale risk var).
   Event-driven: Data değişince cache sil (DB → Kafka → cache invalid).
   Write-through: Her write'ta cache güncelle.
   Trade-off: Consistency vs Latency.

**S: Cache Stampede nasıl önlenir?**
C: Cache key expire → aynı anda binlerce istek DB'ye gider.
   Çözüm 1: Probabilistic early expiration (TTL dolmadan önce yenile)
   Çözüm 2: Mutex lock: sadece bir instance DB'den çeker, diğerleri bekler
   Çözüm 3: Background refresh: TTL'den önce async güncelle

**S: %95 cache hit rate düştüyse?**
C: Monitoring: cache.hit ve cache.miss metric izle.
   Sebep: Memory doldu → eviction arttı (bellek artır).
   Hot key değişti → key distribution bozuldu.
   Yeni feature → cache key'ler değişti.
   Çözüm: memory artır, eviction policy gözden geçir, key stratejisini optimize et.
