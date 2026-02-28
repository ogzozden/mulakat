# RabbitMQ — Derinlemesine

---

## Temel Kavramlar

```
Producer → Exchange → Queue → Consumer

Exchange: Mesajı nereye yönlendir?
Queue: Mesajları tutan buffer
Binding: Exchange → Queue bağlantısı (routing key ile)
```

---

## Exchange Tipleri

### Direct Exchange

```
Routing key tam eşleşmesi

Producer:  routing_key = "order.created"
Binding:   queue="order-created-queue", routing_key="order.created"
→ Eşleşti → Mesaj queue'ya gider

[Direct Exchange]
    │
    ├── binding: "order.created" → [OrderCreatedQueue]
    └── binding: "order.cancelled" → [OrderCancelledQueue]
```

### Topic Exchange

```
Pattern matching (* ve # wildcard'lar)

* → Bir kelime
# → Sıfır veya daha fazla kelime

Producer: routing_key = "order.created.tr"
Bindings:
  "order.*.*"    → Eşleşir
  "order.#"      → Eşleşir
  "payment.#"    → Eşleşmez
  "*.created.*"  → Eşleşir

[Topic Exchange]
    │
    ├── "order.#"       → [OrderAllQueue]
    ├── "order.created.*" → [OrderCreatedQueue]
    └── "payment.#"     → [PaymentQueue]
```

### Fanout Exchange

```
Tüm bağlı queue'lara gönder (broadcast)
Routing key görmezden gelinir

[Fanout Exchange]
    │
    ├── [NotificationQueue]
    ├── [AnalyticsQueue]
    └── [AuditLogQueue]

Kullanım: Order created → tüm servislere bildir
```

### Headers Exchange

```
Message header'larına göre routing
Routing key yerine header property'leri

AMQP header: { "format": "json", "type": "order" }
Binding: { "x-match": "all", "format": "json", "type": "order" }
x-match: "all" → Tüm header'lar eşleşmeli
x-match: "any" → Herhangi biri eşleşmeli
```

---

## Spring AMQP Konfigürasyonu

```java
@Configuration
public class RabbitConfig {

    // Exchange'ler
    @Bean
    public TopicExchange orderExchange() {
        return ExchangeBuilder.topicExchange("order.exchange")
            .durable(true).build();
    }

    @Bean
    public FanoutExchange notificationExchange() {
        return ExchangeBuilder.fanoutExchange("notification.exchange")
            .durable(true).build();
    }

    // Queue'lar (Dead Letter Exchange ile)
    @Bean
    public Queue orderCreatedQueue() {
        return QueueBuilder.durable("order.created.queue")
            .withArgument("x-dead-letter-exchange", "order.dlx")
            .withArgument("x-dead-letter-routing-key", "order.created.dlq")
            .withArgument("x-message-ttl", 86400000)  // 24 saat
            .build();
    }

    @Bean
    public Queue orderCreatedDLQ() {
        return QueueBuilder.durable("order.created.dlq").build();
    }

    // Binding'ler
    @Bean
    public Binding orderCreatedBinding(
            Queue orderCreatedQueue, TopicExchange orderExchange) {
        return BindingBuilder.bind(orderCreatedQueue)
            .to(orderExchange)
            .with("order.created.*");  // order.created.tr, order.created.en
    }

    // Message Converter
    @Bean
    public MessageConverter messageConverter() {
        return new Jackson2JsonMessageConverter();
    }

    @Bean
    public AmqpTemplate amqpTemplate(ConnectionFactory factory) {
        RabbitTemplate template = new RabbitTemplate(factory);
        template.setMessageConverter(messageConverter());
        return template;
    }
}
```

---

## Producer

```java
@Service
@RequiredArgsConstructor
public class OrderEventPublisher {
    private final RabbitTemplate rabbitTemplate;

    public void publishOrderCreated(Order order) {
        OrderCreatedEvent event = OrderCreatedEvent.builder()
            .orderId(order.getId())
            .userId(order.getUserId())
            .totalAmount(order.getTotalAmount())
            .timestamp(Instant.now())
            .build();

        rabbitTemplate.convertAndSend(
            "order.exchange",        // Exchange
            "order.created.tr",      // Routing key
            event                    // Message (Jackson ile serialize)
        );

        log.info("Published order.created event: {}", order.getId());
    }
}
```

