# Monitoring & Observability

---

## Stack

```
Application Metrics → New Relic (custom events, APM)
Infrastructure      → CloudWatch (AWS resources: SQS, DynamoDB, Redis)
Database            → MongoDB Atlas (built-in monitoring)
Alerting            → SNS → Opsgenie → Slack + Phone call
On-call             → Haftalık rotasyon
```

---

## Katmanlar

### 1. Application Level (New Relic)

```javascript
// Custom Event'ler
newrelic.recordCustomEvent('CheckoutCompleted', {
    orderId: order.id,
    userId: user.id,
    totalAmount: order.totalAmount,
    paymentMethod: payment.method,
    responseTime: duration,
    basketItemCount: basket.items.length
});

newrelic.recordCustomEvent('PaymentError', {
    errorCode: error.code,
    errorMessage: error.message,
    paymentMethod: payment.method,
    orderId: order.id
});
```

**Takip edilen metrikler:**
- Checkout success rate (%)
- Payment error rate (method bazında ayrı ayrı)
- Response time (P50, P95, P99)
- Unknown error count
- CPU / Memory usage
- Active user count

### 2. Infrastructure Level (CloudWatch)

```
AWS CDK ile Infrastructure as Code:

SQS:
- ApproximateNumberOfMessagesVisible (queue doluluğu)
- NumberOfMessagesSent / Received
- ApproximateAgeOfOldestMessage → DLQ sinyali

DynamoDB:
- ConsumedReadCapacityUnits
- ConsumedWriteCapacityUnits
- ThrottledRequests → capacity artır

Redis (ElastiCache):
- CacheHitRate (düşerse problem)
- Evictions (memory dolmaya başladı)
- ConnectionCount

RDS/Aurora:
- DatabaseConnections
- FreeableMemory
- WriteLatency / ReadLatency
```

### 3. MongoDB Atlas

```
Built-in metrikler:
- Query Targeting (scanned / returned ratio) → index sorunu
- Slow Queries (> 100ms) → index ekle
- Connection Count
- CPU Utilization
- Replication Lag

Threshold'lar:
- Query Targeting > 1000 → Alert
- Slow Query > 500ms → Alert
- CPU > %80 → Alert
```

---

## Alert Pipeline

```
Threshold aşıldı
    │
    ▼
CloudWatch Alarm → SNS Topic
    │
    ▼
Opsgenie (Alert Management)
    │
    ├── Slack bildirim
    ├── On-call telefon araması (kritik ise)
    └── Acknowledgement beklenir
```

### Infrastructure as Code ile Alert

```python
# AWS CDK ile
sqs_queue.metric_approximate_age_of_oldest_message().create_alarm(
    self, "OldMessageAlarm",
    alarm_name="checkout-queue-old-message",
    comparison_operator=ComparisonOperator.GREATER_THAN_THRESHOLD,
    threshold=300,        # 5 dakikadan eski mesaj varsa
    evaluation_periods=1,
    alarm_actions=[sns_topic]
)

# New Relic - YAML ile dashboard ve alarm
# Checkout ekibinin dashboard'ı: payment success rate, error types,
# response time trend, queue depth
```

---

## On-Call Pratikleri

### On-Call Ekranları (Nöbet sırasında açık)
1. **K9s** — Pod health, resource usage, logs
2. **Sentry** — Error tracking, stack trace
3. **New Relic** — Custom metrics, dashboards

### Müdahale Sırası

```
1. Alarm geldi → Hangisi tetiklendi? Severity ne?
2. New Relic dashboard → Error rate spike mi? Latency mi?
3. K9s → Pod'lar sağlıklı mı? OOM? CrashLoop?
4. Son deployment ne zaman? → Rollback gerekebilir
5. External dependency (payment gateway) mi yavaş?
6. DB sorunu mu? → Slow query, connection pool
```

### Gerçek Incident Örnekleri

```
Incident 1: Redis Bağlantı Hatası
- Alarm: checkout error rate %30 arttı
- K9s: pod'lar sağlıklı
- Log: Redis connection refused
- Çözüm: ElastiCache connection pool tükenmişti, restart + limit artırıldı
- Post-mortem: Connection pool boyutu ayarlandı

Incident 2: POS Request Ingestion
- Alarm: SQS queue depth artıyor (CloudWatch)
- Sebep: DB consumer yetişemiyordu
- Çözüm: Consumer pod sayısı HPA ile artırıldı
         DB sorgusu optimize edildi
```

---

## 2 Haftada Bir: Endpoint Performance Meeting

```
Agenda:
1. Son 2 haftada deploy edilen yeni servisler/endpointler
2. P99 latency trend'i
3. Error rate değişimi
4. Yeni yavaş query'ler (slow query log)
5. Action items

Faydası:
- Kriz olmadan önce tespit
- "Şimdi çalışıyor ama neden?" → Root cause
- Birçok production incident önlendi
```

---

## Observability Üç Ayağı (3 Pillars)

```
Metrics:   Sayısal değerler. "Error rate: %0.5"
           → New Relic, CloudWatch, Prometheus

Logs:      Ne oldu detayı. "Payment failed for orderId=123"
           → Structured logging (JSON), correlation ID
           → Log level management (INFO prod'da, DEBUG dev'de)
           → Log cost optimization: gereksiz DEBUG log'ları kapat

Traces:    Request'in servisten servise yolculuğu.
           → Distributed tracing, Jaeger, X-Ray
           → Correlation ID (traceId) her service'e geçer
```

### Structured Logging

```java
// ❌ Kötü: Plain string
log.info("Order created: " + orderId);

// ✅ İyi: Structured JSON
log.info("Order created",
    kv("orderId", orderId),
    kv("userId", userId),
    kv("amount", amount),
    kv("paymentMethod", paymentMethod)
);

// ✅ Her zaman correlation ID ekle
MDC.put("traceId", request.getHeader("X-Trace-Id"));
// Log'da otomatik görünür
```

---

## Mülakat Soruları

**S: Production'da bir şeyler yanlış gidiyor, nasıl anlarsın?**
C: 4 sinyal: Error rate spike, latency artışı, queue depth artışı,
   custom business metric düşüşü (checkout success rate gibi).
   New Relic dashboard'ı sürekli açık. Alarm gelince K9s + log.

**S: Dashboard'ı nasıl tasarladın?**
C: Checkout ekibinde: payment success rate, error types (kod bazında),
   response time trend, queue depth, unknown error count.
   IaC ile YAML — "traffic validator" sunum TDP'de paylaştım.

**S: Log maliyetini nasıl azaltırsın?**
C: Log level'ları düzenle (DEBUG'ı prod'da kapat).
   Gereksiz INFO log'ları kaldır.
   Structured log ile sadece gerekli field'ları logla.
   Log aggregation (Firehose) maliyeti optimize et.
   Getir'de audit log'ları MongoDB'den Firehose'a taşıdım → ciddi tasarruf.
