# Davranışsal Mülakat Soruları

STAR formatı: **S**ituation → **T**ask → **A**ction → **R**esult

---

## Kariyer Tanıtımı (Kendi Versiyonunu Yaz)

```
[Okul] → [İlk İş / Teknoloji] → [Neden Getir?]
Getir → [Hangi ekip, kaç yıl] → [Büyüme / Sorumluluklar]
Şu an → [Rol ve odak alanı]
```

**Yapı:**
> "Kariyerime [ilk iş] ile başladım.
> [Motivasyon] nedeniyle büyük ölçekli sistemlere geçmek istedim.
> [Şirkette] [X yıl], [ekip geçişleri ve büyüme].
> Şu an [alan]'da senior backend developer olarak görev yapıyorum."

---

## Ekip Yapısı (Konuşma Şablonu)

```
Agile/Scrum ritüelleri:
- Daily standup
- 2 haftalık sprint
- Grooming: tradeoff analizi, backlog önceliklendirme
- Sprint Review + Retrospective (glad/sad/mad formatı)
- Action items takibi
- [Ekibine özgü ritüel ekle]

Kültür:
- Customer First
- Pair analysis + development + monitoring
- Cost-aware development
- Tech bağımsız karar: akış ve data önce, teknoloji sonra
- Ekip kendi toolunu kanıtlayarak seçiyor
```

---

## Sık Sorulan Sorular

### "En büyük teknik başarın?"

> STAR formatında kendi deneyimini anlat. Seçenekler:

**A. Performance optimizasyonu:**
- Hangi endpoint yavaştı? Neden? (N+1, cache miss, sequential call?)
- Ne yaptın? (batch fetch, async, cache, DB index?)
- Sonuç: ms cinsinden iyileşme, kullanıcı etkisi

**B. Maliyet optimizasyonu:**
- Ne kadar eski/gereksiz veri birikmişti?
- RFC + implementasyon süreci nasıl geçti?
- Sonuç: maliyet tasarrufu, performans iyileşmesi

**C. Reliability / Observability:**
- Hangi monitoring boşluğu vardı?
- Ne kuruldu? (alert, dashboard, IaC)
- Sonuç: MTTD/MTTR iyileşmesi, önlenen incident

---

### "Çok zorlandığın bir teknik problem?"

**Yapı:**
1. Problem neydi? (ölçek, constraint, zaman baskısı)
2. Neden zordu? (trade-off'lar, bilinmeyenler)
3. Nasıl yaklaştın? (araştırma, pairing, RFC)
4. Çözüm neydi?
5. Öğrenme neydi?

**İyi senaryo örnekleri:**
- 0 downtime migration (dual-write/dual-consumer)
- Production incident kök neden analizi
- Distributed transaction problemi
- Büyük data migration

---

### "Bir şeyi değiştirmek istersen ne yaparsın?"

**RFC Süreci:**
> "Önce analiz yaparım: mevcut durum, problem, alternatifler, trade-off'lar.
> RFC belgesi yazarım: neden yapıyoruz, ne kazanıyoruz, risk nedir.
> Ekip ile grooming'de tartışırız: herkes görüşünü paylaşır.
> Kabul edilirse implement ederim, monitoring kurarım.
> Sonuçları ölçerim ve dokümante ederim."

---

### "Junior'ı nasıl geliştirdin?"

> "Mentor-mentee kültürünü benimsedim. Korkusuz developer yetiştirmek hedefim.
> Önce onların code review'larını detaylı yapardım — sadece hata değil, neden'i açıklardım.
> Pair programming: analiz aşamasından deployment'a kadar yanlarında olurdum.
> Bağımsız işler vererek sorumluluk duygusunu geliştirdim.
> Kalite pratiklerini (test yazma, code review yaklaşımı) aktardım.
> Sonuç: Ekipten ayrıldığımda süreci devralabilecek durumdaydılar."

---

### "Conflict yaşadın mı?"

> "Evet. Bir teknik yaklaşım anlaşmazlığında:
> Önce kendi bakış açımı netleştirdim — haklı mıyım, neden?
> 1-1 görüşme talep ettim.
> Problemi ve hissiyatımı açıkça ifade ettim.
> Karşı tarafı dinledim — belki gördüğüm bir şey yok.
> Teknik doğruları ortaya koyduk.
> Çözüme ulaştık. Disagree and commit prensibini uyguladım.
> Genel kural: Kişiye değil, probleme odaklan."

---

### "Aktif iş arayışın var mı?"

> "Mevcut rolümden memnunum, aktif arayışım yok.
> Ama [Şirket]'in ölçeğini ve teknoloji kültürünü uzun süredir takip ediyorum.
> Edindiğim deneyimi çok daha büyük bir ölçekte uygulamak
> ve yeni zorluklarla büyümek fikri beni heyecanlandırıyor.
> Bu pozisyon tam bu noktada kesişti, değerlendirmek istedim."

---

### "Sana iyi ekip ne demek?"

> "İyi ekip:
> - Açık iletişim: fikir ayrılığı saygıyla tartışılabilir
> - Teknik zorlama: birbirinden öğrenme kültürü
> - Sahiplenme: feature ownership, uçtan uca götürme
> - Bilgi paylaşımı: knowledge silo yok
> - Uzun vadeli düşünme: quick fix değil, doğru çözüm"


---

### "Ekibin en güçlü yönün nedir?"

**Tercihli cevap yapısı:**
1. Hızlı adaptasyon (yeni codebase, yeni ekip)
2. Kalite odaklı delivery (test, code review, monitoring)
3. Ownership: analiz → deployment tek kişi
4. Challenge sevmek: kimsenin girmek istemediği yerlere girmek
5. Kriz yönetimi: metrics, logs, hızlı müdahale

---

## Mülakatçıya Soracakların

```
Hangi ekiple çalışacağım?
Ekip nasıl çalışıyor? (Scrum, sprint boyutu, ritüeller)
En büyük teknik challenge nedir şu an?
Onboarding süreci nasıl işliyor?
Karar alma süreci nasıl? (RFC, ADR var mı?)
Benim gibi biri ekibe ne katar?
```

---

## System Design Mülakatı Başlangıcı

```
Adım 1: Functional Requirements
  "Hangi feature'ları kapsıyoruz?"
  [Kullanıcı gibi düşün, benzer ürün var mı?]

Adım 2: Scale
  "MAU/DAU ne kadar?"
  "Read heavy mi, write heavy mi?"

Adım 3: Non-Functional Requirements
  "Consistency kritik mi, availability mi?"
  "Latency hedefi nedir?"
  "CAP — hangisi önemli bu domain için?"

Adım 4: Back-of-Envelope (gerekirse)
  QPS, storage, bandwidth tahminleri

Adım 5: API + Entities (high-level)

Adım 6: High Level Design

Adım 7: Deep Dive (interviewer'ın odaklandığı alan)
  → Consistency (locking, saga)
  → Availability (circuit breaker, failover)
  → Scale (sharding, caching)
  → Performance (index, async, batch)
```
