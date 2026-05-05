# 🏠 Kubernetes Homelab

Production-grade Kubernetes homelab running on bare-metal Ubuntu Server. Built to mirror real-world platform engineering practices — GitOps delivery, full observability, distributed storage, disaster recovery, and security-first RBAC.

---

## Architecture

```
                          ┌─────────────────────────────────────────────┐
                          │              k3s Cluster                     │
                          │           192.168.31.124                     │
                          │                                              │
  HTTP/HTTPS              │  ┌──────────────────────────────────────┐   │
  ──────────►  nginx      │  │           Namespaces                 │   │
             Ingress  ────┼──►                                      │   │
             Controller   │  │  monitoring/     argocd/             │   │
                          │  │  Prometheus      GitOps CD           │   │
             cert-manager │  │  Grafana         (pull-based)        │   │
             (TLS)        │  │  Alertmanager                        │   │
                          │  │                                      │   │
                          │  │  longhorn/       velero/             │   │
                          │  │  Distributed     Cluster Backups     │   │
                          │  │  Block Storage   DR & Restore        │   │
                          │  │                                      │   │
                          │  │  apps/           ingress-nginx/      │   │
                          │  │  Uptime Kuma     nginx controller    │   │
                          │  │  Gitea           cert-manager        │   │
                          │  └──────────────────────────────────────┘   │
                          │                                              │
                          │  RBAC: namespace isolation, least-privilege  │
                          │  HPA: CPU/memory based autoscaling           │
                          └─────────────────────────────────────────────┘
                                          │
                                    Longhorn PVCs
                                   (persistent storage)
                                          │
                                    Velero Backups
                                   (S3-compatible)
```

---

## Stack

| Component | Purpose | Namespace |
|---|---|---|
| k3s | Lightweight Kubernetes | cluster-wide |
| nginx Ingress | Ingress controller + routing | ingress-nginx |
| cert-manager | Automated TLS certificates | cert-manager |
| Prometheus | Metrics collection | monitoring |
| Grafana | Dashboards and visualisation | monitoring |
| Alertmanager | Alert routing and notifications | monitoring |
| ArgoCD | GitOps continuous delivery | argocd |
| Longhorn | Distributed block storage | longhorn-system |
| Velero | Cluster backup and DR | velero |
| Uptime Kuma | Service availability monitoring | apps |
| Gitea | Self-hosted Git server | apps |

---

## Hardware

| Spec | Detail |
|---|---|
| Machine | Laptop — Acer Aspire |
| CPU | 16 cores |
| RAM | 16GB |
| Storage | 130GB (Ubuntu partition) |
| OS | Ubuntu Desktop 22.04 LTS |
| Kubernetes | k3s v1.x |
| Network | WiFi — 192.168.31.0/24 |

---

## Quick Start

### Prerequisites
- Ubuntu 22.04 LTS
- 8GB+ RAM
- 4+ CPU cores
- curl, git installed

### 1. Install k3s
```bash
curl -sfL https://get.k3s.io | sh -
mkdir -p ~/.kube
sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
sudo chown $USER:$USER ~/.kube/config
chmod 600 ~/.kube/config
```

### 2. Install Helm
```bash
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
```

### 3. Deploy the stack
```bash
# Monitoring
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
kubectl create namespace monitoring
helm install monitoring prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --set grafana.adminPassword=admin123 \
  --set prometheus.prometheusSpec.retention=7d

# Ingress
kubectl apply -f infrastructure/ingress/

# cert-manager
kubectl apply -f infrastructure/cert-manager/

# Longhorn
kubectl apply -f infrastructure/longhorn/

# ArgoCD
kubectl apply -f gitops/argocd/

# Velero
kubectl apply -f infrastructure/velero/

# RBAC
kubectl apply -f rbac/

# Apps
kubectl apply -f apps/
```

---

## GitOps Workflow

All application deployments are managed via ArgoCD. No manual `kubectl apply` in production.

```
Git Push → ArgoCD detects drift → Syncs cluster state → Deployment
```

ArgoCD watches this repository and automatically applies any changes to the cluster.

---

## Monitoring

Access Grafana:
```bash
kubectl port-forward -n monitoring svc/monitoring-grafana 3000:80
```
Open: http://localhost:3000 (admin/admin123)

Pre-configured dashboards:
- Kubernetes cluster overview
- Node metrics (CPU, memory, disk, network)
- Pod resource usage
- Persistent volume usage
- Ingress request rates
- SLO/SLI error budget tracking

---

## Backup & DR

Velero takes daily cluster backups including persistent volumes.

```bash
# Manual backup
velero backup create manual-backup --include-namespaces=apps,monitoring

# List backups
velero backup get

# Restore
velero restore create --from-backup manual-backup
```

---

## RBAC

Three roles defined across namespaces:

| Role | Permissions | Use case |
|---|---|---|
| `viewer` | read-only | Monitoring access |
| `developer` | deploy to apps namespace | Application deployments |
| `admin` | full cluster access | Platform operations |

---

## Lessons Learned

See [docs/lessons-learned.md](docs/lessons-learned.md) for real issues encountered and how they were resolved.

---

## Repository Structure

```
kubernetes-homelab/
├── README.md
├── infrastructure/
│   ├── ingress/          # nginx ingress controller
│   ├── cert-manager/     # TLS certificate management
│   ├── longhorn/         # distributed block storage
│   └── velero/           # backup and DR
├── gitops/
│   └── argocd/           # ArgoCD install + app definitions
├── monitoring/
│   ├── prometheus/       # custom scrape configs
│   └── grafana/          # dashboard definitions
├── rbac/                 # roles, rolebindings, service accounts
├── apps/
│   ├── uptime-kuma/      # availability monitoring
│   └── gitea/            # self-hosted git
└── docs/
    ├── architecture.md
    ├── installation.md
    └── lessons-learned.md
```

---

## Author

**Ali Lihic** — Senior Cloud Platform Engineer  
[alilihic.com](https://alilihic.com) · [LinkedIn](https://www.linkedin.com/in/ali-lihic/) · [GitHub](https://github.com/alilihic)
