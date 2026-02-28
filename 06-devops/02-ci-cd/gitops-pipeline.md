# CI/CD Pipeline & GitOps

---

## Mevcut Stack

```
Bitbucket Pipeline → GitHub'a migrate ediliyor
GitOps: ArgoCD
Container: Docker → ECR (AWS Elastic Container Registry)
K8s: EKS (manifest repo ayrı)
Secret: Vault
Monitoring: New Relic + CloudWatch
```

---

## Pipeline Adımları

```
PR açıldı
    │
    ├── 1. Linting + Type Checking
    │      ESLint, Checkstyle, Prettier
    │
    ├── 2. Security Scanning
    │      Gitleaks (secret leak detection)
    │      SonarQube (code quality + security)
    │
    ├── 3. Unit Tests
    │      Coverage: %80 minimum
    │      Critical business logic: %100
    │
    ├── 4. Integration Tests
    │
    ├── 5. Build Docker Image
    │
    ├── 6. Push to ECR
    │      Tag: commit hash (dev), semantic version (prod)
    │
    └── 7. Manifest Repo Güncelle (GitOps)
           manifest-repo/dev/deployment.yaml
           image: myapp:abc1234
           ArgoCD bu değişikliği görür → deploy eder
```

---

## GitOps Felsefesi

```
CI Pipeline → ASLA prod'a dokunmaz
Her şey Git üzerinden yürür

manifest-repo/
├── base/
│   ├── deployment.yaml      ← Ortak config
│   ├── service.yaml
│   └── hpa.yaml
└── overlays/
    ├── dev/
    │   └── kustomization.yaml  ← Dev spesifik overrides
    ├── staging/
    │   └── kustomization.yaml
    └── prod/
        └── kustomization.yaml  ← Prod: replicas, limits farklı
```

### ArgoCD Akışı

```
Git Push (manifest değişti)
    │
    ▼
ArgoCD fark eder (polling veya webhook)
    │
    ▼
K8s cluster'a apply eder
    │
    ▼
Yeni pod'lar ayağa kalkar (Rolling Update)
    │
    ▼
Eski pod'lar kapanır
```

---

## SonarQube Quality Gates

```
Kriterleri geçemeyen PR merge edilemez:
- Code Coverage: >= %80
- Duplicated Lines: < %3
- Critical Bugs: 0
- Vulnerabilities: 0
- Code Smells: A rating
- Security Hotspots: reviewed

Critical business logic:
- Coverage: %100 beklenti
- Her edge case test edilmiş olmalı
```

---

## Kubernetes Konfigürasyonu

### Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: checkout-service
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 20%          # +%20 kapasite (geçici)
      maxUnavailable: 10%    # Max %10 pod down olabilir
  template:
    spec:
      containers:
        - name: checkout-service
          image: myapp:$(IMAGE_TAG)
          resources:
            requests:
              memory: "256Mi"
              cpu: "250m"
            limits:
              memory: "512Mi"
              cpu: "500m"
          readinessProbe:
            httpGet:
              path: /health/ready
              port: 8080
            initialDelaySeconds: 10
            periodSeconds: 5
          livenessProbe:
            httpGet:
              path: /health/live
              port: 8080
            initialDelaySeconds: 30
```

### HPA (Horizontal Pod Autoscaler)

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: checkout-service-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: checkout-service
  minReplicas: 3
  maxReplicas: 20
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70   # %70 CPU'da scale out
    - type: Resource
      resource:
        name: memory
        target:
          type: Utilization
          averageUtilization: 70
```

### Vault Secret Injection

```yaml
# Annotation ile runtime'da inject
spec:
  template:
    metadata:
      annotations:
        vault.hashicorp.com/agent-inject: "true"
        vault.hashicorp.com/role: "checkout-service"
        vault.hashicorp.com/agent-inject-secret-db: "secret/checkout/db"
# Secret manifest'te asla saklanmaz
# Her ortam (dev/staging/prod) kendi Vault role'üne sahip
```

---

## Tagging Stratejisi

```
Dev ortamı:  commit hash   → myapp:abc1234f
             Otomatik (pipeline'da)

Prod ortamı: semantic ver  → myapp:1.2.3
             Manuel (deployment zamanında biz atıyoruz)
             git tag -a v1.2.3 -m "Release 1.2.3"
```

---

## K9s Kullanımı

```bash
k9s                          # Başlat
:deploy                      # Deployment'ları listele
:pod                         # Pod'ları listele
l                            # Log görüntüle
d                            # Describe
ctrl+k                       # Pod'u kill (restart için)
:ns                          # Namespace değiştir
```

---

## Deployment Güvenliği (Trendyol Traffic Validator)

```
Trendyol'un mevcut yaklaşımı:
- 15+ specialized validator
- Deployment sonrası otomatik health check
- Error rate spike → otomatik rollback
- Traffic %10 → %50 → %100 aşamalı arttırma (Canary)
```

---

## Mülakat Soruları

**S: GitOps nedir, avantajı ne?**
C: Git = source of truth. Pipeline prod'a dokunmaz, manifest repo'ya
   commit atar. ArgoCD Git'i izler, cluster'ı sync eder.
   Avantaj: Audit trail, rollback kolay (git revert), environment
   consistency, separation of concerns.

**S: Rolling Update vs Blue-Green vs Canary?**
C: Rolling: Yavaş güncelle, her zaman availability var. Basit.
   Blue-Green: İki environment, anında switch. Rollback hızlı.
              Dezavantaj: 2x kaynak.
   Canary: %5 trafiği yeniye gönder, sorun yoksa artır.
           Risk en düşük, monitoring kritik.

**S: Pod crash loop'u nasıl debug edersin?**
C: k9s → pod → describe (event'lere bak) → log (crash öncesi).
   OOMKilled: memory limit artır. CrashLoopBackOff: uygulama hatası,
   log'a bak. ImagePullBackOff: image yok veya ECR erişim sorunu.

**S: Secret'ları nasıl yönetiyorsunuz?**
C: Vault kullanıyoruz. Secret'lar manifestlerde saklanmıyor.
   Runtime'da Vault agent annotation ile pod'a inject ediliyor.
   Her ortamın kendi Vault role'ü ve erişim seviyesi var.
