# Docker & Kubernetes

---

## Docker Temelleri

### Dockerfile Best Practices

```dockerfile
# Multi-stage build — küçük final image
FROM maven:3.9-eclipse-temurin-17 AS builder
WORKDIR /app
COPY pom.xml .
RUN mvn dependency:go-offline  # Cache layer

COPY src ./src
RUN mvn package -DskipTests

# Final image — sadece JRE
FROM eclipse-temurin:17-jre-alpine
WORKDIR /app

# Security: root çalıştırma
RUN addgroup -S appgroup && adduser -S appuser -G appgroup
USER appuser

COPY --from=builder /app/target/app.jar app.jar

# Health check
HEALTHCHECK --interval=30s --timeout=3s --retries=3 \
    CMD wget -q -O- http://localhost:8080/actuator/health | grep -q UP

EXPOSE 8080
ENTRYPOINT ["java", \
    "-XX:+UseContainerSupport", \
    "-XX:MaxRAMPercentage=75.0", \
    "-jar", "app.jar"]
```

### Docker Compose (Local Development)

```yaml
version: "3.8"
services:
  app:
    build: .
    ports:
      - "8080:8080"
    environment:
      SPRING_DATASOURCE_URL: jdbc:postgresql://postgres:5432/orderdb
      SPRING_DATA_REDIS_HOST: redis
      SPRING_KAFKA_BOOTSTRAP_SERVERS: kafka:9092
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_started

  postgres:
    image: postgres:15
    environment:
      POSTGRES_DB: orderdb
      POSTGRES_USER: user
      POSTGRES_PASSWORD: password
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U user -d orderdb"]
      interval: 5s
      timeout: 3s
      retries: 5
    volumes:
      - postgres-data:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"

  kafka:
    image: confluentinc/cp-kafka:7.5.0
    environment:
      KAFKA_BROKER_ID: 1
      KAFKA_ZOOKEEPER_CONNECT: zookeeper:2181
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://kafka:9092
    depends_on:
      - zookeeper

volumes:
  postgres-data:
```

---

## Kubernetes Temel Kavramlar

```
Pod: En küçük deploy birimi. 1+ container.
     Ephemeral — ölünce yenisi oluşturulur.

ReplicaSet: N pod çalıştır. Pod ölürse yenisini başlat.

Deployment: ReplicaSet'i yönetir. Rolling update, rollback.

Service: Pod'lara stabil IP/DNS. Load balancing.
  ClusterIP:    İç iletişim (default)
  NodePort:     Node IP'si üzerinden dış erişim
  LoadBalancer: Cloud LB (AWS ALB)

Ingress: HTTP routing kuralları. Domain bazlı routing.

ConfigMap: Secret olmayan environment config.
Secret:    Şifrelenmiş hassas veri.
           Getir'de: Vault ile manage, runtime inject.

PersistentVolume: Stateful data (DB pod'ları için).
HPA: CPU/Memory'ye göre pod sayısını ayarla.
```

---

## Deployment Manifest

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: checkout-service
  namespace: production
spec:
  replicas: 3
  selector:
    matchLabels:
      app: checkout-service
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1          # +1 fazla pod (3+1=4)
      maxUnavailable: 0    # Hiçbir pod unavailable olmasın
  template:
    metadata:
      labels:
        app: checkout-service
    spec:
      containers:
        - name: checkout-service
          image: myecr.amazonaws.com/checkout-service:v1.2.3
          ports:
            - containerPort: 8080
          env:
            - name: SPRING_PROFILES_ACTIVE
              value: "production"
            - name: DB_PASSWORD
              valueFrom:
                secretKeyRef:       # Vault tarafından inject edilir
                  name: checkout-db-secret
                  key: password
          resources:
            requests:
              memory: "256Mi"
              cpu: "250m"
            limits:
              memory: "512Mi"
              cpu: "500m"
          readinessProbe:
            httpGet:
              path: /actuator/health/readiness
              port: 8080
            initialDelaySeconds: 15
            periodSeconds: 5
            failureThreshold: 3
          livenessProbe:
            httpGet:
              path: /actuator/health/liveness
              port: 8080
            initialDelaySeconds: 30
            periodSeconds: 10
            failureThreshold: 3
```

---

## HPA (Horizontal Pod Autoscaler)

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
          averageUtilization: 70   # %70 → scale out
    - type: Resource
      resource:
        name: memory
        target:
          type: Utilization
          averageUtilization: 70
  behavior:
    scaleUp:
      stabilizationWindowSeconds: 60   # 1 dakika stable bekle
      policies:
        - type: Pods
          value: 2                       # Max 2 pod ekle
          periodSeconds: 60
    scaleDown:
      stabilizationWindowSeconds: 300  # 5 dakika stable bekle (erken scale-in önle)
```

---

## Kustomize ile Overlay

```yaml
# base/deployment.yaml
# Ortak konfigürasyon

# overlays/production/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - ../../base

patches:
  - patch: |-
      - op: replace
        path: /spec/replicas
        value: 5  # Prod'da 5 replica
    target:
      kind: Deployment
      name: checkout-service

images:
  - name: checkout-service
    newTag: v1.2.3  # Prod image tag
```

---

## Vault ile Secret Yönetimi

```yaml
# Pod annotation ile Vault inject
metadata:
  annotations:
    vault.hashicorp.com/agent-inject: "true"
    vault.hashicorp.com/role: "checkout-service-prod"
    vault.hashicorp.com/agent-inject-secret-db-password: "secret/checkout/prod/db"
    vault.hashicorp.com/agent-inject-template-db-password: |
      {{- with secret "secret/checkout/prod/db" -}}
      export DB_PASSWORD="{{ .Data.data.password }}"
      {{- end }}
```

---

## K9s Hızlı Referans

```bash
k9s                     # Başlat

# Navigasyon
:deploy                 # Deployment listesi
:pod                    # Pod listesi
:svc                    # Service listesi
:hpa                    # HPA listesi
:ns                     # Namespace seç
:ctx                    # Context değiştir

# Pod Operasyonları
l                       # Log görüntüle
<shift>-f               # Port forward
<ctrl>-k                # Pod kill (restart)
d                       # Describe
e                       # Edit YAML
s                       # Shell into pod

# Arama
/                       # Filter (isim ile)
```

---

## Mülakat Soruları

**S: Pod crash olunca ne yaparsın?**
C: k9s → :pod → pod seç → d (describe) → Events'e bak.
   OOMKilled: Memory limit artır (resources.limits.memory).
   CrashLoopBackOff: l (log) → uygulama hatasına bak.
   ImagePullBackOff: Image tag yanlış veya ECR erişim sorunu.
   Son deployment ne zaman? Rollback: kubectl rollout undo deployment/name.

**S: Zero downtime deployment nasıl?**
C: Rolling update (maxUnavailable: 0).
   Readiness probe: Yeni pod ready olmadan eski pod kapatılmaz.
   Graceful shutdown: Mevcut request'leri bitir (30s timeout).
   Prestart hook: Warmup (cache ısıt, DB bağlantısı kur).

**S: Kubernetes'te stateful uygulama nasıl çalıştırılır?**
C: StatefulSet: Her pod'un stabil hostname'i var (pod-0, pod-1).
   PersistentVolumeClaim: Her pod'un kalıcı disk'i var.
   Ama production DB'leri genellikle managed service (RDS, Atlas, ElastiCache).
   K8s'te sadece stateless app → daha basit, daha sağlam.
