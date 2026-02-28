# Message Queue Karşılaştırması

---

## Kafka vs RabbitMQ vs SQS

### Kafka

```
Yapı: Distributed log (append-only)
Retention: Data silinmez (configurable, varsayılan 7 gün)
Replay: ✅ Offset ile geçmişe gidebilirsin
Throughput: Çok yüksek (milyonlarca msg/s)
Ordering: Partition içinde garantili
Consumer: Consumer group (her partition → bir consumer)
Use Case: Event streaming, audit log, event sourcing

Getir deneyimi:
- RabbitMQ'dan Kafka'ya migrate ettik (CloudAMQP → AWS)
- Order refund akışı tamamen Kafka üzerinden
- Partition key: orderId (aynı order'ın event'leri sıralı gelir)
```

```java
// Producer
@Service
@RequiredArgsConstructor
public class OrderEventProducer {
    private final KafkaTemplate<String, OrderEvent> kafkaTemplate;

    public void publishOrderCreated(Order order) {
        OrderCreatedEvent event = OrderCreatedEvent.from(order);
        // key=orderId → aynı order'ın event'leri aynı partition'a
        kafkaTemplate.send("order-events", order.getId().toString(), event)
            .addCallback(
                result -> log.info("Published: {}", event.getOrderId()),
                ex -> log.error("Failed to publish: {}", ex.getMessage())
            );
    }
}

// Consumer
@Component
@RequiredArgsConstructor
public class OrderEventConsumer {

    @KafkaListener(
        topics = "order-events",
        groupId = "refund-service",  // Consumer group
        concurrency = "3"            // 3 thread
    )
    public void handleOrderEvent(
            ConsumerRecord<String, OrderEvent> record,
            Acknowledgment ack) {
        try {
            processEvent(record.value());
            ack.acknowledge();  // Manuel offset commit
        } catch (RetryableException e) {
            // Retry → mesajı yeniden işle
            throw e;
        } catch (NonRetryableException e) {
            // DLT'ye gönder
            kafkaTemplate.send("order-events.DLT", record.value());
            ack.acknowledge();
        }
    }
}
```

```yaml
# application.yml
spring:
  kafka:
    producer:
      acks: all                    # Tüm replica'lar onaylasın
      retries: 3
      properties:
        enable.idempotence: true   # Exactly-once producer
    consumer:
      auto-offset-reset: earliest
      enable-auto-commit: false    # Manuel commit
      group-id: refund-service
```

---

### RabbitMQ

```
Yapı: Message broker (queue-based)
Retention: Consumer ack'leyince mesaj silinir
Replay: ❌ (DLQ hariç)
Routing: ✅ Güçlü (topic, fanout, headers, direct)
Use Case: Task queue, complex routing, RPC pattern

Exchange Types:
- Direct: routing key ile birebir eşleşme
- Topic: pattern matching (order.# → order.created, order.updated)
- Fanout: Tüm queue'lara yayın (broadcast)
- Headers: Header'a göre routing
```

```java
// Config
@Configuration
public class RabbitConfig {
    @Bean
    public TopicExchange orderExchange() {
        return new TopicExchange("order.exchange");
    }

    @Bean
    public Queue orderCreatedQueue() {
        return QueueBuilder.durable("order.created")
            .withArgument("x-dead-letter-exchange", "order.dlx")
            .withArgument("x-message-ttl", 86400000)  // 24 saat
            .build();
    }

    @Bean
    public Binding orderCreatedBinding(Queue orderCreatedQueue,
                                       TopicExchange orderExchange) {
        return BindingBuilder
            .bind(orderCreatedQueue)
            .to(orderExchange)
            .with("order.created");  // routing key
    }
}

// Publisher
rabbitTemplate.convertAndSend(
    "order.exchange",
    "order.created",
    orderCreatedEvent
);

// Consumer
@RabbitListener(queues = "order.created")
public void handleOrderCreated(OrderCreatedEvent event) {
    notificationService.sendOrderConfirmation(event);
}
```

