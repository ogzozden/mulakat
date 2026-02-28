# Redis Streams

Kafka'nın basit versiyonu. Redis içinde persistent message queue.

---

## Kafka ile Karşılaştırma

```
Redis Streams:
✅ Redis zaten varsa ek altyapı yok
✅ Basit setup
✅ Consumer group desteği
✅ Ordering garantili (single shard)
❌ Throughput Kafka kadar değil (single Redis instance)
❌ Disk-based persistence yok (Redis AOF var ama)
❌ Cross-DC replication zayıf

Kafka:
✅ Çok yüksek throughput
✅ Replay (event sourcing)
✅ Cross-DC replication
✅ Ecosystem (Kafka Connect, Streams)
❌ Ek altyapı (ZooKeeper / KRaft)
❌ Operasyonel karmaşıklık

Ne zaman Redis Streams:
- Zaten Redis kullanan sistemde küçük queue ihtiyacı
- Low-to-medium throughput (10K msg/s yeterli)
- Basit pub/sub yetmez, consumer group gerekiyor
```

---

## Temel Komutlar

```bash
# Producer — Mesaj ekle
XADD order:events * orderId ORD-123 status CREATED userId 456
# * → Auto ID (1705000000000-0 formatı, milliseconds-sequence)
# Belirli ID: XADD stream 1705000000000-0 field value

# Consumer Group oluştur
XGROUP CREATE order:events notification-group $ MKSTREAM
# $ → Sadece yeni mesajları gör (> baştan okumak için)

# Consumer Group'tan oku
XREADGROUP GROUP notification-group worker1 COUNT 10 BLOCK 0 STREAMS order:events >
# > → işlenmemiş mesajlar, BLOCK 0 → mesaj gelene kadar bekle

# Acknowledge (işlendi)
XACK order:events notification-group 1705000000000-0

# Belirli offset'ten oku (replay)
XREAD COUNT 100 STREAMS order:events 0-0  # Baştan
XREAD COUNT 100 STREAMS order:events 1705000000000-0  # Bu ID'den sonra

# Stream bilgisi
XLEN order:events        # Mesaj sayısı
XINFO STREAM order:events
XINFO GROUPS order:events
XINFO CONSUMERS order:events notification-group
```

---

## Spring Redis Streams

```java
// Producer
@Service
@RequiredArgsConstructor
public class OrderEventStreamPublisher {
    private final StringRedisTemplate redisTemplate;
    private final ObjectMapper objectMapper;

    public void publishOrderCreated(Order order) {
        Map<String, String> message = Map.of(
            "orderId", order.getId().toString(),
            "userId", order.getUserId().toString(),
            "status", "CREATED",
            "timestamp", Instant.now().toString()
        );

        redisTemplate.opsForStream()
            .add(StreamRecords.newRecord().in("order:events").ofMap(message));
    }
}

// Consumer
@Component
@RequiredArgsConstructor
@Slf4j
public class OrderStreamConsumer implements StreamListener<String, MapRecord<String, String, String>> {

    @Override
    public void onMessage(MapRecord<String, String, String> message) {
        Map<String, String> body = message.getValue();
        String orderId = body.get("orderId");

        log.info("Processing order: {}", orderId);
        notificationService.sendConfirmation(orderId);
    }
}

// Config
@Configuration
public class RedisStreamConfig {
    @Bean
    public Subscription orderStreamSubscription(
            RedisConnectionFactory factory,
            OrderStreamConsumer consumer) {

        StreamMessageListenerContainer.StreamMessageListenerContainerOptions<String, ?> options =
            StreamMessageListenerContainer.StreamMessageListenerContainerOptions
                .builder()
                .pollTimeout(Duration.ofSeconds(1))
                .build();

        StreamMessageListenerContainer<String, ?> container =
            StreamMessageListenerContainer.create(factory, options);

        Subscription subscription = container.receive(
            Consumer.from("notification-group", "worker-1"),
            StreamOffset.create("order:events", ReadOffset.lastConsumed()),
            consumer
        );

        container.start();
        return subscription;
    }
}
```

---

## Pending Entries (Kayıp Mesaj Önleme)

```bash
# Worker crash yaptı, mesaj pending kaldı
XPENDING order:events notification-group - + 10
# Min ID, Max ID, Count

# Başka worker claim etsin (10 dakika idle kalan)
XAUTOCLAIM order:events notification-group worker2 600000 0-0
# 600000ms = 10 dakika

# Manuel claim
XCLAIM order:events notification-group worker2 600000 1705000000000-0
```

---

## Stream Boyutu Sınırlama

```bash
# Max 1000 mesaj tut (MAXLEN ile)
XADD order:events MAXLEN ~ 1000 * field value
# ~ = approximate (performans için)

# Eski mesajları sil
XTRIM order:events MAXLEN 1000

# TTL ile (Redis 7.0+)
XADD order:events MINID ~ (now-86400000)  # Son 24 saatin mesajları
```

---

## Mülakat Soruları

**S: Redis Streams yerine neden Kafka?**
C: Throughput (Kafka milyonlarca, Redis yüz binlerce).
   Replay (Kafka: 7 gün retention, Redis: sınırlı).
   Ecosystem (Kafka Connect, Kafka Streams).
   Multi-DC replication.
   Redis Streams: Zaten Redis var + basit queue yeter + low throughput.

**S: Redis Streams vs Redis Pub/Sub?**
C: Pub/Sub: Fire-and-forget. Consumer yoksa mesaj kaybolur.
   Streams: Persistent. Consumer sonradan bağlansa da mesajı alır.
   Consumer group: Paralel processing, each message once.
   Prod'da Pub/Sub yerine Streams tercih edilmeli.
