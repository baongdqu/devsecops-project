# 🌐 Enterprise DevSecOps & Multi-Environment GitOps Platform

Dự án nền tảng quản trị và vận hành toàn diện: **CI/CD Tự Động Hóa (DevSecOps Shift-Left), Quản Lý Hạ Tầng Đám Mây (IaC), GitOps Đa Môi Trường với ArgoCD App-of-Apps & Sealed Secrets, Giám Sát Observability Tối Ưu Tài Nguyên và AIOps RCA với Google Gemini (`gemini-2.5-flash`).**

---

## 📂 Cấu Trúc Hệ Thống (Git Submodules Architecture)

Dự án được phân chia theo kiến trúc chuẩn doanh nghiệp (Enterprise Separation of Concerns). Repository cha dùng Git Submodules để quản lý 2 repository thành phần của đồ án lớn (`app-repo`, `infra-repo`) cùng 3 repository bài thực hành NT548:

| Repository | Loại | Mô tả | Liên kết GitHub |
| :--- | :---: | :--- | :--- |
| **`app-repo`** | Submodule | Mã nguồn ứng dụng Web 3-Tier (**Next.js** standalone Frontend, **NestJS** REST API), Dockerfile multi-stage và GitHub Actions CI/DevSecOps (Unit Test, Gitleaks, SonarQube, Trivy Config & Image Scan, Build & Push GHCR). | [baongdqu/app-repo](https://github.com/baongdqu/app-repo) |
| **`infra-repo`** | Submodule | Repository GitOps trung tâm: Terraform IaC (Azure AKS + bootstrap ArgoCD), Kustomize Overlays (`dev`/`production`), Bitnami Sealed Secrets, ArgoCD App-of-Apps, Observability Stack (`kube-prometheus-stack` + Loki `SingleBinary` + Promtail) và AIOps Bot. | [baongdqu/infra-repo](https://github.com/baongdqu/infra-repo) |
| **`lab1-repo`** | Submodule | Hạ tầng AWS VPC hai lớp được triển khai bằng Terraform (5 module) và CloudFormation (5 nested stack): VPC, public/private subnet, Internet Gateway, NAT Gateway, route tables, Security Groups và EC2 Amazon Linux 2023. Có hướng dẫn triển khai, test case, dọn dẹp và xử lý sự cố. | [baongdqu/lab1-repo](https://github.com/baongdqu/lab1-repo) · [README](https://github.com/baongdqu/lab1-repo/blob/main/README.md) |
| **`lab2-repo`** | Submodule | Terraform nâng cao với remote state/bootstrap, GitHub Actions (Checkov), CloudFormation + CodePipeline/CodeBuild, và CI/CD Jenkins/SonarQube/Trivy cho ứng dụng microservices FastAPI. | [baongdqu/lab2-repo](https://github.com/baongdqu/lab2-repo) · [README](https://github.com/baongdqu/lab2-repo/blob/main/README.md) |
| **`lab3-repo`** | Submodule | Giám sát microservices trên Kubernetes: Prometheus, Grafana và Alertmanager theo `kube-prometheus-stack`; ServiceMonitor, PrometheusRule, dashboard tự xây; cert-manager và Cilium Ingress TLS; gửi cảnh báo thật qua Slack/email. Có cấu hình, minh chứng và báo cáo. | [baongdqu/lab3-repo](https://github.com/baongdqu/lab3-repo) · [README](https://github.com/baongdqu/lab3-repo/blob/main/README.md) · [Báo cáo Lab 03](docs/NT548-Lab03-BaoCao.docx) |
| **`docs/`** | Folder | Chứa tài liệu kế hoạch đồ án chuẩn hóa ([`project_plan.md`](docs/project_plan.md)), phân công nhóm 4 người ([`team_division.md`](docs/team_division.md)), bản tóm tắt ([`project_summary.txt`](docs/project_summary.txt)) và file đăng ký môn học (`NT548.R11_DangKyDoAn.xlsx`). | — |

---

## 🔄 Luồng Tự Động Hóa Khép Kín (End-to-End Pipeline)

```mermaid
flowchart TD
    DEV([👨‍💻 Developer]) -->|Push main / Tag Release| APPREPO["🐙 GitHub Repo 1: app-repo\n(Next.js + NestJS)"]
    APPREPO -->|Trigger CI| ACTIONS["⚙️ GitHub Actions CI\n- Lint & Unit Tests\n- Gitleaks Secret Scan\n- SonarQube SAST\n- Trivy Config & Image Scan\n- Docker Build & Push GHCR"]
    ACTIONS -->|Push Image| GHCR["📦 GitHub Packages (GHCR)"]
    ACTIONS -->|Push main -> Update dev\nTag/Dispatch -> Promote prod| GITOPSREPO["🐙 GitHub Repo 2: infra-repo\n(Kustomize + Sealed Secrets + App-of-Apps)"]
    GITOPSREPO -->|Auto Sync / Self-Heal| ARGOCD["🚀 ArgoCD App-of-Apps"]
    ARGOCD -->|Zero-Downtime Rollout| K8S["☸️ Azure AKS Cluster (2x D2s_v3)\n- Dev & Production Namespaces\n- Add-ons (Ingress, Cert-Manager, Sealed Secrets)"]
    GHCR -->|Pull Image| K8S
    K8S --> INGRESS["🌐 NGINX Ingress + Cert-Manager\n(/ -> Frontend, /api -> Backend)"]
    INGRESS --> USER([🌍 Client / Browser])
    K8S --> PROM["📊 Prometheus (/metrics)"]
    K8S --> LOKI["📋 Loki SingleBinary (Logs)"]
    PROM --> GRAFANA["📈 Grafana Dashboards"]
    LOKI --> GRAFANA
    PROM --> ALERT["🚨 Alertmanager"]
    ALERT --> AIOPS["🤖 AIOps Bot (Loki + K8s Events + Gemini 2.5 Flash)"]
    AIOPS --> CHAT["💬 Telegram / Discord"]
```

---

## 🚀 Hướng Dẫn Clone Toàn Bộ Dự Án (Bao gồm Submodules)

```bash
git clone --recurse-submodules https://github.com/baongdqu/devsecops-project.git
```

Nếu đã clone repo mà chưa tải nội dung 5 thư mục submodule:

```bash
git submodule update --init --recursive
```
