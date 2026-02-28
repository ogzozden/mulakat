# Saga Pattern

Distributed transaction'ları yönetmek için kullanılan pattern.
Her servis kendi local transaction'ını yapar, başarısız durumda
compensating transaction çalıştırır.

---

## İki Yaklaşım

### 1. Choreography (Koreografi)
Her servis kendi event'ini publish eder, diğerleri dinler.
Merkezi orchestrator yok.

### 2. Orchestration
Merkezi bir koordinatör (orchestrator) her adımı tetikler.
AWS Step Functions bunun managed versiyonu.

---

## Gerçek Örnek: Order Refund (Choreography)

```
Müşteri → Refund İsteği
    │
    ▼
[Order Service]
  status = REFUND_PENDING
  publish: order-refund-requested
    │
    ▼
[Refund Service]
  status = REFUND_REQUESTED
  publish: payment-refund-requested
    │
    ▼
[Payment Service]
  ödeme sağlayıcı → iade
  publish: payment-refunded
    │
    ▼
[Refund Service]
  status = COMPLETED
  publish: order-refund-completed
    │
    ├──▶ [Order Service]    → status = REFUNDED
    └──▶ [Promo Service]   → promosyon iadesi
```

**Not:** Refund Service burada local bir orchestrator gibi davranıyor
— kendi akışını yönetiyor ama diğer servisleri doğrudan çağırmıyor.

---

## Gerçek Örnek: Order Cancel (Orchestration)

```
[Cancel Orchestrator - Step Functions]
    │
    ├── Step 1: Order Service → status = CANCEL_PENDING
    ├── Step 2: Payment Service → iade başlat
    ├── Step 3: Stock Service → stok geri yükle
    └── Step 4: Order Service → status = CANCELLED

Her adım başarısız olursa:
    ├── Step 4 fail → retry / manual intervention
    ├── Step 3 fail → Stock Service'e compensate gönder
    └── Step 2 fail → Order'ı CANCEL_FAILED yap
```

---

## Choreography vs Orchestration Karşılaştırması

| Özellik | Choreography | Orchestration |
|---------|-------------|---------------|
| Coupling | Loose (event-driven) | Daha sıkı (orchestrator biliyor) |
| Görünürlük | Düşük (akışı görmek zor) | Yüksek (Step Functions'da görülebilir) |
| Hata yönetimi | Her servis kendi yapar | Merkezi |
| Karmaşıklık | Servis sayısı arttıkça zorlaşır | Orchestrator büyür |
| Test | Zor (tüm akışı test etmek) | Kolay (orchestrator mock'lanabilir) |
| Ne zaman kullan | 3-4 servis, basit akış | Uzun/karmaşık akışlar, görünürlük kritik |

---

## Sorunlar ve Çözümleri

### 1. Duplicate Processing
Aynı event iki kez işlenirse ne olur?

**Çözüm: Idempotency Key**
```java
// Her mesajı işlerken önce kontrol et
if (processedMessages.contains(messageId)) {
    log.info("Already processed: {}", messageId);
    return; // tekrar işleme
}
// işle
processedMessages.add(messageId);
```

### 2. Partial Failure — Outbox Pattern ile
Bkz: `../02-event-driven/outbox-pattern.md`

### 3. Ordering Guarantee
Kafka'da aynı partition → ordering garantisi.
Saga'daki event'leri aynı key ile gönder (orderId gibi).

---

## Compensating Transaction Örnekleri

```
İşlem                  → Compensation
──────────────────────────────────────
Rezervasyon yap        → Rezervasyonu iptal et
Ödeme al               → İade et
Stok düş               → Stok geri yükle
E-posta gönder         → ❌ (geri alınamaz, log at)
```

**Geri alınamaz işlemler için:** compensate yerine en azından
durumu logla ve destek ekibini uyar.

---

## Mülakat Soruları

**S: Saga ve 2PC (Two-Phase Commit) farkı nedir?**
C: 2PC tüm servisleri kilitler (blocking), distributed sistemlerde
   availability düşer. Saga eventual consistency sağlar, her servis
   bağımsız çalışır. 2PC tek DB'de mantıklı, Saga microservices için.

**S: Choreography'de akışı nasıl debug edersin?**
C: Correlation ID (traceId) her event'e eklenir. Distributed tracing
   (Jaeger, Zipkin) ile tüm akış görülebilir. Event store'a da yazılabilir.

**S: Saga'da consistency nasıl sağlanır?**
C: Strong consistency değil, eventual consistency. Her servis
   kendi state'ini günceller, compensating transaction ile tutarlılık
   sağlanır. Critical business rule'lar için outbox + idempotency şart.

**S: Ne zaman Saga kullanmazsın?**
C: Basit, tek servisli operasyonlarda. Strong consistency (finans
   transferi gibi) gerekiyorsa ACID transaction daha uygun.
