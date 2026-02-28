# System Design: Ticketmaster (Bilet Rezervasyon)

Scale: 500M kullanıcı, popüler konser için saniyede binlerce eşzamanlı satış

---

## Requirements

```
Functional:
- Etkinlik ara ve görüntüle
- Koltuk seç ve rezerve et
- Ödeme yap ve bilet al

Non-Functional:
- Yüksek availability (okuma)
- Strong consistency (koltuk rezervasyonu — aynı koltuk iki kişiye satılmasın)
- Popüler etkinliklerde spike: Taylor Swift → 500K eşzamanlı
- Low latency: koltuk görüntüleme < 200ms
```

---

## Back of Envelope

```
DAU: 10M kullanıcı
Ortalama session: 5 sayfa
Read QPS: 10M × 5 / 86,400 = ~600 read/s (normal)
Peak (Taylor Swift): 500K eşzamanlı × 5 req/s = 2.5M req/s

Bilet sayısı: 50K koltuk × 10K etkinlik = 500M bilet
Veri boyutu: 500M × 500B = 250GB (bilet) → Yönetilebilir
```

---

## API

```
GET  /events?query=taylor+swift&date=2024&city=istanbul
     → Etkinlik listesi

GET  /events/:id
     → Etkinlik detayı

GET  /events/:id/seats
     → Koltuk haritası (available/reserved/sold)

POST /reservations
  { eventId, seatIds, userId }
  → { reservationId, expiresAt: now+10min }

POST /orders
  { reservationId, paymentInfo }
  → { orderId, tickets }
```

---

## Core Entities

```
Event: id, name, venueId, date, totalSeats
Venue: id, name, capacity, seatMap
Seat: id, venueId, row, number, category (VIP, Normal)
Ticket: id, eventId, seatId, userId, status, price
Reservation: id, userId, seatIds, expiresAt, status
```

---

## High Level Design

```
[Browser/Mobile]
      │
      ▼
[CDN] ← Static content, event images
      │
      ▼
[API Gateway] → Auth, Rate Limit
      │
   ┌──┼───────────────┐
   ▼  ▼               ▼
[Search]  [Seat/Ticket]  [Payment]
  Service    Service      Service
   │           │              │
[Elasticsearch] [PostgreSQL] [External Gateway]
               [Redis]
```

---

## Deep Dive 1: Koltuk Rezervasyonu (Strong Consistency)

```
Problem: 50,000 koltuk, Taylor Swift → 500K kullanıcı aynı anda
         Aynı koltuğu iki kişi alamamalı!

Çözüm: Optimistic Locking + DB atomic update

-- PostgreSQL
BEGIN;
SELECT id, status, version FROM tickets
WHERE event_id = 1 AND seat_id = 42 AND status = 'AVAILABLE'
FOR UPDATE;  -- Koltukları kilitle

-- Tüm istenen koltuklar müsait mı?
UPDATE tickets
SET status = 'RESERVED',
    user_id = 123,
    reservation_id = 'RES-789',
    expires_at = NOW() + INTERVAL '10 minutes',
    version = version + 1
WHERE id IN (42, 43) AND status = 'AVAILABLE';

-- Etkilenen satır sayısı < istenen? → Bazı koltuklar alındı
COMMIT;
```

```java
@Transactional(isolation = Isolation.READ_COMMITTED)
public Reservation reserveSeats(ReserveSeatCommand cmd) {
    // Atomic update — race condition yok
    int updated = ticketRepository.reserveSeats(
        cmd.getSeatIds(), cmd.getUserId(), cmd.getReservationId()
    );

    if (updated < cmd.getSeatIds().size()) {
        // Bazı koltuklar zaten alındı → transaction rollback
        throw new SeatsAlreadyTakenException();
    }

    return reservationRepository.save(
        Reservation.create(cmd.getReservationId(), cmd.getUserId(),
                          cmd.getSeatIds(), Instant.now().plusSeconds(600))
    );
}
```

---

## Deep Dive 2: Rezervasyon Süresi Dolunca

```
Kullanıcı 10 dakika içinde ödeme yapmazsa → Koltuklar serbest

Yaklaşım 1: Scheduler (basit)
@Scheduled(fixedDelay = 60_000)  // Her dakika
public void releaseExpiredReservations() {
    int released = ticketRepository.releaseExpired(Instant.now());
    log.info("Released {} expired reservations", released);
}

Yaklaşım 2: Redis TTL + Event
reservationCache.set(reservationId, reservation, 600, SECONDS);
// Expire olunca Redis keyevent → listener → DB'yi serbest bırak

Yaklaşım 3: Delayed Queue (RabbitMQ / SQS)
rabbitTemplate.convertAndSend(
    "reservation.delayed.exchange", "release",
    releaseEvent,
    message -> {
        message.getMessageProperties().setExpiration("600000");  // 10 dk
        return message;
    }
);
```

---

## Deep Dive 3: Popüler Etkinlik (500K eşzamanlı)

```
Virtual Waiting Queue (Sanal Bekleme Kuyruğu):

Kullanıcı gelir → Queue'ya girer → Sıra numarası alır
Queue consumer koltuk sayfasına erişim verir (token)
Token ile belirli süre satın alma hakkı

Avantaj:
- DB'ye giden request kontrollü
- Kullanıcı "kaç kişi önümde" görüyor
- Fair (ilk gelen önce alır)
- Sistemi spike'tan korur

Redis ile implementasyon:
ZADD event:1:queue <timestamp> <userId>
ZRANK event:1:queue <userId>  → kaçıncı sırada?

Ticket:
SETEX event:1:access:<userId> 300 "granted"  # 5 dakika token
```

---

## Deep Dive 4: Koltuk Haritası (Read Performance)

```
50,000 koltuk × anlık güncelleme → Her sorgu DB'ye giderse yavaş

Çözüm: Redis ile koltuk durumu cache

// Koltuk durumu güncelleme
redisTemplate.opsForValue().set(
    "event:1:seat:" + seatId, "RESERVED"
);

// Koltuk haritası sorgusu
Map<String, String> seatStatuses = redisTemplate.opsForHash()
    .entries("event:1:seats");

// DB ile sync: Scheduler her 30s veya event-driven
// (Rezervasyon → Redis update + DB update)
```

---

## Mülakat Soruları

**S: Aynı koltuk eşzamanlı iki kişiye nasıl engellenir?**
C: Atomic update — WHERE status='AVAILABLE' koşulu.
   Etkilenen satır sayısı beklenen sayıdan az → hata.
   PostgreSQL FOR UPDATE ile pessimistic lock (alternatif).
   Optimistic lock daha performanslı (low conflict varsayımı).

**S: 500K eşzamanlı kullanıcı DB'yi ezer mi?**
C: Virtual queue ile rate limit. 10K kullanıcıyı sisteme al,
   gerisi bekle. Read side cache (Redis). Write side queue + throttle.
   DB connection pool: max 100 connection → HikariCP tuning.

**S: Kullanıcı koltuk seçerken başkası aynı koltuğu seçerse?**
C: Gerçek zamanlı sync: WebSocket veya SSE ile koltuk haritası güncellenir.
   "SOFT HOLD": Kullanıcı tıklar → 2 dakika soft hold (cache'de).
   2 dakikada ödeme → HARD RESERVE (DB'ye yaz).
   Timeout → Soft hold kalkar.
```
