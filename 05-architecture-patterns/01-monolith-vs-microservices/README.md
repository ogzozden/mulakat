# Monolith vs Microservices

---

## Monolith

```
Tek deployable unit.
Tüm feature'lar aynı process'te.

Türleri:
- Modular Monolith: İçeride iyi organize, ama tek deploy
- Big Ball of Mud: Spaghetti code, kötü organizasyon
- Layered: Controller → Service → Repository katmanlar
```

### Avantajlar

```
✅ Basit: Tek servis, tek DB, tek deploy
✅ Hızlı geliştirme: No distributed system complexity
✅ Transaction: ACID, cross-service sorun yok
✅ Debugging: Stack trace tek yerde
✅ Testing: Integration test basit
✅ Başlangıç için ideal (startup, küçük ekip)
```

### Dezavantajlar

```
❌ Scaling: Tüm uygulama scale edilmeli (seçici değil)
❌ Deploy: Küçük değişiklik → tüm uygulama deploy
❌ Teknoloji: Tek dil, tek framework
❌ Fault isolation: Bir bug tüm sistemi çökertebilir
❌ Team scaling: Büyük ekipte conflict (aynı codebase)
```

---

## Microservices

```
Her servis:
- Bağımsız deploy edilebilir
- Kendi veritabanı (database per service)
- Single responsibility (bir bounded context)
- API üzerinden iletişim
```

### Avantajlar

```
✅ Bağımsız scaling (sadece yavaş servisi scale et)
✅ Teknoloji bağımsızlık (her servis farklı dil/DB)
✅ Fault isolation (bir servis düşse diğerleri çalışır)
✅ Küçük, odaklı ekipler (Conway's Law)
✅ Bağımsız deploy (CI/CD hızlı)
```

### Dezavantajlar

```
❌ Distributed system complexity
❌ Network latency & failure
❌ Distributed transaction (Saga gerekir)
❌ Data consistency (eventual)
❌ Operational overhead (N servis monitör, deploy, scale)
❌ Testing karmaşık (contract test, integration test)
❌ Service discovery, API gateway gerekir
❌ Maliyet (N × DB, N × container)
```

---

## Ne Zaman Geçiş?

```
Monolith ile başla → Sorunlar ortaya çıkınca böl

Geçiş sinyalleri:
- Farklı ekipler sürekli birbirini bloklıyor
- Deploy tek bir takımı etkiliyor, diğerleri bekliyor
- Belirli bir modül ayrı scale edilmeli
- Teknoloji değiştirmek gerekiyor (bir modül için)
- Team autonomy kritik

Strangler Fig Pattern (Kademeli geçiş):
Yeni feature'lar microservice olarak yaz.
Eski monolith kodu kademeli migrate et.
Hiçbir zaman "Big Bang" rewrite yapma.

Getir örneği:
Monolith → Microservices yolculuğu
Önce Checkout → Ayrı servis
Sonra Payment → Ayrı servis
Sonra Restaurant → Ayrı servis...
RFC yazdım, migration sürecine destek verdim
```

---

## Modular Monolith (Ara Adım)

```
Monolith içinde net sınırlar:
src/
├── order/          ← Kendi domain, kendi DB katmanı
│   ├── domain/
│   ├── application/
│   └── infrastructure/
├── payment/        ← Kendi domain
└── notification/   ← Kendi domain

Avantaj:
- Dış kompleksite yok (ağ, service discovery yok)
- İçeride net sınırlar → gerektiğinde kolay bölme
- Startup için ideal

Geçiş yolu:
Modular Monolith → Servis sınırları net → Extract → Microservice
```

---

## Conway's Law

```
"Organizasyonlar, kendi iletişim yapılarını yansıtan sistemler üretir."

3 ekip → 3 servis
Ekipler arası sınır = Servisler arası sınır

Inverse Conway Maneuver:
Önce istenen mimariyi tasarla →
Sonra ekipleri o mimariye göre organize et

Getir: Her ekip bir domain'in sahibi
Checkout Team → Checkout Service + Basket Service
Order Team → Order Service + Order History
Payment Team → Payment Service
```

---

## Service Mesh (İleri Seviye)

```
Microservice'ler arası iletişimi yönetir:
- Traffic routing
- Load balancing
- mTLS (mutual TLS, service-to-service güvenlik)
- Circuit breaking
- Observability (tracing, metrics)

Örnekler: Istio, Linkerd, Consul Connect

Nasıl çalışır:
Her pod'a sidecar proxy (Envoy) inject edilir.
Servis → Sidecar → Ağ → Sidecar → Hedef Servis

Getir: Kubernetes native + Istio benzeri çözümler
Trendyol: Muhtemelen Service Mesh (büyük ölçek)
```

---

## Mülakat Soruları

**S: Microservices'e geçişi nasıl yapardın?**
C: Strangler Fig. Aniden tüm monolith'i parçalama.
   Domain sınırlarını belirle (DDD Bounded Context).
   En fazla bağımsız çalışan servisi önce çıkar.
   API gateway ekle (Monolith ve yeni servis yan yana).
   Traffic kademeli yeni servise taşı.
   Test: Contract test + monitoring.

**S: Microservices'in en büyük zorluğu nedir?**
C: Distributed transaction. ACID yok, Saga gerekiyor.
   Partial failure: Bir servis down, sistem ne yapacak?
   Observability: Distributed tracing olmadan debug imkansız.
   Data consistency: Eventual consistency ile yaşamayı öğrenmek.

**S: Monolith de olabilir mi senior architect olarak?**
C: Kesinlikle. Bağlam önemli. Startup, küçük ekip, hız öncelikli → Monolith.
   Teknik doğruyu değil, iş gereksinimini çözen doğruyu seç.
   Over-engineering anti-pattern. Microservices kendi başına hedef değil.
