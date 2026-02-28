# PostgreSQL — Derinlemesine

---

## Indexing

### B-Tree Index (Default)

```sql
-- Eşitlik ve range query
CREATE INDEX idx_orders_user_id ON orders(user_id);
CREATE INDEX idx_orders_created_at ON orders(created_at DESC);

-- Composite index — sıra önemli!
-- (user_id, status) → user_id veya (user_id + status) sorguları için iyi
-- status → bu index kullanılmaz!
CREATE INDEX idx_orders_user_status ON orders(user_id, status);

-- Hangi index kullanıldığını gör:
EXPLAIN ANALYZE SELECT * FROM orders WHERE user_id = 1 AND status = 'PENDING';
```

### Partial Index (Performans optimizasyonu)

```sql
-- Sadece ACTIVE order'lar için index
-- Tüm tablodaki 400M kayıt yerine sadece aktif olan ~1M kayıt
CREATE INDEX idx_orders_active ON orders(user_id)
WHERE status IN ('PENDING', 'CONFIRMED', 'IN_DELIVERY');

-- Getir: 400M kayıtlı order DB'de bu tip optimizasyon kritik
```

### Index Türleri

```sql
-- GIN Index — Array, JSONB, full-text search
CREATE INDEX idx_order_tags ON orders USING GIN(tags);
SELECT * FROM orders WHERE tags @> ARRAY['vegetarian'];

-- BRIN Index — Büyük sequential data (time-series, log)
CREATE INDEX idx_orders_created_brin ON orders USING BRIN(created_at);
-- B-Tree'den küçük, sequential scan hızlandırır

-- Hash Index — Eşitlik sorguları için (B-Tree'den hızlı)
CREATE INDEX idx_orders_hash ON orders USING HASH(order_uuid);
```

---

## Partitioning

### Range Partitioning (Tarih bazlı)

```sql
-- Ana tablo
CREATE TABLE orders (
    id BIGINT NOT NULL,
    user_id BIGINT NOT NULL,
    status VARCHAR(50),
    created_at TIMESTAMP NOT NULL
) PARTITION BY RANGE (created_at);

-- Partition'lar
CREATE TABLE orders_2024_q1 PARTITION OF orders
    FOR VALUES FROM ('2024-01-01') TO ('2024-04-01');

CREATE TABLE orders_2024_q2 PARTITION OF orders
    FOR VALUES FROM ('2024-04-01') TO ('2024-07-01');

-- Eski partition'ları archive'a taşı veya drop et
-- Cold data → S3 (Getir: order DB optimization inisiyatifi)
```

### List Partitioning (Status bazlı)

```sql
CREATE TABLE orders (
    id BIGINT NOT NULL,
    status VARCHAR(50) NOT NULL,
    ...
) PARTITION BY LIST (status);

CREATE TABLE orders_active PARTITION OF orders
    FOR VALUES IN ('PENDING', 'CONFIRMED', 'IN_DELIVERY');

CREATE TABLE orders_completed PARTITION OF orders
    FOR VALUES IN ('DELIVERED', 'CANCELLED', 'REFUNDED');

-- Hot/Cold ayrımı: active table küçük → hızlı
```

---

## Advanced Query Optimization

### EXPLAIN ANALYZE

```sql
EXPLAIN ANALYZE
SELECT u.name, COUNT(o.id) as order_count
FROM users u
LEFT JOIN orders o ON o.user_id = u.id
WHERE o.created_at > NOW() - INTERVAL '30 days'
GROUP BY u.id;

-- Dikkat: Seq Scan → Index gerekiyor
-- Index Scan → iyi
-- Nested Loop (küçük set) → iyi
-- Hash Join (büyük set) → iyi
-- rows=1000 ama actual rows=100000 → istatistik eskimiş → ANALYZE çalıştır
```

### Window Functions

```sql
-- Her kullanıcının son 5 siparişi
SELECT * FROM (
    SELECT *,
        ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY created_at DESC) AS rn
    FROM orders
) ranked
WHERE rn <= 5;

-- Running total
SELECT id, amount,
    SUM(amount) OVER (ORDER BY created_at) AS running_total
FROM orders
WHERE user_id = 1;

-- Lag/Lead — Bir önceki/sonraki kayıt
SELECT id, status, created_at,
    LAG(status) OVER (ORDER BY created_at) AS prev_status
FROM order_status_history
WHERE order_id = 1;
```

### CTE (Common Table Expression)

