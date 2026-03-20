# 📋 Helm Chart Collection

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Helm](https://img.shields.io/badge/Helm-%3E%3D3.12-0F1689)](https://helm.sh/)
[![Kubernetes](https://img.shields.io/badge/K8s-%3E%3D1.27-326CE5)](https://kubernetes.io/)
[![Charts](https://img.shields.io/badge/Charts-5-28a745)](./charts/)

**Production-ready Helm charts for common Kubernetes deployment patterns.** Every chart enforces Pod Security Standards, includes resource management, health probes, autoscaling, and observability — out of the box.

---

## Why These Charts?

Writing Kubernetes manifests from scratch for every service means repeating the same security contexts, probe configurations, resource limits, and scaling policies. These charts encode **production patterns** so every deployment starts secure:

```mermaid
graph LR
    subgraph "Without Helm Charts"
        A["Raw YAML"] --> B["Copy-paste manifests"]
        B --> C["Forgot securityContext"]
        C --> D["No PDB = downtime"]
        D --> E["No NetworkPolicy = open"]
    end

    subgraph "With Helm Charts"
        F["helm install<br/>my-api ./microservice<br/>-f values.yaml"] --> G["Security ✅<br/>HPA ✅<br/>PDB ✅<br/>NetworkPolicy ✅<br/>Probes ✅<br/>Monitoring ✅"]
    end

    style F fill:#0F1689,color:#fff
    style G fill:#28a745,color:#fff
```

---

## 📦 Charts

| Chart | Pattern | Use Case | Version |
|-------|---------|----------|---------|
| [microservice](#microservice) | Deployment + Service + Ingress + HPA + PDB + NetworkPolicy | REST APIs, gRPC services | 1.0.0 |
| [web-app](#web-app) | Deployment + Ingress + TLS + optional Redis sidecar | Web frontends, SSR apps | 1.0.0 |
| [cronjob](#cronjob) | CronJob with configurable schedule and monitoring | Batch jobs, data processing | 1.0.0 |
| [worker](#worker) | Deployment + HPA + PDB (no Service/Ingress) | Queue consumers, background processors | 1.0.0 |
| [stateful-app](#stateful-app) | StatefulSet + Headless Service + PVC + PDB | Databases, caches, message brokers | 1.0.0 |

---

## 🏗️ Architecture Overview

```mermaid
graph TB
    subgraph "Ingress Layer"
        ING["Ingress Controller<br/>(nginx/traefik)"]
    end

    subgraph "Stateless Workloads"
        MS["microservice<br/>Deployment + HPA"]
        WA["web-app<br/>Deployment + HPA"]
        WK["worker<br/>Deployment + HPA"]
    end

    subgraph "Scheduled Jobs"
        CJ["cronjob<br/>CronJob"]
    end

    subgraph "Stateful Workloads"
        SA["stateful-app<br/>StatefulSet + PVC"]
    end

    ING -->|"HTTP/HTTPS"| MS & WA
    MS & WA & WK --> SA

    style ING fill:#326CE5,color:#fff
    style MS fill:#0F1689,color:#fff
    style WA fill:#0F1689,color:#fff
    style WK fill:#0F1689,color:#fff
    style CJ fill:#6f42c1,color:#fff
    style SA fill:#e3342f,color:#fff
```

### What Each Chart Deploys

```mermaid
graph TD
    subgraph "microservice chart"
        M_DEP["Deployment"]
        M_SVC["Service"]
        M_ING["Ingress"]
        M_HPA["HPA"]
        M_PDB["PDB"]
        M_NP["NetworkPolicy"]
        M_SM["ServiceMonitor"]
        M_SA["ServiceAccount"]
    end

    subgraph "web-app chart"
        W_DEP["Deployment"]
        W_SVC["Service"]
        W_ING["Ingress + TLS"]
        W_HPA["HPA"]
        W_PDB["PDB"]
    end

    subgraph "worker chart"
        WK_DEP["Deployment"]
        WK_HPA["HPA"]
        WK_PDB["PDB"]
    end

    subgraph "cronjob chart"
        CJ_JOB["CronJob"]
    end

    subgraph "stateful-app chart"
        S_SS["StatefulSet"]
        S_SVC["ClusterIP Service"]
        S_HS["Headless Service"]
        S_PDB["PDB"]
    end

    style M_DEP fill:#326CE5,color:#fff
    style M_NP fill:#e3342f,color:#fff
    style M_SM fill:#e6522c,color:#fff
    style S_SS fill:#e3342f,color:#fff
```

---

## 🚀 Quick Start

### Install from Local Directory

```bash
# Clone the repository
git clone https://github.com/sanjaysundarmurthy/helm-charts.git
cd helm-charts

# Install a microservice
helm install my-api ./charts/microservice \
  --set image.repository=myregistry/myapi \
  --set image.tag=v1.0.0 \
  --namespace my-namespace \
  --create-namespace

# Install with custom values file
helm install my-api ./charts/microservice -f my-values.yaml

# Dry-run to preview resources
helm install my-api ./charts/microservice --dry-run --debug
```

### Install from Helm Repository

```bash
# Add the chart repository
helm repo add devops-charts https://sanjaysundarmurthy.github.io/helm-charts
helm repo update

# Install
helm install my-api devops-charts/microservice \
  --set image.repository=myregistry/myapi \
  --set image.tag=v1.0.0
```

---

## 📋 Chart Details

### microservice

**Pattern:** Deployment + Service + Ingress + HPA + PDB + NetworkPolicy + ServiceMonitor

**Use for:** REST APIs, gRPC services, stateless microservices

```bash
helm install user-api ./charts/microservice \
  --set image.repository=myregistry/user-api \
  --set image.tag=v2.1.0 \
  --set replicaCount=3 \
  --set ingress.enabled=true \
  --set ingress.hosts[0].host=api.example.com \
  --set ingress.hosts[0].paths[0].path=/users
```

**Key values:**

| Value | Default | Description |
|-------|---------|-------------|
| `replicaCount` | 2 | Initial replica count |
| `image.repository` | `nginx` | Container image |
| `image.tag` | `""` | Image tag (defaults to chart appVersion) |
| `service.type` | `ClusterIP` | Service type |
| `service.port` | 80 | Service port |
| `ingress.enabled` | false | Enable Ingress |
| `autoscaling.enabled` | true | Enable HPA |
| `autoscaling.minReplicas` | 2 | Min replicas |
| `autoscaling.maxReplicas` | 10 | Max replicas |
| `autoscaling.targetCPU` | 70 | CPU target % |
| `pdb.enabled` | true | Enable PDB |
| `pdb.minAvailable` | 1 | Min available pods |
| `networkPolicy.enabled` | true | Enable NetworkPolicy |
| `serviceMonitor.enabled` | false | Enable Prometheus ServiceMonitor |

**Resources deployed:**
- Deployment with rolling update strategy
- ClusterIP Service
- Ingress with TLS support
- HorizontalPodAutoscaler (CPU + memory)
- PodDisruptionBudget
- NetworkPolicy (allow from same namespace)
- ServiceMonitor (Prometheus)
- ServiceAccount
- Helm test (connection test pod)

---

### web-app

**Pattern:** Deployment + Service + Ingress + TLS + HPA + PDB + optional Redis sidecar

**Use for:** Web frontends, SSR apps, Next.js/React/Vue deployments

```bash
helm install my-app ./charts/web-app \
  --set image.repository=myregistry/frontend \
  --set image.tag=v3.0.0 \
  --set ingress.enabled=true \
  --set ingress.hosts[0].host=app.example.com \
  --set redis.enabled=true
```

**Key values:**

| Value | Default | Description |
|-------|---------|-------------|
| `replicaCount` | 2 | Initial replica count |
| `service.port` | 80 | Service port |
| `ingress.enabled` | true | Enable Ingress |
| `ingress.tls` | `[]` | TLS configuration |
| `redis.enabled` | false | Add Redis sidecar for session caching |
| `autoscaling.enabled` | true | Enable HPA |

---

### cronjob

**Pattern:** CronJob with configurable schedule, backoff, and monitoring

**Use for:** Scheduled tasks, data exports, cleanup jobs, report generation

```bash
helm install nightly-backup ./charts/cronjob \
  --set image.repository=myregistry/backup-tool \
  --set image.tag=v1.0.0 \
  --set schedule="0 2 * * *" \
  --set command='["/bin/sh", "-c", "backup.sh"]'
```

**Key values:**

| Value | Default | Description |
|-------|---------|-------------|
| `schedule` | `"0 * * * *"` | Cron schedule expression |
| `concurrencyPolicy` | `Forbid` | Allow, Forbid, Replace |
| `successfulJobsHistoryLimit` | 3 | Completed jobs to keep |
| `failedJobsHistoryLimit` | 1 | Failed jobs to keep |
| `backoffLimit` | 3 | Retries before marking failed |
| `activeDeadlineSeconds` | 3600 | Max job duration |

---

### worker

**Pattern:** Deployment + HPA + PDB (no Service or Ingress — not externally accessible)

**Use for:** Queue consumers, background processors, event handlers

```bash
helm install order-processor ./charts/worker \
  --set image.repository=myregistry/order-worker \
  --set image.tag=v1.2.0 \
  --set replicaCount=5 \
  --set env.QUEUE_URL=amqp://rabbitmq:5672
```

**Key values:**

| Value | Default | Description |
|-------|---------|-------------|
| `replicaCount` | 2 | Initial replica count |
| `autoscaling.enabled` | true | Enable HPA |
| `autoscaling.minReplicas` | 2 | Min replicas |
| `autoscaling.maxReplicas` | 20 | Max replicas |
| `livenessProbe.exec.command` | `test -f /tmp/healthy` | Exec-based probe |
| `terminationGracePeriodSeconds` | 60 | Graceful shutdown time |

---

### stateful-app

**Pattern:** StatefulSet + Headless Service + ClusterIP Service + PVC + PDB

**Use for:** Databases, caches, message brokers — any workload needing stable identity and persistent storage

```bash
helm install my-cache ./charts/stateful-app \
  --set image.repository=redis \
  --set image.tag=7-alpine \
  --set replicaCount=3 \
  --set persistence.size=10Gi
```

**Key values:**

| Value | Default | Description |
|-------|---------|-------------|
| `replicaCount` | 3 | Number of StatefulSet replicas |
| `persistence.enabled` | true | Enable PVC per replica |
| `persistence.size` | `10Gi` | Volume size per replica |
| `persistence.storageClass` | `""` | StorageClass (empty = default) |
| `service.port` | 6379 | ClusterIP service port |
| `headless.port` | 6379 | Headless service port |
| `pdb.enabled` | true | Enable PDB |
| `pdb.minAvailable` | 2 | Min available pods |

**Resources deployed:**
- StatefulSet with ordered pod management
- ClusterIP Service (for client access)
- Headless Service (for pod-to-pod DNS: `pod-0.svc-headless.ns.svc.cluster.local`)
- PersistentVolumeClaim per replica
- PodDisruptionBudget

---

## 🔒 Security Standards

Every chart enforces Pod Security Standards:

```mermaid
graph TD
    CHART["Helm Chart"] --> SC["securityContext"]
    SC --> A["runAsNonRoot: true"]
    SC --> B["readOnlyRootFilesystem: true"]
    SC --> C["allowPrivilegeEscalation: false"]
    SC --> D["capabilities.drop: ALL"]
    SC --> E["seccompProfile: RuntimeDefault"]

    CHART --> NET["Network Security"]
    NET --> F["NetworkPolicy (microservice)"]
    NET --> G["Service mesh ready"]

    CHART --> RES["Resource Management"]
    RES --> H["requests: cpu + memory"]
    RES --> I["limits: cpu + memory"]
    RES --> J["HPA with CPU/memory targets"]
    RES --> K["PDB for availability"]

    style CHART fill:#0F1689,color:#fff
    style SC fill:#e3342f,color:#fff
    style NET fill:#2496ED,color:#fff
    style RES fill:#28a745,color:#fff
```

| Security Feature | Charts Applied |
|-----------------|---------------|
| `runAsNonRoot: true` | All 5 charts |
| `readOnlyRootFilesystem: true` | All 5 charts |
| `drop: ["ALL"]` capabilities | All 5 charts |
| `allowPrivilegeEscalation: false` | All 5 charts |
| `seccompProfile: RuntimeDefault` | All 5 charts |
| NetworkPolicy | microservice |
| PodDisruptionBudget | microservice, web-app, worker, stateful-app |
| HorizontalPodAutoscaler | microservice, web-app, worker |
| ServiceMonitor (Prometheus) | microservice |
| Helm tests | microservice |

---

## 🏗️ Repository Structure

```
helm-charts/
├── charts/
│   ├── microservice/              # Flagship chart — full production setup
│   │   ├── Chart.yaml
│   │   ├── values.yaml
│   │   └── templates/
│   │       ├── _helpers.tpl       # Template helpers
│   │       ├── deployment.yaml
│   │       ├── service.yaml
│   │       ├── serviceaccount.yaml
│   │       ├── ingress.yaml
│   │       ├── hpa.yaml
│   │       ├── pdb.yaml
│   │       ├── networkpolicy.yaml
│   │       ├── servicemonitor.yaml
│   │       ├── NOTES.txt
│   │       └── tests/
│   │           └── test-connection.yaml
│   ├── web-app/                   # Web frontend pattern
│   │   ├── Chart.yaml
│   │   ├── values.yaml
│   │   └── templates/
│   │       ├── _helpers.tpl
│   │       └── deployment.yaml    # Combined resources
│   ├── cronjob/                   # Scheduled job pattern
│   │   ├── Chart.yaml
│   │   ├── values.yaml
│   │   └── templates/
│   │       ├── _helpers.tpl
│   │       └── cronjob.yaml
│   ├── worker/                    # Background worker pattern
│   │   ├── Chart.yaml
│   │   ├── values.yaml
│   │   └── templates/
│   │       ├── _helpers.tpl
│   │       └── deployment.yaml    # Combined resources
│   └── stateful-app/              # Stateful workload pattern
│       ├── Chart.yaml
│       ├── values.yaml
│       └── templates/
│           ├── _helpers.tpl
│           ├── statefulset.yaml
│           ├── service.yaml       # ClusterIP + Headless
│           └── pdb.yaml
├── .github/workflows/
│   └── ci.yml                     # Lint, template, release
├── LICENSE
└── README.md
```

---

## 🔧 CI/CD Pipeline

The included GitHub Actions workflow:

1. **Lint** — `helm lint` on all charts
2. **Template** — `helm template` to catch rendering errors
3. **Release** — `chart-releaser` publishes to GitHub Pages on main branch

### Testing Locally

```bash
# Lint all charts
for chart in charts/*/; do
  echo "Linting $chart..."
  helm lint "$chart"
done

# Template test (dry-run)
helm template test-release ./charts/microservice --debug

# Install test with Helm test
helm install test ./charts/microservice --namespace test --create-namespace
helm test test --namespace test
```

---

## 📋 Version Compatibility

| Component | Minimum Version |
|-----------|----------------|
| Helm | >= 3.12 |
| Kubernetes | >= 1.27 |
| kubectl | >= 1.27 |

---

## 🤝 Contributing

1. Fork the repository
2. Create your chart in `charts/your-chart/`
3. Include `Chart.yaml`, `values.yaml`, `templates/`, and `_helpers.tpl`
4. Follow security standards (Pod Security Standards, resource limits, probes)
5. Add `NOTES.txt` and test template
6. Run `helm lint` and `helm template`
7. Open a Pull Request

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.

## 🔗 Related Projects

Part of the **DevOps Principal Mastery** toolkit:

| Project | Description |
|---------|-------------|
| [devops-cli](https://github.com/sanjaysundarmurthy/devops-cli) | DevOps Swiss Army Knife CLI tool |
| [terraform-modules](https://github.com/sanjaysundarmurthy/terraform-modules) | Production-ready Azure Terraform module library |
| [docker-compose-templates](https://github.com/sanjaysundarmurthy/docker-compose-templates) | Ready-to-use Docker Compose environments |
