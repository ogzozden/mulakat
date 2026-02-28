# Apache Kafka — Derinlemesine

---

## Temel Kavramlar

```
Topic: Log dosyası gibi. Her event append edilir. Silinmez (retention süresi kadar).
Partition: Topic'in paralel bölümleri.
           Ordering sadece partition içinde garantili.
Offset: Partition içindeki pozisyon numarası (0'dan başlar).
Producer: Event gönderir.
Consumer: Event okur (offset takip eder).
Consumer Group: Bir topic'i paralel işleyen consumer'lar.
               Her partition → sadece bir consumer (group içinde).
Broker: Kafka sunucusu.
```

---

## Partition & Consumer Group

```
Topic: order-events (4 partition)

Partition 0 ─────────────────▶ Consumer A (Group: refund-service)
Partition 1 ─────────────────▶ Consumer B (Group: refund-service)
Partition 2 ─────────────────▶ Consumer C (Group: refund-service)
Partition 3 ─────────────────▶ Consumer A veya D (Group: refund-service)

Kural: Max parallelism = Partition sayısı
4 partition → Max 4 consumer efektif çalışır (5. consumer idle)

Consumer sayısı < Partition sayısı:
Consumer A → Partition 0 + 1
Consumer B → Partition 2 + 3

Farklı consumer group'lar → bağımsız offset
Group: refund-service   → kendi offset'i
Group: analytics        → kendi offset'i
İkisi de aynı event'leri görür (replay gibi)
```

---

## Ordering Garantisi

```
⚠️ Ordering sadece partition içinde garantili!

Aynı orderId'nin event'lerini sıralı işlemek için:
kafkaTemplate.send("order-events", orderId.toString(), event);
                   topic           KEY              value

Kafka: hash(key) % partitionCount → aynı partition
Aynı orderId → her zaman aynı partition → ordering garantili
```

---

## Producer Config

```java
@Configuration
public class KafkaProducerConfig {
    @Bean
    public ProducerFactory<String, Object> producerFactory() {
        Map<String, Object> config = new HashMap<>();
        config.put(ProducerConfig.BOOTSTRAP_SERVERS_CONFIG, "kafka:9092");
        config.put(ProducerConfig.KEY_SERIALIZER_CLASS_CONFIG, StringSerializer.class);
        config.put(ProducerConfig.VALUE_SERIALIZER_CLASS_CONFIG, JsonSerializer.class);

        // Reliability
        config.put(ProducerConfig.ACKS_CONFIG, "all");        // Tüm replica'lar onaylasın
        config.put(ProducerConfig.RETRIES_CONFIG, 3);
        config.put(ProducerConfig.RETRY_BACKOFF_MS_CONFIG, 1000);

        // Idempotent producer (exactly-once at producer level)
        config.put(ProducerConfig.ENABLE_IDEMPOTENCE_CONFIG, true);

        // Batch & Throughput
        config.put(ProducerConfig.LINGER_MS_CONFIG, 10);      // 10ms bekle, batch yap
        config.put(ProducerConfig.BATCH_SIZE_CONFIG, 16384);   // 16KB batch

        return new DefaultKafkaProducerFactory<>(config);
    }
}
```

---

## Consumer Config

```java
@Configuration
public class KafkaConsumerConfig {
    @Bean
    public ConsumerFactory<String, Object> consumerFactory() {
        Map<String, Object> config = new HashMap<>();
        config.put(ConsumerConfig.BOOTSTRAP_SERVERS_CONFIG, "kafka:9092");
        config.put(ConsumerConfig.GROUP_ID_CONFIG, "refund-service");
        config.put(ConsumerConfig.AUTO_OFFSET_RESET_CONFIG, "earliest");  // İlk kez en baştan

        // Manuel commit (at-least-once)
        config.put(ConsumerConfig.ENABLE_AUTO_COMMIT_CONFIG, false);

        return new DefaultKafkaConsumerFactory<>(config);
    }
}

// Listener
@KafkaListener(topics = "order-refund-requested",
               groupId = "refund-service",
               concurrency = "3")  // 3 thread (3 partition için)
public void handleRefundRequest(
        ConsumerRecord<String, OrderRefundEvent> record,
        Acknowledgment ack) {
    try {
        refundService.processRefund(record.value());
        ack.acknowledge();  // Başarılı → offset commit
    } catch (NonRetryableException e) {
        // Retry etme, DLT'ye gönder
        kafkaTemplate.send("order-refund-requested.DLT", record.value());
        ack.acknowledge();
    }
    // RetryableException fırlarsa → retry olur (backoff ile)
}
```

