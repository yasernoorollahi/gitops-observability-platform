# GitOps Observability Platform 🚀

This repository contains a **GitOps-driven Kubernetes platform for deploying an observability stack** using modern cloud-native tools.

The platform demonstrates how infrastructure and applications can be managed declaratively using **ArgoCD, Kubernetes operators, and GitOps practices**.

The goal of this project is to showcase a **platform engineering approach for managing observability services in Kubernetes**.

---

# 🧰 Technologies Used

This project integrates several cloud-native technologies:

* Kubernetes
* ArgoCD (GitOps controller)
* Kustomize
* Elasticsearch
* Kibana
* Elastic Cloud on Kubernetes (ECK) Operator
* Kubernetes Ingress
* TLS via cert-manager

---

# 🏗️ Architecture

The platform follows a **GitOps architecture**.

```
Developer
    │
    ▼
Git Repository
    │
    ▼
ArgoCD
    │
    ▼
Kubernetes Cluster
    │
    ├── ECK Operator
    ├── Elasticsearch
    ├── Kibana
    └── Networking Components
```

ArgoCD continuously monitors the repository and synchronizes the cluster with the desired state defined in Git.

---

# 📦 Repository Structure

```
platform/
├── argocd/
│   ├── project.yaml
│   └── applications/
│
├── clusters/
│   └── dev/
│
├── components/
│   ├── elasticsearch/
│   ├── kibana/
│   └── networking/
│
└── operators/
    └── eck/
```

### argocd/

Defines ArgoCD applications responsible for syncing platform components.

### clusters/

Cluster-specific configurations.

### components/

Reusable Kubernetes components deployed through GitOps.

Examples:

* Elasticsearch
* Kibana
* Networking resources

### operators/

Contains operator deployments such as **Elastic Cloud on Kubernetes (ECK)**.

---

# 🔄 GitOps Workflow

The deployment process follows the GitOps model:

```
Git Commit
     │
     ▼
ArgoCD detects change
     │
     ▼
Automatic sync
     │
     ▼
Kubernetes cluster updated
```

All platform changes are made through Git commits.

---

# 📊 Platform Components

The platform deploys the following services:

### Elasticsearch

Distributed search and analytics engine used for storing and querying logs and metrics.

### Kibana

Visualization and analytics UI for Elasticsearch.

### ECK Operator

Manages Elasticsearch and Kibana lifecycle inside Kubernetes.

### Networking

Ingress configuration for exposing services.

---

# ▶️ Deployment

Install ArgoCD in your cluster:

```
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

Apply the ArgoCD applications:

```
kubectl apply -f argocd/applications/
```

ArgoCD will automatically synchronize the platform components.

---

# 🎯 DevOps Concepts Demonstrated

This project demonstrates several advanced DevOps practices:

* GitOps workflows
* Kubernetes operators
* Platform engineering
* Observability stack deployment
* Infrastructure as Code
* Declarative cluster management

---

# 📚 Purpose

This repository is a **learning and demonstration project for building a GitOps-driven Kubernetes observability platform**.

It showcases how modern DevOps teams manage complex infrastructure using Git-based workflows.

---

# 📜 License

Educational and demonstration purposes.
