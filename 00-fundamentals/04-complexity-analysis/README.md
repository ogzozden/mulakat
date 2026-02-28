# Complexity Analysis & Back-of-Envelope

---

## Big O Notation

Girdi büyüdükçe çalışma süresi / bellek nasıl büyür?

```
O(1)       → Sabit (hash map lookup, array index)
O(log n)   → Binary search, balanced tree
O(n)       → Tek geçiş, linear scan
O(n log n) → Efficient sort (merge sort, quick sort)
O(n²)      → İç içe loop → TEHLIKE
O(2ⁿ)      → Recursive subset → asla production'da
O(n!)      → Permutation → asla production'da
```

### Gerçek Hayat Örnekleri

```java
// O(1) — Array index, HashMap.get()
Map<Long, User> userCache = new HashMap<>();
User user = userCache.get(userId);  // O(1)

// O(log n) — Binary search, TreeMap
TreeMap<Instant, Event> timeline = new TreeMap<>();
timeline.floorEntry(searchTime);  // O(log n)

// O(n) — Liste dolaşma
orders.stream()
    .filter(o -> o.getStatus() == PENDING)
    .collect(toList());  // O(n)

// O(n²) — İÇ İÇE LOOP — KAÇIN!
// Code review'da bunu yakala!
for (Order order : orders) {           // n
    for (OrderItem item : order.getItems()) {  // n
        // O(n²) → 1000 order × 10 item = 10,000 işlem
        // 10,000 order × 10 item = 100,000 işlem
    }
}

// Daha iyi: önce map yap, sonra lookup (O(n))
Map<Long, OrderItem> itemMap = items.stream()
    .collect(toMap(OrderItem::getId, i -> i));
for (Order order : orders) {
    OrderItem item = itemMap.get(order.getItemId());  // O(1)
}
```

### Karmaşıklık Örnekleri

```java
// O(n log n) — Sort
orders.sort(Comparator.comparing(Order::getCreatedAt));

// O(1) Space — In-place reverse
void reverse(int[] arr) {
    int left = 0, right = arr.length - 1;
    while (left < right) {
        int tmp = arr[left];
        arr[left++] = arr[right];
        arr[right--] = tmp;
    }
}

// O(n) Space — New array
int[] reversed = IntStream.range(0, arr.length)
    .map(i -> arr[arr.length - 1 - i])
    .toArray();
```

---

## Back-of-Envelope (Sistem Tasarımı için)

### Temel Sayılar

```
1 gün    = 86,400 saniye ≈ 10^5 saniye
1 yıl    = ~3 × 10^7 saniye

Prefix:
KB = 10^3  byte
MB = 10^6  byte
GB = 10^9  byte
TB = 10^12 byte
PB = 10^15 byte

Ağ gecikmeleri (yaklaşık):
L1 cache       = 1 ns
RAM            = 100 ns
SSD            = 100 μs (0.1 ms)
Aynı DC HTTP   = 1 ms
Cross-DC HTTP  = 100 ms
```

### QPS (Queries Per Second) Hesaplama

```
Örnek: Getir Yemek
MAU: 10M kullanıcı
DAU: MAU × %10 = 1M aktif/gün

Sipariş oranı: 1M kullanıcı × 1 sipariş/gün = 1M sipariş/gün
QPS = 1M / 10^5 = 10 write/s (order creation)

Checkout görüntüleme (read): 10× = 100 read/s

Peak traffic: Öğle/akşam yemeği 3× = 300 read/s (peak)

Veri boyutu:
1 order = ~2KB
1M order/gün × 2KB = 2GB/gün
1 yıl = 2GB × 365 = ~730GB
5 yıl = ~3.6TB → Sharding gerekiyor
```

### URL Shortener Örneği

```
100M URL/gün yeni oluşturma
QPS (write) = 100M / 10^5 = 1,000 write/s

Read/Write = 100:1
QPS (read) = 100,000 read/s

URL boyutu: 500 bytes ortalama
1,000 write/s × 500B × 86,400s = 43GB/gün
10 yıl = 43GB × 365 × 10 = ~157TB

→ Partitioning, Object Storage gerekiyor
```

### Distributed Cache Örneği

```
Verilen:
- 1TB data
- 100K req/s

Çözüm:
- 50 node × 20GB RAM = 1TB
- 100K / 50 = 2K req/s per node → makul
- Network: 100K × 1KB (avg value) = 100MB/s → standart NIC yeterli

Cache hit oranı etkisi:
- %90 hit: DB'ye giden = 10K req/s → DB yük = 10K/s
- %99 hit: DB'ye giden = 1K req/s → çok daha iyi
```

---

## İnce Notlar

### HashMap vs TreeMap

```
HashMap:
- get/put/remove: O(1) average
- Sırasız
- Null key kabul eder

TreeMap:
- get/put/remove: O(log n)
- Sorted (natural order veya Comparator)
- Null key kabul etmez
- Range query: subMap(), floorEntry(), ceilingEntry()

Ne zaman TreeMap:
- "En son 10 event"
- "Fiyat aralığındaki ürünler"
- Sıralı iterasyon gerekince
```

### ArrayList vs LinkedList

```
ArrayList:
- Random access: O(1)
- Add end: O(1) amortized
- Add/remove middle: O(n) — shift gerekir
- Bellek: compact

LinkedList:
- Random access: O(n)
- Add/remove any: O(1) (node reference biliniyorsa)
- Bellek: her node için pointer overhead

Pratikte: Neredeyse her zaman ArrayList
LinkedList sadece çok sık head/tail ekleme/silme varsa
```

---

## Mülakat Soruları

**S: Production kodunda O(n²) gördün mü, ne yaptın?**
C: Evet. Basket item validasyonunda nested loop vardı.
   İç listeyi önce Map'e dönüştürerek O(n)'e indirdim.
   Performance monitoring'de 500ms → 90ms oldu.

**S: 1B kullanıcı için sistem tasarlarsan ne değişir?**
C: QPS = 1B / 10^5 = 10K/s (write), 1M/s (read 100×).
   Single DB yetmez → sharding.
   Single server yetmez → horizontal scale.
   Network: CDN, edge caching, multi-region.
   Latency: cross-DC 100ms → kullanıcıya yakın region.

**S: Back of envelope ne zaman yaparsın?**
C: System design başında scale'i anlamak için.
   Hangi DB kaç node, cache boyutu, network bandwidth.
   Interviewer'a "önce ölçeği anlayalım" demek iyi practice.