---

### SQS (AWS)

```
Yapı: Managed queue service
Retention: Max 14 gün, consume edilince silinir
Replay: ❌ (DLQ hariç)
Visibility Timeout: Consumer işlerken diğerleri görmez
FIFO: ✅ SQS FIFO ile ordering
Use Case: AWS ecosystem, serverless, Lambda trigger

Avantaj: Sıfır operasyonel yük, AWS ile entegre
Dezavantaj: AWS lock-in, complex routing yok
```

---

## Seçim Rehberi

```
Event streaming, replay lazım → Kafka
Multiple consumer group lazım → Kafka
Audit log, event sourcing → Kafka
High throughput (1M+ msg/s) → Kafka

Complex routing (priority, headers) → RabbitMQ
Task queue, work distribution → RabbitMQ
RPC pattern (request-reply) → RabbitMQ
Küçük-orta ölçek → RabbitMQ

AWS ecosystem → SQS
Lambda trigger → SQS
Serverless → SQS
Basit queue → SQS

Gerçek sistem: Kafka + SQS birlikte
Kafka: Core event streaming
SQS: Lambda trigger, notification
```

---

## Exactly-Once Semantics

```
At-most-once:   Mesaj kaybolabilir, duplicate yok
At-least-once:  Duplicate olabilir, kayıp yok (çoğu sistem)
Exactly-once:   Ne duplicate ne kayıp (zor!)

Kafka Exactly-Once:
1. enable.idempotence=true (producer)
2. acks=all (producer)
3. Transactional consumer (read-process-write atomik)

Pratik çözüm (At-least-once + Idempotency):
- Consumer idempotent yaz (aynı mesajı 2 kez işleme sorunu yok)
- Inbox pattern ile deduplication
- Bu daha basit ve robust
```

---

## Consumer Retry Stratejisi

```java
// Spring Kafka retry
@Configuration
public class KafkaConfig {
    @Bean
    public DefaultErrorHandler errorHandler(KafkaTemplate<?, ?> template) {
        // Exponential backoff: 1s, 2s, 4s
        ExponentialBackOffWithMaxRetries backOff =
            new ExponentialBackOffWithMaxRetries(3);
        backOff.setInitialInterval(1000);
        backOff.setMultiplier(2);

        // DLT publisher
        DeadLetterPublishingRecoverer recoverer =
            new DeadLetterPublishingRecoverer(template,
                (r, e) -> new TopicPartition(r.topic() + ".DLT", r.partition()));

        return new DefaultErrorHandler(recoverer, backOff);
    }
}
```

---

## Mülakat Soruları

**S: Kafka'yı RabbitMQ'ya tercih ettiğin senaryo?**
C: Event replay gerektiğinde (event sourcing).
   Multiple consumer group farklı amaçlarla aynı event'i işleyince.
   High throughput (milyonlarca msg/s).
   Getir'de RabbitMQ → Kafka migrate ettik. Replay ve audit için.

**S: Kafka'da ordering nasıl garantilenir?**
C: Partition içinde ordering garantili. Aynı orderId'yi aynı partition'a
   map etmek için orderId'yi key olarak kullanıyoruz.
   Cross-partition ordering yok — tasarımda bunu gözetiyoruz.

**S: Consumer lag ne zaman sorun?**
C: Consumer, producer'ı yakalayamıyorsa lag artar.
   Çözüm: Consumer sayısını artır (partition sayısı kadar).
   Veya consumer'daki ağır işlemi optimize et.
   Monitoring: kafka_consumer_group_lag metric + alert.

**S: DLQ'daki mesajı nasıl handle edersin?**
C: Alert kur (DLQ'ya mesaj düştü). Root cause analiz et.
   Fix'i deploy et. DLQ'yu replay et (kontrollü, batch halinde).
   Mesajları silme — replay gerekebilir.
