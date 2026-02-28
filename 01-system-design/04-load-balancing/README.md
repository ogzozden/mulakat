# Load Balancing

---

## Nedir?

Gelen trafiği birden fazla sunucuya dağıtarak:
- Tek noktada yoğunlaşmayı önler
- High availability sağlar
- Horizontal scaling mümkün kılar

---

## Algoritmalar

### Round Robin
```
Request 1 → Server A
Request 2 → Server B
Request 3 → Server C
Request 4 → Server A (tekrar)

Artı: Basit, eşit dağılım
Eksi: Server kapasiteleri farklıysa verimsiz
```

### Weighted Round Robin
```
Server A: weight=3 (güçlü)
Server B: weight=1 (zayıf)
→ A'ya 3 istek, B'ye 1 istek

Ne zaman: Heterojen server'lar
```

### Least Connections
```
En az aktif bağlantısı olan server'a gönder.

Ne zaman: İstek süreleri değişkense
          (bazı request 10ms, bazısı 500ms)
Artı: Yük daha dengeli dağılır
```

### IP Hash
```
Hash(client IP) % server_count → Server seç
Aynı IP → her zaman aynı server

Ne zaman: Session affinity gerekince (sticky session)
Eksi: Server down → o client'ların session'ları kaybolur
```

### Least Response Time
```
En hızlı cevap veren + en az bağlantılı server'a gönder.
Modern cloud LB'lerin kullandığı.
```

---

## Layer 4 vs Layer 7

### Layer 4 (Transport Layer)
```
IP + Port bazlı routing.
İçeriği okumaz → hızlı.
TCP/UDP packet seviyesi.

Kullanım: Raw throughput, DNS load balancing
Örn: AWS NLB (Network Load Balancer)
```

### Layer 7 (Application Layer)
```
HTTP header, URL, cookie bazlı routing.
İçeriği okur → daha akıllı, biraz daha yavaş.

Örnekler:
- /api/orders → Order Service
- /api/payments → Payment Service
- Cookie: userId → aynı server (sticky)
- X-Country: TR → TR region server

Kullanım: Microservice routing, API gateway
Örn: AWS ALB, Nginx, Kong, Traefik
```

---

## Kubernetes'te Load Balancing

```
Cluster içi:
kube-proxy → iptables/IPVS ile Service IP → Pod IP routing
Service (ClusterIP): iç traffic için round-robin

Cluster dışı:
Ingress Controller (Nginx, Traefik, ALB)
→ External traffic → Service → Pod

HPA (Horizontal Pod Autoscaler):
CPU/Memory %70 aşıldı → Yeni pod ekle → LB otomatik dahil eder
```

```yaml
apiVersion: v1
kind: Service
metadata:
  name: order-service
spec:
  selector:
    app: order-service
  ports:
    - port: 80
      targetPort: 8080
  type: ClusterIP  # Internal LB

# Ingress için external:
apiVersion: networking.k8s.io/v1
kind: Ingress
spec:
  rules:
    - host: api.getir.com
      http:
        paths:
          - path: /orders
            backend:
              service:
                name: order-service
```

---

## Health Check & Auto-Recovery

```
LB her server için periyodik health check:
GET /health → 200 OK → trafiği gönder
             → 503 / Timeout → trafikten çıkar → alert

Pod restart sonrası:
Readiness probe PASS → LB tekrar dahil eder
Kullanıcı fark etmez (diğer pod'lar devam etti)
```

---

## Sticky Session (Session Affinity)

```
Problem:
Stateful app → Session memory'de
Round-robin → farklı server → session yok!

Çözüm 1: Sticky Session
IP hash veya cookie → aynı server
Eksi: Server down → session kaybı

Çözüm 2: Stateless App (Best Practice)
Session → Redis'te tut
Her server aynı session'ı okuyabilir
→ Round-robin güvenli, server down sorun değil
```

---

## Mülakat Soruları

**S: Getir'de load balancing nasıl çalışıyor?**
C: Kubernetes Service + HPA. İç traffic kube-proxy round-robin.
   External traffic AWS ALB → Ingress → Service → Pod.
   HPA %70 CPU'da scale out → Yeni pod'lar otomatik LB'ye dahil.

**S: Bir pod sürekli hata veriyorsa?**
C: Readiness probe fail → LB'den çıkar.
   Liveness probe fail → Pod restart.
   Eğer hata devam ederse → CrashLoopBackOff → K9s ile log bak.
   Alert: error rate pod bazında izleniyor mu? → New Relic.

**S: Global load balancing nasıl yaparsın?**
C: DNS bazlı (Latency routing — Route53).
   Kullanıcıya en yakın region'a yönlendir.
   Anycast IP ile (CDN kullanır).
   Active-Active: Her region trafik alır.
   Active-Passive: Primary region fail olunca failover.
