# Wanderlust — End-to-End DevSecOps & GitOps Pipeline

> **Status:** `Reference Deployment Lab (Unverified)` — Upstream-derived MERN + Redis DevSecOps/GitOps deployment lab combining Terraform, Docker Compose, Kubernetes manifests (`kubernetes/`), and Jenkins pipelines (inspected commit `7152da9878`, `2026-02-25`).

An upstream-derived **DevSecOps & GitOps deployment lab** for the **Wanderlust** MERN + Redis travel blog application, combining Terraform EC2 provisioning manifests, Docker Compose, Kubernetes manifests (`kubernetes/`), Jenkins CI/CD pipelines (`Jenkinsfile`, `GitOps/Jenkinsfile`) with Trivy/OWASP/SonarQube stages, ArgoCD GitOps delivery, and Helm-based Prometheus/Grafana monitoring instructions.

> [!IMPORTANT]
> **Lab Setup Notice:** Review and customize all Terraform SSH key pairs, security group CIDR blocks (`allowed_ssh_cidr`), and `.env.docker` credentials locally in an isolated sandbox before running Terraform, Jenkins, or Kubernetes manifests.

---

## Problem Statement

Operating a three-tier web application with caching in Kubernetes requires repeatable CI builds, static analysis and vulnerability scanning (DevSecOps), declarative GitOps synchronization, and cluster observability. This repository serves as a reference implementation lab demonstrating how Jenkins, Trivy, OWASP Dependency-Check, SonarQube, Docker, AWS EKS, ArgoCD, and `kube-prometheus-stack` fit together around a MERN + Redis codebase.

---

## Implemented Features vs. Reference / Unverified Artifacts

| Component | State in Repository | Verification & Ownership Notes |
| --- | --- | --- |
| **Wanderlust MERN + Redis App (`frontend/`, `backend/`, `database/`)** | React 18 + TypeScript + Vite + Tailwind frontend; Node/Express + MongoDB + Redis backend with Jest tests | Upstream app by `krishnaacharyaa` / `LondheShubham153`; tests not executed in this review |
| **CI Pipeline (`Jenkinsfile`)** | Multi-stage Jenkinsfile: Workspace cleanup, Git checkout, Trivy FS scan, OWASP check, SonarQube scan & quality gate, env update scripts, Docker build/push, triggers `Wanderlust-CD` | References `@Library('Shared')`, upstream `LondheShubham153/Wanderlust-Mega-Project.git`, and `trainwithshubham` Docker Hub |
| **CD / GitOps Pipeline (`GitOps/Jenkinsfile`)** | Updates image tags in `kubernetes/backend.yaml` & `kubernetes/frontend.yaml` via `sed`, commits, pushes to GitHub, and sends HTML email alerts | References `@Library('Shared')`, `LondheShubham153/Wanderlust-Mega-Project.git`, and `trainwithshubham@gmail.com` |
| **Automation Scripts (`Automations/updatebackendnew.sh`, `updatefrontendnew.sh`)** | Helper scripts invoked during CI to update environment files using EC2 instance metadata | Requires customization for target account/instance IDs |
| **Kubernetes Manifests (`kubernetes/`)** | Namespace (`wanderlust`), `mongo`, `redis`, `backend` (NodePort `31100`), `frontend` (NodePort `31000`), PV/PVC, plus `kubernetes/kubeadm.md` & `kubernetes/README.md` | Present; `backend.yaml` & `frontend.yaml` reference `trainwithshubham/wanderlust-*-beta` images |
| **Terraform EC2 Manifests (`terraform/`)** | Provisions an EC2 instance + security group (`22`, `80`, `443` open to `0.0.0.0/0`) and `aws_key_pair` | IaC unverified; contains tracked `terra-key` / `terra-key.pub` and invalid absolute path `file("/terra-key.pub")` |
| **Local Docker Compose (`docker-compose.yml`)** | Runs `mongodb`, `backend` (`31100:8080`), `frontend` (`5173:5173`), and `redis` (`6379`) | Present; depends on `backend/.env.docker` and `frontend/.env.docker` |

---

## Architecture

The following diagram illustrates the DevSecOps CI and GitOps CD workflow described in `Jenkinsfile`, `GitOps/Jenkinsfile`, `kubernetes/`, and the lab runbook.