---

## Consumer

```java
@Component
@RequiredArgsConstructor
@Slf4j
public class NotificationConsumer {

    @RabbitListener(queues = "order.created.queue")
    public void handleOrderCreated(
            @Payload OrderCreatedEvent event,
            @Header(AmqpHeaders.DELIVERY_TAG) long deliveryTag,
            Channel channel) throws IOException {

        try {
            notificationService.sendOrderConfirmation(event);
            channel.basicAck(deliveryTag, false);  // Başarılı → onay
        } catch (RetryableException e) {
            // Tekrar dene
            channel.basicNack(deliveryTag, false, true);  // requeue=true
        } catch (NonRetryableException e) {
            // DLQ'ya gönder (requeue=false → DLX'e gider)
            channel.basicNack(deliveryTag, false, false);
        }
    }
}
```

---

## Dead Letter Exchange (DLX)

```
Mesaj ne zaman DLX'e gider?
1. basicNack ile requeue=false
2. Message TTL doldu
3. Queue max length aşıldı → oldest message DLX'e

DLX → DLQ akışı:
x-dead-letter-exchange: "order.dlx"
x-dead-letter-routing-key: "order.created.dlq"

[order.created.queue] → Fail → [order.dlx exchange]
                                      │
                              x-dead-letter-routing-key
                                      │
                              [order.created.dlq]
                                      │
                              Manuel inceleme / replay
```

---

## Priority Queue

```java
@Bean
public Queue priorityQueue() {
    return QueueBuilder.durable("order.queue")
        .withArgument("x-max-priority", 10)  // 0-10 arası öncelik
        .build();
}

// Yüksek öncelikli mesaj gönder
rabbitTemplate.convertAndSend("order.queue", event, message -> {
    message.getMessageProperties().setPriority(8);  // Yüksek öncelik
    return message;
});
```

---

## CloudAMQP → AWS Migration (Getir Deneyimi)

```
Problem: CloudAMQP harici vendor, maliyet, AWS entegrasyonu
Hedef: AWS'de self-managed RabbitMQ (Amazon MQ) veya Kafka'ya geç
Karar: Kafka (replay, high throughput, AWS native)

Migration stratejisi:
Aşama 1: Yeni event'ler Kafka'ya gönder (producer değişti)
          Eski event'ler hala RabbitMQ'dan geliyor
Aşama 2: Consumer'lar her ikisini dinle
          RabbitMQ consumer + Kafka consumer aynı anda
Aşama 3: Tüm producer'lar Kafka'ya geçince
          RabbitMQ consumer'lar kapat
          CloudAMQP aboneliği iptal

0 downtime, 0 mesaj kaybı
```

---

## Mülakat Soruları

**S: Kafka vs RabbitMQ — Hangisini seçersin?**
C: Event replay, audit, high throughput → Kafka.
   Complex routing, priority queue, RPC → RabbitMQ.
   Getir'de: Önce RabbitMQ (basit task queue), sonra Kafka'ya geçtik.
   Geçiş sebebi: Event replay ihtiyacı + AWS managed + daha yüksek throughput.

**S: RabbitMQ'da message acknowledgment neden önemli?**
C: Ack yapılmadan consumer crash → mesaj tekrar queue'da.
   Diğer consumer işler (at-least-once).
   Auto-ack: Crash olunca mesaj kaybolur.
   Manuel ack: İşlenince acknowledge → güvenli.
   DLQ: 3 kez fail → DLQ → investigate.

**S: Fanout vs Topic exchange?**
C: Fanout: Herkese gönder, routing key yok. Broadcast için.
   Topic: Pattern bazlı routing. Bazı consumer'lar ilgilenir.
   Örn: OrderCreated → Fanout (herkes bilmeli).
   Örn: order.created.tr → Topic (sadece TR servisleri).
