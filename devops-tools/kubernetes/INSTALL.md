# Kubernetes Installation Guide - Ubuntu Linux

## Prerequisites
- Ubuntu 20.04 LTS or later
- 2GB RAM minimum
- 2 CPUs minimum

## Installation Steps (kubectl)

### 1. Update system
```bash
sudo apt update
```

### 2. Install dependencies
```bash
sudo apt install -y apt-transport-https ca-certificates curl
```

### 3. Add Kubernetes GPG key
```bash
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.28/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
```

### 4. Add Kubernetes repository
```bash
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.28/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list
```

### 5. Install kubectl
```bash
sudo apt update
sudo apt install -y kubectl
```

## Install Minikube (Local Cluster)

```bash
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube
```

## Verify Installation
```bash
kubectl version --client
minikube version
```

## Start Minikube
```bash
minikube start
```