```mermaid
flowchart LR
  Dev["Developer Commit"] --> Git["GitHub Repository"]
  Git -->|"Webhook / Trigger"| JCI["Jenkins CI (Jenkinsfile + Shared Library)"]
  JCI --> Scan["Trivy FS + OWASP + SonarQube"]
  Scan --> Build["Docker Build & Push (Backend :8080 / Frontend :5173)"]
  Build -->|"Triggers"| JCD["Jenkins CD (GitOps/Jenkinsfile)"]
  JCD -->|"Updates YAML Tags & Pushes"| Git
  Argo["ArgoCD on AWS EKS / Kubeadm"] -->|"Syncs kubernetes/ Manifests"| K8s["Kubernetes Namespace: wanderlust"]
  K8s --> FE["Frontend Service (NodePort :31000)"]
  K8s --> BE["Backend Service (NodePort :31100)"]
  BE --> Mongo["MongoDB (:27017 + PVC)"]
  BE --> Redis["Redis (:6379)"]
  Mon["Helm: kube-prometheus-stack"] -.->|"Scrapes Cluster Metrics"| K8s
```

---

## Technology Stack

- **Application:** React 18, TypeScript, Vite, TailwindCSS, Node.js, Express, MongoDB, Redis
- **Testing & Linting (App):** Jest, Testing Library, Supertest, ESLint, Prettier
- **Containers & Local Orchestration:** Docker, Docker Compose
- **CI / DevSecOps:** Jenkins (`@Library('Shared')`), Trivy, OWASP Dependency-Check, SonarQube
- **GitOps & Kubernetes:** ArgoCD, Kubernetes (`kubectl`, `eksctl`, `kubeadm`), AWS EKS
- **IaC & Monitoring:** Terraform (`aws_instance`, `aws_security_group`, `aws_key_pair`), Helm (`prometheus-community/kube-prometheus-stack`)

---

## Repository Structure

```text
Wanderlust-End-to-End-DevSecOps-GitOps-Pipeline/
├── Assets/
│   └── DevSecOps+GitOps.gif             # Pipeline architecture animation
├── Automations/
│   ├── updatebackendnew.sh              # CI env update script for backend
│   └── updatefrontendnew.sh             # CI env update script for frontend
├── GitOps/
│   └── Jenkinsfile                      # CD pipeline updating kubernetes/*.yaml
├── backend/                             # Express API, MongoDB models, Redis service, Jest tests
│   ├── Dockerfile
│   ├── .env.sample / .env.docker
│   └── package.json
├── frontend/                            # React + Vite + TS frontend & Jest tests
│   ├── Dockerfile
│   ├── .env.docker
│   └── package.json
├── database/
│   └── Dockerfile
├── kubernetes/
│   ├── assets/                          # Lab deployment screenshots
│   ├── backend.yaml                     # Deployment + NodePort 31100
│   ├── frontend.yaml                    # Deployment + NodePort 31000
│   ├── mongodb.yaml                     # Deployment + ClusterIP 27017
│   ├── redis.yaml                       # Deployment + ClusterIP 6379
│   ├── persistentVolume.yaml
│   ├── persistentVolumeClaim.yaml
│   ├── kubeadm.md
│   └── README.md
├── terraform/
│   ├── ec2.tf                           # Security group + EC2 instance
│   ├── variables.tf                     # Default region us-east-2, t2.large
│   ├── terraform.tf
│   └── ...                              # Key pair variables (inject keys outside Git)
├── Jenkinsfile                          # CI pipeline
├── docker-compose.yml
├── package.json
├── LICENSE                              # MIT License (Copyright (c) 2023 Krishna R Acharya)
└── README.md
```

---

## Installation & Configuration

### Option A — Local Evaluation with Docker Compose (Recommended for Safe Review)

Before running in an isolated local environment, replace any committed `.env.docker` credentials with fresh local test values.

```bash
git clone https://github.com/yashsonawane25/Wanderlust-End-to-End-DevSecOps-GitOps-Pipeline.git
cd Wanderlust-End-to-End-DevSecOps-GitOps-Pipeline

# Review backend/.env.sample and update backend/.env.docker & frontend/.env.docker locally
docker compose up -d --build
```

- Frontend: `http://localhost:5173`
- Backend: `http://localhost:31100`