---

## Retry & Dead Letter Topic

```java
// application.yml
spring:
  kafka:
    listener:
      ack-mode: MANUAL_IMMEDIATE

// Config
@Bean
public DefaultErrorHandler errorHandler(KafkaTemplate<?, ?> kafkaTemplate) {
    // DLT'ye gönder
    DeadLetterPublishingRecoverer recoverer = new DeadLetterPublishingRecoverer(
        kafkaTemplate,
        (record, ex) -> new TopicPartition(
            record.topic() + ".DLT",  // order-events.DLT
            record.partition()
        )
    );

    // Exponential backoff: 1s, 2s, 4s — max 3 deneme
    ExponentialBackOffWithMaxRetries backOff = new ExponentialBackOffWithMaxRetries(3);
    backOff.setInitialInterval(1000);
    backOff.setMultiplier(2.0);

    return new DefaultErrorHandler(recoverer, backOff);
}
```

---

## Exactly-Once Semantics

```java
// Producer side: idempotent + transactional
config.put(ProducerConfig.ENABLE_IDEMPOTENCE_CONFIG, true);
config.put(ProducerConfig.TRANSACTIONAL_ID_CONFIG, "tx-order-service-1");

// Transactional producer
@Transactional
public void processAndPublish(Order order) {
    // DB kaydet + Kafka publish aynı transaction'da değil!
    // Outbox pattern ile at-least-once + idempotent consumer
    // Gerçek exactly-once: Kafka Streams ile mümkün
}

// Pratik: At-least-once + Idempotent Consumer (Inbox Pattern)
// Çoğu production sistemi bunu kullanır — simpler, robust
```

---

## Kafka Streams (Basit Bakış)

```java
// Event processing pipeline
@Bean
public KStream<String, OrderEvent> processOrderEvents(StreamsBuilder builder) {
    return builder
        .stream("order-events")  // Input topic
        .filter((key, event) -> event.getStatus() == DELIVERED)
        .mapValues(event -> new DeliveredOrderEvent(event))
        .to("delivered-orders");  // Output topic
}
// Real-time aggregation, windowing, join
// Getir'de genellikle simple consumer yeterli
```

---

## Monitoring

```
Kafka Metrics:
- consumer_lag → Consumer, producer'ı yakalayabiliyor mu?
  Alert: consumer_lag > 1000 (iş yükü birikiyor)
- records_per_second → Throughput
- record_error_rate → Producer hata oranı

consumer_lag yüksekse:
1. Consumer sayısını artır (partition sayısı kadar)
2. Consumer işlemini optimize et (ağır DB operasyonu?)
3. Partition sayısını artır (sonradan zor, önceden planla)

Getir:
- Confluent Kafka (managed)
- CloudWatch metrics: consumer_lag alert
- DLT monitoring: mesaj düştüğünde alert
```

---

## Getir Deneyimi

```
RabbitMQ → Kafka Migration:
- CloudAMQP'den AWS Confluent Kafka'ya
- Dual-consumer stratejisi ile 0 downtime
- Hem RabbitMQ hem Kafka'yı aynı anda dinledik
- Producer'ları kademeli olarak Kafka'ya geçirdik
- Tüm topic'ler geçince RabbitMQ kapandı

Order Refund akışı (Choreography):
- order-refund-requested → partition key: orderId
- payment-refund-requested → partition key: refundId
- payment-refunded → her servis kendi topicini yönetiyor

Consumer Retry blog post:
Kafka Consumer Retry — Trendyol Engineering Blog'u gibi
```

---

## Mülakat Soruları

**S: Kafka'da consumer lag nasıl azaltılır?**
C: Consumer sayısını artır (partition sayısına kadar).
   Consumer işlemini optimize et (async, batch).
   Partition sayısını artır (önceden planla, sonradan zor).
   Consumer group'u farklı bir consumer'a taşı.

**S: Kafka'da mesaj kaybı mümkün mü?**
C: Producer: acks=all + idempotence → kayıp yok.
   Consumer: enable.auto.commit=false + manuel ack → kayıp yok.
   At-least-once: Duplicate mümkün → idempotent consumer şart.
   Exactly-once: Kafka Streams veya Outbox+Inbox.

**S: Topic'e kaç partition?**
C: Target throughput / single consumer throughput.
   Örn: 100K msg/s, bir consumer 10K/s → 10 partition.
   Sonradan artırabilirsin ama key-based routing bozulur.
   Önceden büyük tut (16 veya 32 gibi round number).
