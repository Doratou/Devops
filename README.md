<div align="center">

# 🚀 Doratou DevOps

**GitOps-driven, Zero-Trust Kubernetes infrastructure for the Doratou platform**

K3s · Cilium (eBPF & Gateway API) · Helm · Argo CD · Sealed Secrets · Ansible · GitHub Actions

[![K3s](https://img.shields.io/badge/K3s-Kubernetes-FFC61C?logo=k3s&logoColor=black)](https://k3s.io/)
[![Cilium](https://img.shields.io/badge/Cilium-eBPF%20%7C%20Gateway%20API%20%7C%20WireGuard-F8C517?logo=cilium&logoColor=black)](https://cilium.io/)
[![Helm](https://img.shields.io/badge/Helm-Package%20Manager-0F1689?logo=helm&logoColor=white)](https://helm.sh/)
[![Argo CD](https://img.shields.io/badge/Argo%20CD-GitOps-EF7B4D?logo=argo&logoColor=white)](https://argo-cd.readthedocs.io/)
[![Ansible](https://img.shields.io/badge/Ansible-IaC%20Automation-EE0000?logo=ansible&logoColor=white)](https://www.ansible.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-4169E1?logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Redis](https://img.shields.io/badge/Redis-Cache-DC382D?logo=redis&logoColor=white)](https://redis.io/)
[![RabbitMQ](https://img.shields.io/badge/RabbitMQ-Message%20Broker-FF6600?logo=rabbitmq&logoColor=white)](https://www.rabbitmq.com/)
[![RustFS](https://img.shields.io/badge/RustFS-S3%20Object%20Storage-000000?logo=rust&logoColor=white)](https://rustfs.com/)
[![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-CI%2FCD-2088FF?logo=githubactions&logoColor=white)](https://github.com/features/actions)
[![Trivy](https://img.shields.io/badge/Trivy-IaC%20Scan-1904DA?logo=trivy&logoColor=white)](https://trivy.dev/)
[![Gitleaks](https://img.shields.io/badge/Gitleaks-Secret%20Scan-blueviolet)](https://github.com/gitleaks/gitleaks)
[![SonarQube](https://img.shields.io/badge/SonarQube-Code%20Quality-4E9BCD?logo=sonarqube&logoColor=white)](https://www.sonarsource.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

</div>

---

## 📑 Table of Contents

- [🚀 Doratou DevOps](#-doratou-devops)
  - [📑 Table of Contents](#-table-of-contents)
  - [🔭 Overview](#-overview)
    - [✨ Key Highlights](#-key-highlights)
  - [🏗️ Architecture](#️-architecture)
    - [Full Infrastructure \& Delivery Architecture](#full-infrastructure--delivery-architecture)
    - [Argo CD Sync \& Migration Order](#argo-cd-sync--migration-order)
  - [📂 Repository Structure](#-repository-structure)
  - [🧰 Technology Stack](#-technology-stack)
  - [⎈ Helm Chart (`helm/app`)](#-helm-chart-helmapp)
  - [🌐 Networking \& Zero-Trust Security (Cilium)](#-networking--zero-trust-security-cilium)
    - [Gateway API Routing](#gateway-api-routing)
    - [CiliumNetworkPolicies (L3/L4 \& L7)](#ciliumnetworkpolicies-l3l4--l7)
  - [🗄️ Database Migration Job](#️-database-migration-job)
  - [🔐 Secrets Management](#-secrets-management)
  - [🔄 GitOps with Argo CD](#-gitops-with-argo-cd)
  - [🤖 Ansible Automation](#-ansible-automation)
  - [✅ CI \& Security Quality Gates](#-ci--security-quality-gates)
  - [🚦 Getting Started](#-getting-started)
    - [Prerequisites](#prerequisites)
    - [1. Clone the repository](#1-clone-the-repository)
    - [2. Provision the cluster (Ansible)](#2-provision-the-cluster-ansible)
    - [3. Deploy the application](#3-deploy-the-application)
  - [🧾 Useful Commands](#-useful-commands)
  - [🗺️ Project Status \& Roadmap](#️-project-status--roadmap)
    - [Completed (`v0.2.0`)](#completed-v020)
    - [Upcoming](#upcoming)
  - [📄 License](#-license)

---

## 🔭 Overview

This repository is the **single source of truth for provisioning, securing, and operating the Doratou platform**.
It automates bare-metal/VM setup with **Ansible**, powers cluster networking and security with **Cilium eBPF**, packages the full application stack with **Helm**, and delivers every change declaratively through **Argo CD** (GitOps).

| Responsibility | Location |
| -------------- | -------- |
| Application packaging (Web, API, Docs, Workers, DBs, Gateways, Policies) | `helm/app/` |
| GitOps Application manifests (Argo CD) | `gitops/` |
| Server provisioning, K3s, Cilium & bootstrap automation | `ansible/` |
| CI quality, schema, security & KinD install pipelines | `.github/workflows/` |
| Secret-leak detection rules | `.gitleaks.toml` |
| Static analysis & quality gate config | `sonar-project.properties` |

### ✨ Key Highlights

- ⚡ **eBPF-native networking (Cilium)** – replaces Flannel, `kube-proxy`, and `ingress-nginx` with Cilium eBPF, **Gateway API**, **WireGuard** transparent encryption, and **Hubble** flow observability.
- 🛡️ **Zero-Trust L3/L4/L7 isolation** – `CiliumNetworkPolicy` locks down PostgreSQL, Redis, and RabbitMQ by pod identity and enforces L7 HTTP method/path filtering on RustFS at Envoy.
- 📦 **Unified Helm chart** – deploys frontend, backend (HA, 2 replicas), API docs, email/SMS async workers, DB UI, PostgreSQL, Redis, RabbitMQ, RustFS, and automated jobs.
- 🔐 **GitOps-safe secrets** – encrypted `SealedSecret` manifests in `values-sealed.yaml`; zero plaintext credentials in Git.
- 🔄 **Self-healing GitOps delivery** – Argo CD reconciles cluster state continuously with ordered pre-rollout schema migrations.
- ✅ **Multi-stage CI gates** – Gitleaks, Helm lint, strict Kubeconform schema checks, Trivy IaC scanning, SonarQube, ansible-lint, and full KinD chart installation tests.

---

## 🏗️ Architecture

### Full Infrastructure & Delivery Architecture

```mermaid
flowchart TB
    %% ==================== SOURCE & CI ====================
    subgraph DEV_CI["🧑‍💻 Development, Registries & CI Quality Gates"]
        direction LR
        DEV(["Developer"])
        APP_REPOS["App Repos<br/>(Frontend · Backend · Workers · Docs)"]
        OPS_REPO["DevOps Repo<br/>(Helm · GitOps · Ansible)"]
        GHCR[("GHCR<br/>Container Registry")]

        subgraph GHA["GitHub Actions CI"]
            direction TB
            CI_SEC["Gitleaks · SonarQube · Trivy IaC"]
            CI_HELM["Helm Lint · Kubeconform · KinD ct install"]
            CI_ANS["Ansible Syntax · ansible-lint · K3s Test"]
        end

        DEV -->|"push code"| APP_REPOS
        DEV -->|"push infra/charts"| OPS_REPO
        APP_REPOS -->|"build & publish"| GHCR
        OPS_REPO --> GHA
    end

    %% ==================== PROVISIONING ====================
    ANSIBLE["🤖 Ansible Provisioning<br/>common · xray · k3s · helm_cli · cilium · headlamp · sealed_secret · helm_bootstrap"]
    OPS_REPO -.->|"provisions host"| ANSIBLE

    %% ==================== K3S CLUSTER ====================
    subgraph CLUSTER["☸️ K3s Cluster (Ubuntu · Cilium eBPF · WireGuard Encryption · No kube-proxy)"]
        direction TB

        %% Platform & Control Plane Tools
        subgraph PLATFORM["🛠️ Platform & Cluster Services"]
            direction LR
            ARGO["Argo CD<br/>(:3001 Independent LB)"]
            SEALED["Sealed Secrets<br/>Controller"]
            HUBBLE["Hubble Relay & UI<br/>(eBPF Flow Observability)"]
            HEADLAMP["Headlamp<br/>(:4001 Cluster UI)"]
            XRAY["Xray HTTP Proxy<br/>(Node :1081)"]
        end

        %% Edge / Cilium Gateway API
        subgraph GATEWAYS["🌐 Cilium Gateway API (Envoy Data Plane)"]
            direction LR
            GW_WEB["Web Gateway (:80)<br/>/ & /doratou-storage"]
            GW_BE["Backend Gateway (:3000)<br/>WS 0s · AI 300s"]
            GW_DOCS["Docs Gateway (:8080)"]
            GW_DBUI["DB UI Gateway (:4000)"]
        end

        %% Application Namespace
        subgraph NS_DORATOU["📦 Namespace: doratou"]
            direction TB

            subgraph WORKLOADS["Application Workloads (ClusterIP)"]
                direction LR
                WEB["Frontend Web<br/>(:80)"]
                BE["Backend API (x2)<br/>(:3000 · Gin · WS)"]
                DOCS["API Docs<br/>(:8080)"]
                DBUI["Adminer DB UI<br/>(:4000)"]
                W_MAIL["Worker: Email"]
                W_SMS["Worker: SMS"]
            end

            subgraph JOBS["Lifecycle & Init Jobs"]
                direction LR
                MIG["Migration Job<br/>(Argo CD Sync Hook)"]
                BPOL["RustFS Bucket Policy Job<br/>(AWS CLI)"]
            end

            subgraph DATA["🔒 Data & Storage Layer (CiliumNetworkPolicy Protected)"]
                direction LR
                PG[("PostgreSQL<br/>(:5432 · L4 Policy)")]
                RD[("Redis<br/>(:6379 · L4 Policy)")]
                RMQ[("RabbitMQ<br/>(:5672 · L4 Policy)")]
                RFS[("RustFS S3<br/>(:9000 · L7 GET/HEAD Policy)")]
            end
        end
    end

    %% ==================== EXTERNAL TRAFFIC ====================
    UPSTREAM(["🌍 Upstream Reverse Proxy<br/>(Subdomain → Port Routing)"])
    EXT_API(["☁️ External APIs<br/>(OAuth · SMTP · AI Providers)"])

    %% Connections: GitOps & Provisioning
    ANSIBLE -->|"bootstraps"| CLUSTER
    OPS_REPO -->|"GitOps watch (SSH :443)"| ARGO
    ARGO -->|"reconciles helm/app"| NS_DORATOU
    ARGO -->|"reconciles"| GATEWAYS
    SEALED -.->|"decrypts values-sealed"| NS_DORATOU
    GHCR -.->|"pull images"| WORKLOADS

    %% Connections: Ingress
    UPSTREAM -->|":80"| GW_WEB
    UPSTREAM -->|":3000"| GW_BE
    UPSTREAM -->|":8080"| GW_DOCS
    UPSTREAM -->|":4000"| GW_DBUI

    GW_WEB -->|"/"| WEB
    GW_WEB -->|"/doratou-storage (L7 GET/HEAD only)"| RFS
    GW_BE -->|"/"| BE
    GW_DOCS -->|"/"| DOCS
    GW_DBUI -->|"/"| DBUI

    %% Connections: Internal Service Mesh
    BE -->|"SQL :5432"| PG
    BE -->|"Cache / WS PubSub :6379"| RD
    BE -->|"Publish :5672"| RMQ
    BE -->|"S3 Read/Write :9000"| RFS
    BE -.->|"outbound via proxy"| XRAY
    XRAY --> EXT_API

    DBUI -->|"SQL :5432"| PG
    MIG -->|"schema migrate :5432"| PG
    BPOL -->|"bucket policy :9000"| RFS

    W_MAIL -->|"consume :5672"| RMQ
    W_SMS -->|"consume :5672"| RMQ
    W_MAIL -.->|"state :6379"| RD
    W_SMS -.->|"state :6379"| RD
```

### Argo CD Sync & Migration Order

Schema migrations are decoupled from application startup and guaranteed to complete before new backend pods roll out.

```mermaid
sequenceDiagram
    autonumber
    participant Git as Git (main)
    participant Argo as Argo CD
    participant Sealed as Sealed Secrets
    participant K8s as Kubernetes API
    participant Job as Migration Job
    participant DB as PostgreSQL

    Git->>Argo: Commit detected on helm/app
    Argo->>K8s: Apply ConfigMaps & SealedSecrets
    Sealed->>K8s: Decrypt into native Secrets
    Argo->>Job: Run Migration Job (Argo CD Sync Hook)
    Job->>DB: Apply schema migrations (:5432)
    DB-->>Job: Schema up to date
    Job-->>Argo: Succeeded ✅
    Argo->>K8s: Clean up completed hook Job
    Argo->>K8s: Roll out Backend, Web, Docs, Workers, Gateways & CNPs
```

---

## 📂 Repository Structure

```text
.
├── .github/
│   ├── ct.yaml                         # Helm chart-testing configuration
│   └── workflows/
│       ├── CI-Ansible.yml              # Ansible lint, syntax & K3s integration test
│       ├── CI-Chart.yml                # Gitleaks, Helm lint, Kubeconform, Trivy, KinD
│       └── CI-SonarQube.yml            # SonarQube PR analysis
├── ansible/
│   ├── inventories/                    # Development & CI inventories
│   ├── roles/
│   │   ├── common/                     # OS packages, sysctl, swap disable
│   │   ├── xray/                       # Optional local Xray HTTP proxy
│   │   ├── k3s/                        # K3s server (Flannel/kube-proxy disabled)
│   │   ├── helm_cli/                   # Helm CLI installation
│   │   ├── cilium/                     # Gateway API CRDs, Cilium eBPF, Hubble, WireGuard
│   │   ├── headlamp/                   # Kubernetes web UI
│   │   ├── sealed_secret/              # Bitnami Sealed Secrets controller
│   │   └── helm_bootstrap/             # Argo CD bootstrap & Doratou App registration
│   └── site.yml                        # Main provisioning playbook
├── gitops/
│   └── doratou.yaml                    # Argo CD Application definition
├── helm/
│   └── app/
│       ├── Chart.yaml                  # Dependencies (Bitnami PostgreSQL & Redis)
│       ├── values.yaml                 # Base defaults (CI-safe, CRDs disabled)
│       ├── values-sealed.yaml          # Production overrides & encrypted SealedSecrets
│       └── templates/
│           ├── gateway/                # Cilium Gateways & HTTPRoutes (80, 3000, 8080, 4000)
│           ├── network-policies/       # CiliumNetworkPolicies (L3/L4 & RustFS L7)
│           └── ...                     # Web, Backend, Docs, DB UI, Workers, RabbitMQ, RustFS, Jobs
├── .gitleaks.toml                      # Secret-scanning rules
├── LICENSE                             # MIT
├── README.md
└── sonar-project.properties            # SonarQube project settings
```

---

## 🧰 Technology Stack

| Category | Tools | Purpose |
| -------- | ----- | ------- |
| **Orchestration** | K3s (Kubernetes) | Lightweight single-node production cluster |
| **Networking & Mesh** | Cilium (eBPF), Gateway API, Envoy, WireGuard, Hubble | CNI, kube-proxy replacement, L7 ingress routing, transparent encryption, network observability |
| **Packaging & GitOps** | Helm, Argo CD | Declarative packaging, continuous reconciliation, self-healing |
| **Provisioning (IaC)** | Ansible | Repeatable OS, K3s, Cilium, and platform bootstrap |
| **Secrets** | Bitnami Sealed Secrets | Asymmetric encryption of secrets safely committed to Git |
| **Data & Messaging** | PostgreSQL, Redis, RabbitMQ, RustFS (S3) | Relational store, caching/WebSocket PubSub, async queues, object storage |
| **Workloads** | Web Frontend, Go Backend API, API Docs, Email/SMS Workers, Adminer | Core Doratou platform services |
| **CI & Security Gates** | GitHub Actions, Gitleaks, Trivy, Kubeconform, KinD, SonarQube, ansible-lint | Automated secret scanning, IaC security, schema validation, and install testing |
| **Cluster UI** | Headlamp, Hubble UI | Cluster resource inspection and live eBPF traffic visualization |

---

## ⎈ Helm Chart (`helm/app`)

A single umbrella chart deploys the entire Doratou stack in the `doratou` namespace:

| Component | Kind | Exposure / Port | Description |
| --------- | ---- | --------------- | ----------- |
| **Frontend (`doratou-web`)** | Deployment | ClusterIP `:80` → Gateway `:80` | User-facing web application |
| **Backend (`doratou-backend`)** | Deployment (x2) | ClusterIP `:3000` → Gateway `:3000` | Go/Gin REST API, WebSockets, AI & OAuth integration |
| **API Docs (`doratou-api-docs`)** | Deployment | ClusterIP `:8080` → Gateway `:8080` | Interactive OpenAPI documentation |
| **DB UI (`doratou-db-ui`)** | Deployment | ClusterIP `:4000` → Gateway `:4000` | Adminer database web interface (toggleable via `gateway.exposeDbUi`) |
| **Workers (`email`, `sms`)** | Deployments | Internal only | Async RabbitMQ queue consumers |
| **Migration Job** | Job (Sync Hook) | Internal only | Runs PostgreSQL migrations before backend rollout |
| **PostgreSQL** | StatefulSet (5 Gi) | ClusterIP `:5432` | Primary relational database (`bitnami/postgresql`) |
| **Redis** | StatefulSet (1 Gi) | ClusterIP `:6379` | Cache, rate limiting, and WebSocket PubSub (`bitnami/redis`) |
| **RabbitMQ** | StatefulSet (2 Gi) | ClusterIP `:5672` / `:15672` | Message broker for email, SMS, and DLQ pipelines |
| **RustFS + Bucket Policy Job** | Deployment (10 Gi) + Job | ClusterIP `:9000` / `:9001` | S3-compatible storage; public bucket served at `/doratou-storage` |
| **Gateways & HTTPRoutes** | Gateway API (`v1`) | Ports `80, 3000, 8080, 4000` | Managed by Cilium Envoy (`gateway.enabled`) |
| **Network Policies** | `CiliumNetworkPolicy` (`v2`) | Kernel / Envoy | Zero-trust L3/L4 and L7 HTTP enforcement (`networkPolicies.enabled`) |

> **CI vs. Production flags:** CRD-dependent resources (`gateway.enabled`, `networkPolicies.enabled`, `sealedSecrets.*.enabled`) default to `false` in `values.yaml` so KinD integration tests run without external CRDs, and are enabled in `values-sealed.yaml` for Argo CD production syncs.

---

## 🌐 Networking & Zero-Trust Security (Cilium)

K3s is configured via `/etc/rancher/k3s/config.yaml` with Flannel, `kube-proxy`, and the legacy network policy controller disabled. **Cilium** takes over the entire networking stack:

- **Full eBPF `kubeProxyReplacement`:** Eliminates `iptables` overhead for service routing.
- **WireGuard Transparent Encryption:** Kernel-level encryption (`cilium_wg0`, `nodeEncryption: true`) ready to automatically encrypt cross-node pod traffic as the cluster scales out.
- **Hubble Relay & UI:** Real-time L3/L4/L7 flow inspection and dropped-packet visibility.

### Gateway API Routing

Because upstream reverse-proxy traffic is routed by port rather than `Host` header, `helm/app/templates/gateway/` defines **4 isolated `Gateway` objects** (sharing the single `cilium-envoy` daemonset) so routes never collide:

| Gateway | Port | Path(s) | Target Service | Timeout Policy |
| ------- | ---- | ------- | -------------- | -------------- |
| `doratou-web-gateway` | `80` | `/doratou-storage`<br/>`/` | `doratou-rustfs:9000`<br/>`doratou-web:80` | Default |
| `doratou-backend-gateway` | `3000` | `/api/v1/ws`<br/>`/` | `doratou-backend:3000`<br/>`doratou-backend:3000` | `0s` (WebSocket)<br/>`300s` (AI requests) |
| `doratou-docs-gateway` | `8080` | `/` | `doratou-api-docs:8080` | Default |
| `doratou-db-ui-gateway` | `4000` | `/` | `doratou-db-ui:4000` | Default |

### CiliumNetworkPolicies (L3/L4 & L7)

Permissive default Bitnami `NetworkPolicy` resources are explicitly disabled (`networkPolicy.enabled: false`), and all stateful services are protected by identity-based `CiliumNetworkPolicy` manifests in `helm/app/templates/network-policies/`:

| Target Service | Policy File | Allowed Sources & Rules |
| -------------- | ----------- | ----------------------- |
| **PostgreSQL (`:5432`)** | `postgresql-cnp.yaml` | `doratou-backend`, `doratou-migration` Job, `doratou-db-ui` |
| **Redis (`:6379`)** | `redis-cnp.yaml` | `doratou-backend`, `worker` pods (`email`, `sms`) |
| **RabbitMQ (`:5672`)** | `rabbitmq-cnp.yaml` | `doratou-backend`, `worker` pods (`email`, `sms`) |
| **RustFS (`:9000`)** | `rustfs-l7-cnp.yaml` | • **External Gateway (`ingress`):** L7 HTTP filter allowing **only `GET` and `HEAD`** under `/doratou-storage/.*` (`PUT`/`POST`/`DELETE` blocked at Envoy with `403 Access denied`)<br/>• **Internal:** Full S3 access for `doratou-backend` and `rustfs-bucket-policy` Job |

---

## 🗄️ Database Migration Job

The schema migration runs independently of backend pod startup:

| Property | Behavior |
| -------- | -------- |
| Trigger | Argo CD **Sync hook** |
| Ordering | Runs **after** ConfigMaps/Secrets exist and **before** the backend Deployment updates |
| Cleanup | Deleted automatically upon successful completion |
| Wait logic | Uses `postgres:15-alpine` init check before running migrations |
| Credentials | `PDB_USER` from backend ConfigMap; password from `app-db-credentials` Secret |

---

## 🔐 Secrets Management

Plaintext secrets are **never stored in Git**. Production credentials are encrypted asymmetrically using **Bitnami Sealed Secrets** and stored in `helm/app/values-sealed.yaml`:

| Kubernetes Secret | Contents | Used By |
| ----------------- | -------- | ------- |
| `app-db-credentials` | `postgres-password`, `postgresql-password`, `redis-password`, `rabbitmq-password` | PostgreSQL, Redis, RabbitMQ, Backend, Migration Job, Workers |
| `doratou-secrets` | JWT & PoW keys, OAuth secrets, SMTP credentials, RustFS S3 access/secret keys, seed passwords | Backend, RustFS, Bucket Policy Job, Workers |

For local/CI deployments without Sealed Secrets, supply both Secrets manually in the target namespace (see `CI-Chart.yml` for the full list of required keys).

---

## 🔄 GitOps with Argo CD

Argo CD continuously reconciles `helm/app` using [`gitops/doratou.yaml`](gitops/doratou.yaml). It is intentionally exposed independently on port `3001` so that changes or outages inside `helm/app` never cut off access to the GitOps control plane.

| Setting | Value |
| ------- | ----- |
| Application name | `doratou` |
| Argo CD namespace | `argocd` (port `3001`) |
| Target namespace | `doratou` (`CreateNamespace=true`) |
| Source | `Doratou/Devops.git` (`main`, path `helm/app`, values: `values.yaml` + `values-sealed.yaml`) |
| Sync policy | Automated, with **Prune** and **Self-Heal** enabled |

---

## 🤖 Ansible Automation

[`ansible/site.yml`](ansible/site.yml) provisions a clean Ubuntu host into a hardened, GitOps-ready K3s cluster. Roles execute in this order:

| Role | Responsibility |
| ---- | -------------- |
| `common` | Updates apt cache, installs base & Kubernetes packages, disables swap, tunes kernel modules and sysctl. |
| `xray` | Optionally installs and configures the local node Xray HTTP proxy (`:1081`) when a local `config.json` is provided. |
| `k3s` | Writes hardened `/etc/rancher/k3s/config.yaml` (`0600`), installs K3s with Flannel/kube-proxy/netpol disabled, configures kubeconfig. |
| `helm_cli` | Installs Helm CLI if not present. |
| `cilium` | Applies Gateway API CRDs (`v1.2.0` experimental) and installs Cilium (`1.17.2`) with eBPF `kubeProxyReplacement`, Gateway API, Hubble Relay/UI, and WireGuard encryption. |
| `headlamp` | Installs Headlamp Kubernetes UI via Helm (`:4001`). |
| `sealed_secret` | Installs the Bitnami Sealed Secrets controller and waits for readiness. |
| `helm_bootstrap` | Installs Argo CD (`:3001`), configures GitHub SSH known hosts (`:443`) & private repo credentials, and applies `gitops/doratou.yaml`. |

Run the playbook:

```bash
cd ansible
ansible-playbook -i inventories/<env>/hosts.ini site.yml
```

---

## ✅ CI & Security Quality Gates

All pull requests and `main` commits are validated via GitHub Actions:

| Workflow | Jobs & Tools | What It Verifies |
| -------- | ------------ | ---------------- |
| [`CI-Chart.yml`](.github/workflows/CI-Chart.yml) | **Gitleaks**, **Helm Lint**, **Kubeconform**, **Trivy (`0.76.1`)**, **Chart Testing (`ct install` on KinD)** | Zero leaked secrets; valid chart syntax; strict K8s 1.30 schema validation (including Gateway & CNP templates); zero `HIGH`/`CRITICAL` IaC misconfigurations; clean end-to-end install on an ephemeral KinD cluster. |
| [`CI-Ansible.yml`](.github/workflows/CI-Ansible.yml) | **Syntax Check**, **ansible-lint**, **K3s Integration Test** | Playbook validity, style/security best practices, and automated bootstrap verification. |
| [`CI-SonarQube.yml`](.github/workflows/CI-SonarQube.yml) | **SonarQube** | Static analysis, maintainability, and security hotspots (e.g., hardened file permissions). |

---

## 🚦 Getting Started

### Prerequisites

- Ubuntu 22.04+ server (kernel 6.8+ recommended for eBPF/WireGuard) or an existing Kubernetes cluster
- `kubectl`, `helm`, and `ansible` installed locally
- Access to `ghcr.io/doratou/*` container images

### 1. Clone the repository

```bash
git clone [https://github.com/Doratou/Devops.git](https://github.com/Doratou/Devops.git)
cd Devops
```

### 2. Provision the cluster (Ansible)

```bash
cd ansible
ansible-playbook -i inventories/dev/hosts.ini site.yml
```

### 3. Deploy the application

- **Via Argo CD (recommended):** Once `helm_bootstrap` finishes, Argo CD automatically syncs `helm/app` with `values.yaml` and `values-sealed.yaml`.
- **Directly with Helm (local / dev testing):**

```bash
helm dependency build ./helm/app
helm upgrade --install doratou ./helm/app \
  --namespace doratou --create-namespace
```

---

## 🧾 Useful Commands

```bash
# Check workloads, Gateways, HTTPRoutes, and CiliumNetworkPolicies
kubectl get pods,gateway,httproute,cnp -n doratou

# Verify Cilium eBPF status, kube-proxy replacement, Hubble, and WireGuard
kubectl exec -n kube-system ds/cilium -- cilium-dbg status

# Watch dropped packets / policy denials in real time with Hubble
kubectl exec -n kube-system ds/cilium -- hubble observe --namespace doratou --verdict DROPPED -f

# Open Hubble UI locally (pair with: ssh -L 12000:127.0.0.1:12000 <user>@<server>)
kubectl port-forward -n kube-system svc/hubble-ui 12000:80

# Validate Helm templates locally with production Gateway & CNP flags enabled
helm lint ./helm/app
helm template doratou ./helm/app --set gateway.enabled=true --set networkPolicies.enabled=true
```

---

## 🗺️ Project Status & Roadmap

### Completed (`v0.2.0`)
- [x] Umbrella Helm chart for Web, Backend API, Docs, Workers, DB UI, PostgreSQL, Redis, RabbitMQ, and RustFS
- [x] GitOps delivery with Argo CD (auto-sync, prune, self-heal, ordered Sync-hook migrations)
- [x] Bitnami Sealed Secrets for encrypted GitOps credential management
- [x] Ansible end-to-end cluster provisioning (`k3s`, `cilium`, `sealed_secret`, `helm_bootstrap`, `headlamp`, `xray`)
- [x] **Cilium eBPF CNI** replacing Flannel & `kube-proxy`, with **Hubble** Relay/UI
- [x] **Kubernetes Gateway API** replacing `ingress-nginx` (4 isolated per-port Gateways with WebSocket & AI timeouts)
- [x] **WireGuard** transparent encryption & **Zero-Trust L3/L4/L7 `CiliumNetworkPolicy`** enforcement
- [x] Automated CI quality gates (Gitleaks, Helm lint, Kubeconform, Trivy IaC, KinD `ct install`, ansible-lint, SonarQube)

### Upcoming
- [ ] **CloudNativePG + PgBouncer + PITR:** Migrate PostgreSQL from Bitnami to CNPG operator (Primary/Standby HA) with WAL archiving and point-in-time recovery on RustFS
- [ ] **KEDA Event-Driven Autoscaling:** Scale `worker-email` and `worker-sms` dynamically based on RabbitMQ queue depth
- [ ] **Argo Rollouts:** Progressive Canary deployments on `doratou-backend-gateway` with automated rollback
- [ ] **Falco (eBPF Runtime Security):** Real-time syscall anomaly and intrusion detection
- [ ] **OpenBao / Vault + External Secrets Operator:** Dynamic short-lived database credentials
- [ ] **Kyverno (Policy-as-Code):** Admission policies enforcing non-root pods, resource limits, and immutable image tags
- [ ] **Velero Backup & DR Drills:** Scheduled cluster manifest and PVC backups to S3 with tested restore drills

---

## 📄 License

Distributed under the **MIT License**. See [`LICENSE`](LICENSE) for details.

---

<div align="center">

**Maintained by [@Doratou](https://github.com/Doratou)**

</div>