### Option B — Full EKS / Jenkins / ArgoCD / Helm Lab Runbook (Reference Flow)

If adapting the full cloud DevSecOps & GitOps lab from the upstream guide:

1. **Customize Upstream References First:** Update `Jenkinsfile`, `GitOps/Jenkinsfile`, `Automations/*.sh`, and `kubernetes/*.yaml` to point to **your** fork, **your** Jenkins Shared Library, **your** Docker Hub namespace, and **your** notification email (instead of `LondheShubham153/Wanderlust-Mega-Project` and `trainwithshubham`).
2. **Provision Master & Worker Nodes (EC2 `t2.large`, Ubuntu):** Install Docker (`sudo usermod -aG docker ubuntu`), Java 17 (`openjdk-17-jre`), Jenkins on Master (`:8080`), AWS CLI, `kubectl`, `eksctl`, SonarQube (`sonarqube:lts-community` on `:9000`), and Trivy on Worker.
3. **Create AWS EKS Cluster:**
   ```bash
   eksctl create cluster --name=wanderlust --region=us-east-2 --version=1.30 --without-nodegroup
   eksctl utils associate-iam-oidc-provider --region us-east-2 --cluster wanderlust --approve
   eksctl create nodegroup --cluster=wanderlust --region=us-east-2 --name=wanderlust \
     --node-type=t2.large --nodes=2 --nodes-min=2 --nodes-max=2 --node-volume-size=29
   ```
   *(Note: Align `--region` consistently across cluster creation and cleanup; the original README mixed `us-west-1` and `us-east-2`.)*
4. **Install Jenkins Plugins & Credentials:** Install OWASP Dependency-Check, SonarQube Scanner, Docker, and Pipeline: Stage View; configure Jenkins Shared Library (`Shared`), SonarQube token & webhook, GitHub PAT (`Github-cred`), Docker Hub credentials, and SMTP email credentials.
5. **Configure ArgoCD on EKS:**
   ```bash
   kubectl create namespace argocd
   kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
   ```
   Expose `argocd-server`, log in with the `argocd-initial-admin-secret` password, register your EKS cluster (`argocd cluster add ...`), connect your Git repository, and create an ArgoCD Application targeting `kubernetes/` in namespace `wanderlust` (with **Auto-Create Namespace** enabled).
6. **Install Prometheus & Grafana via Helm:**
   ```bash
   kubectl create namespace prometheus
   helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
   helm install stable prometheus-community/kube-prometheus-stack -n prometheus
   ```
7. **Clean Up Cloud Resources After Lab:**
   ```bash
   eksctl delete cluster --name=wanderlust --region=us-east-2
   ```

---

## Testing & Validation

The underlying application contains unit and integration tests in `backend/tests/` and `frontend/src/__tests__/`. Neither suite nor the Jenkins/Terraform/Kubernetes pipelines were executed during this documentation review.

To validate locally before deploying:

```bash
# Backend lint/format/tests (requires local MongoDB/Redis or test env configuration)
cd backend
npm ci
npm run check
npm test

# Frontend lint, typecheck/build & Jest tests
cd ../frontend
npm ci
npm run lint
npm test
npm run build

# Terraform static validation (do not apply without fixing terra-key and CIDR rules)
cd ../terraform
terraform fmt -check
terraform validate
```

---

## Existing Screenshots & Demos

Verified visual assets tracked in the repository:

- **Pipeline Flow Animation:** `Assets/DevSecOps+GitOps.gif`

![DevSecOps and GitOps Flow](Assets/DevSecOps+GitOps.gif)

- **Kubernetes Lab Screenshots (`kubernetes/assets/`):**
  - `kubernetes/assets/app.png` (deployed application UI)
  - `kubernetes/assets/all-deps.png` (`kubectl get all` output)
  - `kubernetes/assets/nodes.png`, `namespace create.png`, `context wanderlust.png`
  - `kubernetes/assets/get-coredns.png`, `edit-coredns.png`
  - `kubernetes/assets/docker login.png`, `docker backend build.png`, `docker frontend build.png`, `docker images.png`
  - `kubernetes/assets/backend.env.docker.png`, `frontend.env.docker.png`
  - `kubernetes/assets/pv.png`, `pvc.png`, `mongo.png`, `redis.png`, `backend.png`, `frontend.png`

