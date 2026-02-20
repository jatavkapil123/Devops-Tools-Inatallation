# Terraform Installation Guide - Ubuntu Linux

## Prerequisites
- Ubuntu 20.04 LTS or later

## Installation Steps

### 1. Update system
```bash
sudo apt update
```

### 2. Install dependencies
```bash
sudo apt install -y gnupg software-properties-common
```

### 3. Add HashiCorp GPG key
```bash
wget -O- https://apt.releases.hashicorp.com/gpg | gpg --dearmor | sudo tee /usr/share/keyrings/hashicorp-archive-keyring.gpg
```

### 4. Add HashiCorp repository
```bash
echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
```

### 5. Install Terraform
```bash
sudo apt update
sudo apt install terraform -y
```

## Verify Installation
```bash
terraform --version
```

## Enable tab completion
```bash
terraform -install-autocomplete
```
