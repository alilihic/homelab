# Architecture

## Overview

This homelab is designed to mirror production platform engineering practices at a small scale. Every design decision maps to a real-world concern.

## Design Principles

### 1. GitOps First
All cluster state is defined in Git. ArgoCD continuously reconciles the cluster against this repository. No manual `kubectl apply` commands in production — changes go through Git.

**Why:** This mirrors how teams like n8n Cloud operate at scale. Drift detection, auditability, and rollback come for free.

### 2. Least Privilege RBAC
Three tiers of access: viewer (read-only), developer (apps namespace only), admin (break-glass). Service accounts have minimum permissions required.

**Why:** Security-first posture. Mirrors ISO 27001 controls and Zero Trust architecture principles.

### 3. Observability by Default
Every workload exposes Prometheus metrics. Grafana dashboards are defined as code in ConfigMaps. Alertmanager routes alerts.

**Why:** You can't operate what you can't observe. MTTD reduction starts here.

### 4. Persistent Storage with DR
Longhorn provides distributed block storage for stateful workloads. Velero takes daily backups with tested restore procedures.

**Why:** Data durability and disaster recovery are non-negotiable in production. RTO/RPO are defined and tested.

### 5. Automated TLS
cert-manager handles certificate issuance and renewal automatically. No manual certificate management.

**Why:** Eliminates a common operational failure mode — expired certificates.

## Network Architecture

```
192.168.31.0/24 (home network)
        │
        │ 192.168.31.124
        ▼
  Ubuntu Desktop
  ┌─────────────────┐
  │   k3s cluster   │
  │                 │
  │  10.42.0.0/16   │  ← Pod CIDR
  │  10.43.0.0/16   │  ← Service CIDR
  └─────────────────┘
```

## Storage Architecture

```
Application Pod
      │
      │ PVC (PersistentVolumeClaim)
      ▼
  Longhorn PV
      │
      │ Longhorn volume (ext4)
      ▼
  Node local disk
  /var/lib/longhorn/
      │
      │ Velero snapshot
      ▼
  Backup storage
  (S3-compatible)
```

## Deployment Flow (GitOps)

```
Developer
    │
    │ git push
    ▼
GitHub Repository
    │
    │ ArgoCD polls every 3 minutes
    ▼
ArgoCD detects drift
    │
    │ Auto-sync enabled
    ▼
kubectl apply (by ArgoCD)
    │
    ▼
Cluster state updated
    │
    │ Prometheus scrapes metrics
    ▼
Grafana dashboard updated
```

## Namespace Isolation

```
cluster
├── ingress-nginx      # ingress controller only
├── cert-manager       # TLS automation only
├── monitoring         # observability stack
├── argocd             # GitOps controller
├── longhorn-system    # storage controller
├── velero             # backup controller
└── apps               # user workloads (isolated)
    ├── uptime-kuma
    └── gitea
```

NetworkPolicy blocks cross-namespace traffic except from ingress-nginx and monitoring namespaces.
