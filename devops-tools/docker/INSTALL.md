# Docker Installation Guide - Ubuntu Linux

## Prerequisites
- Ubuntu 20.04 LTS or later
- Sudo privileges

## Installation Steps

### 1. Update system packages
```bash
sudo apt update
sudo apt upgrade -y
```

### 2. Install required dependencies
```bash
sudo apt install apt-transport-https ca-certificates curl software-properties-common -y
```

### 3. Add Docker's official GPG key
```bash
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
```

### 4. Add Docker repository
```bash
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

### 5. Install Docker Engine
```bash
sudo apt update
sudo apt install docker-ce docker-ce-cli containerd.io -y
```

### 6. Add user to docker group (optional)
```bash
sudo usermod -aG docker $USER
newgrp docker
```

## Verify Installation
```bash
docker --version
docker run hello-world
```

## Post-Installation
```bash
sudo systemctl enable docker
sudo systemctl start docker
```
