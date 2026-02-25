# DevOps Assignment – End-to-End Implementation

## 📌 Overview

This repository demonstrates an end-to-end DevOps implementation covering containerization, CI/CD pipeline, Infrastructure as Code, Kubernetes deployment, monitoring, and security scanning.

The solution is designed following production best practices with emphasis on scalability, security, and maintainability.

---

## 🏗️ Architecture

**Flow:**

Source Code → Jenkins CI → Docker Build → Trivy Scan → Image Push → Kubernetes Deployment → Monitoring (Prometheus & Grafana)

---

## 📁 Repository Structure

```
devops-assignment/
├── app/              # Sample Node.js application
├── docker/           # Dockerfile and docker configs
├── ci/               # Jenkins pipeline and scripts
├── iac/              # Terraform infrastructure code
├── k8s/              # Kubernetes manifests
├── monitoring/       # Prometheus & Grafana setup
├── README.md
└── REPORT.md
```

---

## ✅ Prerequisites

* Docker
* Kubernetes cluster (Minikube/EKS)
* Helm 3
* Terraform ≥ 1.0
* Jenkins
* Trivy
* AWS CLI (if using ECR/EKS)

---

# 🚀 Setup Instructions

## 1️⃣ Clone Repository

```bash
git clone <your-repo-url>
cd devops-assignment
```

---

## 2️⃣ Build Docker Image Locally

```bash
docker build -t <dockerhub-username>/devops-app:v1 -f docker/Dockerfile .
docker run -p 3000:3000 <dockerhub-username>/devops-app:v1
```

Verify:

```
http://localhost:3000
```

---

## 3️⃣ Push Image to DockerHub

```bash
docker login
docker push <dockerhub-username>/devops-app:v1
```

---

# 🔄 CI Pipeline (Jenkins)

The Jenkins pipeline performs:

* Source checkout
* Docker build
* Unit test stage
* Trivy vulnerability scan
* Image tagging
* Push to registry

Pipeline file:

```
ci/Jenkinsfile
```

### ▶️ How to Run

1. Create Jenkins pipeline job
2. Configure DockerHub credentials
3. Trigger build

---

# 🏗️ Infrastructure Provisioning (Terraform)

Terraform provisions:

* VPC
* IAM roles
* ECR repository

## ▶️ Steps

```bash
cd iac
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
```

---

# ☸️ Kubernetes Deployment

Resources included:

* Namespace
* Deployment (Rolling update enabled)
* Service
* Ingress
* HPA (auto-scaling)
* Liveness & Readiness probes

## ▶️ Deploy

```bash
kubectl apply -f k8s/
```

## ▶️ Verify

```bash
kubectl get pods -n devops
kubectl get svc -n devops
kubectl get ingress -n devops
```

---

# 📊 Monitoring Setup

Monitoring stack uses **kube-prometheus-stack**.

## ▶️ Install

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm install monitoring prometheus-community/kube-prometheus-stack
```

---

## 📈 Access Grafana

```bash
kubectl port-forward svc/monitoring-grafana 3000:80
```

Default credentials:

```
username: admin
password: prom-operator
```

Screenshots are available under:

```
monitoring/screenshots/
```

---

# 🔐 Security Scanning

Image vulnerability scanning is implemented using **Trivy**.

## ▶️ Manual Scan

```bash
trivy image <dockerhub-username>/devops-app:v1
```

## ▶️ CI Integration

Integrated within Jenkins pipeline stage:

```
Security Scan
```

---

# 🔄 Rolling Update Verification

To test rolling updates:

```bash
kubectl set image deployment/devops-app devops-app=<new-image> -n devops
kubectl rollout status deployment/devops-app -n devops
```

---

# 🧪 Health Checks

The application includes:

* Docker HEALTHCHECK
* Kubernetes liveness probe
* Kubernetes readiness probe

---

# 📌 Assumptions

* Minikube used for local validation
* DockerHub used as container registry
* Basic Node.js app used for demonstration

---

# 🚀 Future Improvements

* Helm chart packaging
* GitOps using ArgoCD
* Advanced alerting rules
* Blue-green deployment
* OPA/Gatekeeper policies

---

## 👩‍💻 Author

**Mahalakshmi A**
DevOps Engineer | Kubernetes | Azure | CI/CD
