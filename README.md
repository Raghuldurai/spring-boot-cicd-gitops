# 🚀 End-to-End CI/CD Pipeline with AWS EKS & GitOps

A production-grade DevOps pipeline that automates the full lifecycle — from code commit to Kubernetes deployment — using Jenkins, Docker, SonarQube, Argo CD, and AWS EKS.

---

## 📌 Overview

This project implements a GitOps-driven CI/CD pipeline for a Java Spring Boot application. Every code push automatically triggers a build, test, containerization, and deployment to a managed Kubernetes cluster on AWS — with zero manual intervention.

---

## 🏗️ Architecture

```
Developer → GitHub → Jenkins CI/CD → Maven Build → SonarQube Analysis
         → Docker Build & Push → Docker Hub → Update K8s Manifests
         → GitHub (YAML) → Argo CD → AWS EKS Cluster
```

![Pipeline Architecture](assets/architecture.png)

---

## 🛠️ Tech Stack

| Category            | Tool/Service         |
|---------------------|----------------------|
| CI/CD Orchestration | Jenkins              |
| Build Tool          | Maven                |
| Code Quality        | SonarQube            |
| Containerization    | Docker               |
| Container Registry  | Docker Hub           |
| GitOps              | Argo CD              |
| Orchestration       | Kubernetes (AWS EKS) |
| Cloud Provider      | AWS (EC2, EKS)       |

---

## ⚙️ Pipeline Workflow

1. **Code Push** — Developer pushes code to GitHub
2. **Webhook Trigger** — GitHub webhook triggers the Jenkins pipeline
3. **Maven Build** — Jenkins compiles and packages the application (`mvn clean package`)
4. **SonarQube Analysis** — Static code analysis for quality and security
5. **Docker Build & Push** — Jenkins builds a Docker image and pushes it to Docker Hub
6. **Manifest Update** — Jenkins updates the Kubernetes `deployment.yml` with the new image tag
7. **Git Commit & Push** — Updated manifests are pushed back to GitHub
8. **Argo CD Sync** — Argo CD detects changes and automatically deploys to AWS EKS
9. **Live Deployment** — Application runs in EKS pods behind a Load Balancer

---

## 📁 Project Structure

```
java-maven-sonar-argocd-helm-k8s/
│
├── spring-boot-app/                  # Java Spring Boot application source
│   └── src/
└── Jenkinsfile                       # Declarative Jenkins pipeline
├── spring-boot-app-manifests/        # Kubernetes deployment manifests
    ├── deployment.yml
    └── service.yml
                      
```

---

## 🐳 Docker

Images are built and tagged dynamically using the Jenkins build number:

```
<docker-username>/ultimate-cicd:<build-number>
```

---

## ☸️ Kubernetes Manifests

The application is deployed using standard Kubernetes resources:

```yaml
# deployment.yml (excerpt)
spec:
  containers:
    - name: app
      image: <docker-username>/ultimate-cicd:<tag>
```

Argo CD monitors the `spring-boot-app-manifests/` directory and syncs any changes automatically.

---

## 🔁 GitOps with Argo CD

- Continuously monitors the Git repository for manifest changes
- Automatically syncs and deploys updates to EKS
- Enforces desired state — self-heals on drift
- Provides a visual dashboard for deployment status

---

## 🔐 SonarQube Integration

- Runs as part of the Jenkins pipeline after every build
- Performs static analysis for bugs, vulnerabilities, and code smells
- Fails the pipeline if quality gate thresholds are not met

---

## 🚀 Setup Instructions

### 1. Run SonarQube

```bash
docker network create cicd-net

docker run -d \
  --name sonarqube \
  --network cicd-net \
  -p 9000:9000 \
  sonarqube:lts-community
```

Access at `http://localhost:9000` (default credentials: `admin / admin`)

---

### 2. Configure Jenkins

**Required Plugins:**
- Pipeline
- Maven Integration
- Docker Pipeline
- SonarQube Scanner
- GitHub Integration

**Required Credentials:**
| ID | Type | Description |
|----|------|-------------|
| `github` | Username/Token | GitHub personal access token |
| `dockerhub` | Username/Password | Docker Hub credentials |
| `sonarqube` | Secret Text | SonarQube authentication token |

---

### 3. Create EKS Cluster

```bash
eksctl create cluster \
  --name my-cicd-cluster \
  --region ap-south-1 \
  --nodegroup-name standard-workers \
  --node-type t2.medium \
  --nodes 2 \
  --nodes-min 2 \
  --nodes-max 2 \
  --managed
```

---

### 4. Install Argo CD

```bash
kubectl create namespace argocd

kubectl apply -n argocd \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

---

### 5. Expose Argo CD UI

```bash
kubectl patch svc argocd-server -n argocd \
  -p '{"spec": {"type": "LoadBalancer"}}'
```

Retrieve the external IP:

```bash
kubectl get svc argocd-server -n argocd
```

---

### 6. Deploy via Argo CD

In the Argo CD UI, create a new application with the following config:

| Field | Value |
|-------|-------|
| Repository URL | Your GitHub repo URL |
| Path | `spring-boot-app-manifests` |
| Cluster URL | `https://kubernetes.default.svc` |
| Namespace | `default` |
| Sync Policy | Automatic |

---

## 📈 Key Features

-  Fully automated CI/CD — zero manual deployment steps
-  Automated Docker image versioning via build number
-  Self-healing deployments with Argo CD
-  Code quality gates with SonarQube
-  Scalable Kubernetes infrastructure on AWS EKS

---

## 🔮 Future Improvements

-   Migrate to Helm charts for parameterized deployments
-   Add monitoring stack (Prometheus + Grafana)
-   Replace Docker Hub with AWS ECR for private registry
-   Use Terraform for infrastructure-as-code (VPC, EKS, IAM)
-   Add integration and smoke tests to the pipeline
-   Implement Blue/Green or Canary deployment strategies

---

## 👨‍💻 Author

**Raghul Durai**  
DevOps Engineer  

[![GitHub](https://img.shields.io/badge/GitHub-Profile-black?logo=github)](https://github.com/Raghuldurai)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?logo=linkedin)](https://www.linkedin.com/in/raghul-durai12/)

---
