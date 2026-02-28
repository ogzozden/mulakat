# Time-Series Databases

---

## Nedir?

Zaman damgasına bağlı sürekli veri için optimize edilmiş DB.
Örn: Metrik, sensor, log, financial tick data.

```
Geleneksel DB'den farkı:
- Write-heavy (sürekli yeni veri geliyor)
- Time-range query (son 1 saat, son 7 gün)
- Aggregation: AVG, SUM, COUNT per time window
- Data retention: eski veri otomatik silinir
- Compression: benzer değerler efektif sıkıştırılır
```

---

## InfluxDB

```
Terminoloji:
- Measurement: Tablo benzeri (orders.count, cpu.usage)
- Tags: Index'lenmiş metadata (service=checkout, host=pod-1)
- Fields: Değerler (count=100, latency=250.5)
- Timestamp: Otomatik

Query dili: InfluxQL (SQL benzeri) veya Flux (functional)
```

```sql
-- Checkout service latency son 1 saat
SELECT MEAN("response_time"), MAX("response_time"), PERCENTILE("response_time", 99)
FROM "http_requests"
WHERE "service" = 'checkout' AND time > now() - 1h
GROUP BY time(1m)  -- 1 dakikalık bucket'lar
```

---

## TimescaleDB (PostgreSQL Extension)

```sql
-- PostgreSQL üzerine time-series
-- Avantaj: PostgreSQL SQL + JOIN'ler çalışır

CREATE TABLE metrics (
    time        TIMESTAMPTZ NOT NULL,
    service     TEXT NOT NULL,
    metric_name TEXT NOT NULL,
    value       DOUBLE PRECISION
);

-- Hypertable'a çevir (otomatik time-based partitioning)
SELECT create_hypertable('metrics', 'time');

-- Query (normal PostgreSQL SQL)
SELECT time_bucket('5 minutes', time) AS bucket,
       service,
       AVG(value) as avg_value,
       MAX(value) as max_value
FROM metrics
WHERE metric_name = 'response_time'
  AND time > NOW() - INTERVAL '1 hour'
GROUP BY bucket, service
ORDER BY bucket;

-- Data retention policy
SELECT add_retention_policy('metrics', INTERVAL '30 days');
```

---

## Ne Zaman Kullanılır?

```
✅ Kullan:
- IoT sensor data (sıcaklık, basınç sürekli geliyor)
- Application metrics (CPU, memory, latency)
- Financial data (stock price, trade)
- Event log (anlık metrik, dakikada binlerce)

❌ Kullanma:
- Business entity (order, user, product)
- ACID transaction gereken
- Join-heavy queries

Getir'de:
- Infrastructure metrics → CloudWatch (managed time-series)
- Custom metrics → New Relic (APM + time-series)
- Doğrudan InfluxDB yok, ama bu pattern'da çalışıyor
```

---

## Karşılaştırma

```
InfluxDB:
+ TSM storage (çok iyi compression)
+ Grafana native entegrasyon
+ Flux dili güçlü
- Standalone, ek operasyonel yük

TimescaleDB:
+ PostgreSQL üzerine → mevcut tooling
+ SQL + JOIN → business data ile join
+ Karar: Zaten PostgreSQL var → TimescaleDB ekle

Prometheus:
+ Metrics pull model
+ Grafana ile standart
+ K8s native
- Long-term storage zayıf

CloudWatch:
+ AWS managed
+ Zero ops
+ AWS resource'larla entegre
- Pahalı olabilir, vendor lock-in
```

---

## Mülakat Soruları

**S: Metrics için neden özel DB gerekiyor?**
C: Write throughput çok yüksek (saniyede binlerce point).
   Time-range query çok sık (son 1 saat avg CPU).
   PostgreSQL bu pattern'da yavaş kalır ve şişer.
   Time-series DB: LSM tree, delta encoding → çok verimli.

**S: Getir'de metrics nasıl toplanıyor?**
C: New Relic agent → application metrics (APM).
   CloudWatch → AWS resource metrics.
   Her iki sistem de time-series prensibinde çalışıyor.
   IaC ile alarm threshold tanımlanıyor.
