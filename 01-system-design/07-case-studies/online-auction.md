# System Design: Online Auction

Scale: 10M eşzamanlı açık artırma

---

## Requirements

```
Functional:
- Açık artırma oluştur (item, startTime, endTime, startingPrice)
- Teklif ver
- Açık artırma ve teklif geçmişini görüntüle
- Gerçek zamanlı güncelleme (SSE)

Non-Functional:
- Strong consistency for bids (kritik!)
- Fault tolerance (teklif kaybolmamalı)
- Real-time client updates
- 10M eşzamanlı açık artırma
```

---

## API

```
POST /auctions
  { item: Item, startTime, endTime, creatorId, startingPrice }
  → { auctionId }

POST /auctions/:auctionId/bids
  { price, userId }
  → { bidId, currentMaxBid }

GET  /auctions/:auctionId/bids
  → List<Bid>

SSE  /auctions/:auctionId/stream
  → stream of bid events
```

---

## Core Entities

```
Auction:
  id, itemId, sellerId, startingPrice, maxBid,
  status (PENDING/ACTIVE/ENDED), startTime, endTime

Bid:
  id, auctionId, userId, amount, createdAt

Item:
  id, name, description, imageUrl
```

---

## High Level Design

```
Browser → [API Gateway] → [Auction Service]
                                │
                    ┌───────────┼───────────┐
                    ▼           ▼           ▼
              [PostgreSQL]  [Kafka]      [Redis]
                            Bids         Max Bid Cache
                         Topic          SSE Pub/Sub
```

---

## Deep Dive 1: Strong Consistency for Bids

### Problem: Race Condition

```
Auction maxBid = 100₺

User A: Reads maxBid=100 → bid 110 → OK
User B: Reads maxBid=100 → bid 105 → SHOULD FAIL (110'dan az)

Naif yaklaşım: SELECT + UPDATE → race condition
```

### Çözüm 1: Optimistic Concurrency Control (Önerilen)

```java
@Entity
public class Auction {
    @Id
    private Long id;
    private BigDecimal maxBid;
    @Version
    private Long version;  // OCC için
}

@Transactional
public BidResult placeBid(Long auctionId, BigDecimal bidAmount, Long userId) {
    Auction auction = auctionRepository.findById(auctionId).orElseThrow();

    if (bidAmount.compareTo(auction.getMaxBid()) <= 0) {
        throw new BidTooLowException("Minimum: " + auction.getMaxBid());
    }

    auction.setMaxBid(bidAmount);
    // Hibernate: UPDATE auctions SET max_bid=?, version=version+1
    //            WHERE id=? AND version=?
    // Eğer başka biri aynı anda güncellemiş → OptimisticLockException
    auctionRepository.save(auction);

    Bid bid = new Bid(auctionId, userId, bidAmount);
    bidRepository.save(bid);

    return BidResult.success(bid, auction.getMaxBid());
}

// Retry logic
@Retryable(value = OptimisticLockException.class, maxAttempts = 3,
           backoff = @Backoff(delay = 100, multiplier = 2))
public BidResult placeBidWithRetry(...) {
    return placeBid(...);
}
```

### Neden Serializable Transaction değil?

```
@Transactional(isolation = Isolation.SERIALIZABLE)
- Tüm DB operasyonlarını etkiler (auction, bid, kullanıcı)
- Çok yavaş
- 10M auction için ölçeklenmez

OCC daha iyi:
- Sadece conflict anında overhead
- Low contention'da lock yok → hızlı
- Conflict'te retry → hafif overhead
```

---

## Deep Dive 2: Fault Tolerance (Teklif Kaybetme)

```
Problem: API alır → crash → bid kaybolur

Çözüm: Kafka ile at-least-once delivery

[API] → bid alır → Kafka'ya publish et
              │
              ▼
[Bid Consumer] → bid'i DB'ye yaz
                → auction max bid güncelle
                → SSE event publish et
```

```java
// Kafka key = auctionId → aynı auction'ın bid'leri sıralı
kafkaTemplate.send("auction-bids", auctionId.toString(), bidEvent);

@KafkaListener(topics = "auction-bids", groupId = "bid-processor")
public void processBid(BidEvent event, Acknowledgment ack) {
    try {
        bidService.processAndUpdateAuction(event);
        ack.acknowledge();
    } catch (OptimisticLockException e) {
        // Retry — Kafka'da mesaj tekrar işlenecek
        throw e;
    }
}
```

---

## Deep Dive 3: Real-Time Updates (SSE)

```
Problem: 10M açık artırma × her bid → nasıl yayılır?

Yaklaşım: Redis Pub/Sub + SSE

Bid işlendi → Redis channel'a publish
SSE connection → Redis channel'ı subscribe
Yeni bid → SSE üzerinden client'a gönder
```

```java
// SSE Endpoint
@GetMapping(value = "/auctions/{id}/stream",
            produces = MediaType.TEXT_EVENT_STREAM_VALUE)
public SseEmitter streamBids(@PathVariable Long id) {
    SseEmitter emitter = new SseEmitter(Long.MAX_VALUE);
    // Redis pub/sub'a abone ol
    redisSubscriptionService.subscribe("auction:" + id, event -> {
        try {
            emitter.send(event);
        } catch (IOException e) {
            emitter.complete();
        }
    });
    return emitter;
}

// Bid işlenince yayın
public void broadcastBid(Long auctionId, BidEvent event) {
    String channel = "auction:" + auctionId;
    redisTemplate.convertAndSend(channel, event);
}
```

---

## Scaling için Architecture

```
10M auction × aktif bids:

Auction Service horizontal scale:
- Stateless → load balancer arkasında N pod
- SSE connection'ları sticky (aynı pod)
  veya Redis Pub/Sub ile pod'dan bağımsız

Partition by auctionId:
- Kafka partition = auctionId % partition_count
- Aynı auction'ın bid'leri aynı consumer'a

Hot auction (çok popüler):
- Dedicated partition
- Extra SSE capacity
```

---

## Mülakat Soruları

**S: 2 kullanıcı aynı anda teklif verse ne olur?**
C: OCC ile: her ikisi de okur, sadece biri @Version'ı günceller.
   Diğeri OptimisticLockException alır → retry. Retry'da doğru maxBid
   görür, gerçekten daha yüksekse proceed eder, değilse reject.

**S: Auction süresi dolduğunda winner nasıl belirlenir?**
C: Scheduler (Quartz, Spring @Scheduled) süre dolan auction'ları kontrol
   eder. MaxBid sahibini winner ilan eder. Event publish eder.
   Concurrent execution: distributed lock (Redis Redlock) ile tek node çalıştır.

**S: Auction history nasıl depolanır?**
C: Bids zaten DB'de. History = bid listesi by auctionId.
   Kafka'da da var (replay için). Cold storage için Kafka → S3.

**S: Auction Service down olursa?**
C: Bids Kafka'da güvende. Service restart → topic'ten devam eder.
   SSE bağlantıları kesilir → client reconnect (exponential backoff).
   Auction state PostgreSQL'de — kalıcı.