*(Note: The original root `README.md` also links to external `github.com/user-attachments/assets/...` images from the upstream tutorial.)*

---

## Security Considerations

1. **SSH Key & Environment Hygiene:** Generate fresh key pairs outside version control and pass keys via Terraform variables or AWS Systems Manager Session Manager; never commit SSH keys or `.env.docker` credentials to Git.
2. **Least-Privilege Ingress & IAM:** Restrict SSH (`22/tcp`) security group rules to a trusted `/32` CIDR rather than `0.0.0.0/0`, scope Jenkins worker IAM roles strictly to required EKS/ECR/EC2 actions instead of `AdministratorAccess`, and add users to the `docker` group (`usermod -aG docker`) instead of widening socket permissions.
3. **Kubernetes Storage Isolation:** Give Redis its own PersistentVolumeClaim or ephemeral storage in `kubernetes/redis.yaml` rather than sharing `mongo-pvc` with MongoDB.

---

## Troubleshooting

- **`terraform plan` fails on `public_key = file("/terra-key.pub")`:** `terraform/ec2.tf` uses an absolute root path `/terra-key.pub` instead of `${path.module}/terra-key.pub` (and keys should be generated/passed outside Git).
- **Jenkins pipeline fails with `Unknown library 'Shared'`:** Configure the Global Trusted Pipeline Library named `Shared` in Jenkins (`code_checkout`, `trivy_scan`, `owasp_dependency`, `sonarqube_analysis`, `sonarqube_code_quality`, `docker_build`, `docker_push`), or inline standard Jenkins steps.
- **Region mismatch during `eksctl` cleanup:** Confirm whether the cluster was created in `us-east-2` (`terraform/variables.tf` and `eksctl create cluster`) or `us-west-1` (cleanup snippet) before running `eksctl delete cluster`.

---

## Known Limitations

- **Hardcoded Upstream Pipeline Targets:** `Jenkinsfile` and `GitOps/Jenkinsfile` still check out `https://github.com/LondheShubham153/Wanderlust-Mega-Project.git`, push Docker images under `trainwithshubham`, push manifest updates to the upstream repo, and email `trainwithshubham@gmail.com`.
- **External Shared Library Dependency:** Both Jenkinsfiles depend on `@Library('Shared') _`, which is not included in this repository.
- **Unpinned Container Images:** `kubernetes/mongodb.yaml` (`image: mongo`) and `kubernetes/redis.yaml` (`image: redis`) use floating default tags, and `kubernetes/backend.yaml` / `frontend.yaml` reference `trainwithshubham/*` images.
- **Overlapping Repository on Account:** A separate fork (`yashsonawane25/wanderlust-CI-CD`) also exists on the same GitHub account.

---

## Future Improvements

- Parameterize `Jenkinsfile`, `GitOps/Jenkinsfile`, and `Automations/*.sh` for `yashsonawane25/Wanderlust-End-to-End-DevSecOps-GitOps-Pipeline` without external Shared Library lock-in.
- Configure external SSH key injection in `terraform/ec2.tf`, restrict SSH ingress CIDR, and add `terraform validate` / `tflint` / `tfsec` checks in CI.
- Give `kubernetes/redis.yaml` a dedicated PVC and pin container image versions.

---

## Original Contributions & Upstream Attribution / License

- **Upstream Authors & Repositories:**
  - Application & MIT License: [`krishnaacharyaa/wanderlust`](https://github.com/krishnaacharyaa/wanderlust) (`Copyright (c) 2023 Krishna R Acharya`)
  - DevSecOps/GitOps Pipeline & Shared Library Pattern: [`LondheShubham153/Wanderlust-Mega-Project`](https://github.com/LondheShubham153/Wanderlust-Mega-Project)
  - Deployment Walkthrough, `Assets/DevSecOps+GitOps.gif`, & `kubernetes/` Runbook: [`DevMadhup/Wanderlust-Mega-Project`](https://github.com/DevMadhup/Wanderlust-Mega-Project) / `DevMadhup/wanderlust`
- **Portfolio Additions:** `terraform/` EC2 provisioning configuration (`ec2.tf`, `variables.tf`, `terraform.tf`) and repository curation under `yashsonawane25`.
- **License:** MIT License — see [`LICENSE`](LICENSE).