```sql
-- Recursive CTE — Kategori hiyerarşisi
WITH RECURSIVE category_tree AS (
    -- Base: kök kategoriler
    SELECT id, name, parent_id, 0 as depth
    FROM categories WHERE parent_id IS NULL

    UNION ALL

    -- Recursive: alt kategoriler
    SELECT c.id, c.name, c.parent_id, ct.depth + 1
    FROM categories c
    JOIN category_tree ct ON c.parent_id = ct.id
)
SELECT * FROM category_tree ORDER BY depth, name;
```

---

## Transactions & Locking

### Advisory Lock

```sql
-- Application-level distributed lock
-- Örn: Tek bir işin çalıştığından emin olmak için (Scheduler)

SELECT pg_try_advisory_lock(12345);  -- Lock al (blocking değil)
-- true → başarılı, false → başkası almış

-- Transaction bitince otomatik serbest
-- Veya:
SELECT pg_advisory_unlock(12345);
```

### SELECT FOR UPDATE SKIP LOCKED

```sql
-- Queue pattern — Birden fazla worker, her biri farklı iş alsın
-- Kafka veya RabbitMQ yoksa DB-based queue

BEGIN;
SELECT * FROM jobs
WHERE status = 'PENDING'
ORDER BY created_at
LIMIT 1
FOR UPDATE SKIP LOCKED;  -- Başkasının lock ettiği satırı atla!

UPDATE jobs SET status = 'PROCESSING' WHERE id = :id;
COMMIT;
```

---

## Monitoring & Maintenance

```sql
-- Slow queries (pg_stat_statements gerekli)
SELECT query, calls, total_exec_time / calls as avg_ms, rows
FROM pg_stat_statements
ORDER BY avg_ms DESC
LIMIT 10;

-- Index kullanımı
SELECT schemaname, tablename, indexname,
    idx_scan, idx_tup_read, idx_tup_fetch
FROM pg_stat_user_indexes
ORDER BY idx_scan ASC;  -- Hiç kullanılmayan indexler → kaldır

-- Bloat (şişmiş tablo) — VACUUM FULL veya REPACK
SELECT relname, n_dead_tup, n_live_tup,
    ROUND(n_dead_tup::numeric/GREATEST(n_live_tup,1)*100, 2) AS dead_pct
FROM pg_stat_user_tables
ORDER BY n_dead_tup DESC;

-- Table size
SELECT relname, pg_size_pretty(pg_total_relation_size(oid))
FROM pg_class
WHERE relkind = 'r'
ORDER BY pg_total_relation_size(oid) DESC;

-- Connection count
SELECT count(*), state FROM pg_stat_activity GROUP BY state;
```

---

## PostgreSQL JSONB

```sql
-- Flexible schema + structured query birlikte
CREATE TABLE products (
    id BIGINT PRIMARY KEY,
    name TEXT,
    attributes JSONB  -- Flexible
);

INSERT INTO products VALUES (1, 'T-Shirt',
    '{"color": "red", "sizes": ["S", "M", "L"], "weight": 200}');

-- JSONB sorguları
SELECT * FROM products WHERE attributes->>'color' = 'red';
SELECT * FROM products WHERE attributes @> '{"color": "red"}';
SELECT * FROM products WHERE attributes->'sizes' ? 'L';  -- Array'de var mı?

-- GIN Index ile hızlı JSONB sorgusu
CREATE INDEX idx_products_attrs ON products USING GIN(attributes);

-- Getir'de kullanım: basket item'larının flexible attribute'ları
```

---

## Mülakat Soruları

**S: 400M kayıtlı tabloda query yavaş, ne yaparsın?**
C: EXPLAIN ANALYZE ile bak: Seq Scan var mı?
   Index ekle (query pattern'e göre).
   Partial index: sadece aktif kayıtlar için.
   Partition: tarih bazlı — eski data'ya dokunmadan.
   Archiving: eski data'yı taşı (Getir order DB inisiyatifi).

**S: Vakumlama neden önemli?**
C: PostgreSQL MVCC: eski sürümler silinmez, işaretlenir.
   VACUUM → dead tuple'ları temizler → disk alanı geri kazanılır.
   Autovacuum: otomatik ama yoğun yük altında yetişmeyebilir.
   n_dead_tup yüksekse → manual VACUUM ANALYZE.

**S: N+1 Hibernate'de nasıl tespit edersin?**
C: Hibernate query log'u aç: show_sql=true.
   100 entity için 101 query görürsün.
   Spring Boot: p6spy veya datasource-proxy ile query sayısı metric.
   Çözüm: JOIN FETCH, @BatchSize, @EntityGraph.
