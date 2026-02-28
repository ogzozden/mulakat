# System Design: URL Shortener

Scale: 100M yeni URL/gün, 10B redirect/gün

---

## Requirements

```
Functional:
- URL kısalt → kısa URL
- Kısa URL → redirect
- Custom alias (opsiyonel)
- Expiration time (opsiyonel)

Non-Functional:
- Yüksek availability (redirect kritik)
- Low latency redirect (< 10ms)
- 100:1 Read/Write ratio
```

---

## Back of Envelope

```
Write: 100M URL/gün → 100M / 10^5 = 1,000 write/s
Read:  100:1 → 100,000 read/s

URL boyutu: ~500 bytes
Kısa URL boyutu: ~100 bytes
Toplam: 100M × 600B = 60GB/gün
10 yıl: 60GB × 365 × 10 ≈ 220TB

Kısa URL uzunluğu:
6 karakter, base62 (a-z, A-Z, 0-9) = 62^6 = ~56 Milyar → Yeterli!
7 karakter = 62^7 = ~3.5 Trilyon
```

---

## API

```
POST /urls
  Body: { originalUrl, customAlias?, expiresAt? }
  Response: { shortUrl: "https://short.ly/abc123" }

GET /:shortCode
  Response: 302 Redirect → originalUrl
  (302: geçici → analytics için, 301 browser cache eder)

DELETE /urls/:shortCode
  Response: 204
```

---

## Short Code Üretme

### Yaklaşım 1: Hash (MD5/SHA)

```java
String shortCode = DigestUtils.md5Hex(originalUrl).substring(0, 6);
// Sorun: Collision mümkün
// Çözüm: Collision olursa suffix ekle ve retry
```

### Yaklaşım 2: Base62 Encode (Önerilen)

```java
// Auto-increment ID → Base62
// ID: 1        → "1"
// ID: 62       → "Z" (0-9 a-z A-Z)
// ID: 3844     → "ZZ"
// ID: 57,731,612 → "abc123"

public String encode(long id) {
    String chars = "0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ";
    StringBuilder sb = new StringBuilder();
    while (id > 0) {
        sb.append(chars.charAt((int)(id % 62)));
        id /= 62;
    }
    return sb.reverse().toString();
}

public long decode(String shortCode) {
    // Tersine çevir
}
```

### Yaklaşım 3: Pre-generated Key Service

```
Key Generation Service:
- Başlangıçta milyonlarca kısa kod üretir
- DB'ye yazar (kullanılmamış havuz)
- URL Shortener Service → Key Service'ten alır (key claim eder)
- Avantaj: Collision yok, ID increment coordination yok
- Dezavantaj: Ayrı servis karmaşıklığı
```

---

## High Level Design

```
[Browser]
    │
    │ GET short.ly/abc123
    ▼
[CDN / Edge Cache]  ← Hit: hemen redirect, < 5ms
    │ Miss
    ▼
[URL Shortener Service]
    │
    ├── Cache (Redis) ← Hit: 1ms, Miss: DB'ye git
    │
    └── [URL DB: PostgreSQL]
            shortCode → originalUrl, userId, expiresAt, createdAt
```

---

## Database Schema

```sql
CREATE TABLE urls (
    short_code   VARCHAR(10) PRIMARY KEY,
    original_url TEXT NOT NULL,
    user_id      BIGINT,
    expires_at   TIMESTAMP,
    created_at   TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_urls_user_id ON urls(user_id);
-- short_code PRIMARY KEY → zaten index
```

---

## Cache Katmanı

```java
@Service
public class UrlService {

    @Cacheable(value = "urls", key = "#shortCode")
    public String getOriginalUrl(String shortCode) {
        Url url = urlRepository.findByShortCode(shortCode)
            .orElseThrow(() -> new UrlNotFoundException(shortCode));

        if (url.isExpired()) {
            throw new UrlExpiredException(shortCode);
        }

        return url.getOriginalUrl();
    }

    @CacheEvict(value = "urls", key = "#shortCode")
    public void deleteUrl(String shortCode) {
        urlRepository.deleteByShortCode(shortCode);
    }
}
```

---

## Deep Dive: Yüksek Read Throughput

```
100K redirect/s için:

Tier 1: CDN (Global Edge)
- Popüler URL'ler edge'de cache
- Cache-Control: max-age=3600 (değişmeyen URL'ler için)
- Hit: < 5ms (kullanıcıya yakın)
- Worldwide, multi-region

Tier 2: Redis Cluster
- 100K/s → Redis kolayca handle eder
- Shard by shortCode hash
- TTL: URL expiry ile aynı

Tier 3: PostgreSQL
- Yalnızca cache miss durumunda
- Read replica: write/read ayrımı
- Connection pooling (PgBouncer)
```

---

## Analytics (Opsiyonel)

```
Her redirect loglanır:
- shortCode, timestamp, userAgent, country, referer

Async işlem (redirect'i yavaşlatma):
GET /:shortCode
    → Redirect gönder (hızlı)
    → Kafka'ya event publish et (async)

Kafka consumer:
    → ClickHouse veya S3 (analytics DB)
    → Aggregate: günlük/haftalık click count

NOT: 301 redirect browser cache eder → analytics çalışmaz
     302 redirect her seferinde server'a gelir → analytics çalışır
```

---

## Custom Alias

```java
// POST /urls { originalUrl, customAlias: "my-blog" }

public String createShortUrl(String originalUrl, String customAlias) {
    if (customAlias != null) {
        // Müsait mi?
        if (urlRepository.existsByShortCode(customAlias)) {
            throw new AliasAlreadyTakenException(customAlias);
        }
        // Format geçerli mi?
        validateAlias(customAlias);  // alphanumeric, 3-20 char
        return save(originalUrl, customAlias);
    }
    // Auto-generate
    return save(originalUrl, generateShortCode());
}
```

---

## Mülakat Soruları

**S: Collision'ı nasıl handle edersin?**
C: Base62 + auto-increment ID ile collision yok (ID unique).
   Hash ile collision'da: URL + userId + timestamp hash → tekrar.
   Ya da: Pre-generated key pool.

**S: Expired URL'ler DB'yi dolduruyor?**
C: Scheduler ile expired URL'leri sil (TTL geçmişler).
   Soft delete: status = 'EXPIRED' → gecikmiş hard delete.
   Partition by created_at → eski partition'ları drop et.

**S: Custom alias race condition (iki kullanıcı aynı anda)?**
C: DB unique constraint → sadece biri başarılı, diğeri exception.
   Application-level lock (Redis) opsiyonel ama DB constraint yeterli.
