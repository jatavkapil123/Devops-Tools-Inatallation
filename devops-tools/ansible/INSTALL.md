# Ansible Installation Guide - Ubuntu Linux

## Prerequisites
- Ubuntu 20.04 LTS or later
- Python 3

## Installation Steps

### 1. Update system
```bash
sudo apt update
```

### 2. Install software properties
```bash
sudo apt install software-properties-common -y
```

### 3. Add Ansible PPA
```bash
sudo add-apt-repository --yes --update ppa:ansible/ansible
```

### 4. Install Ansible
```bash
sudo apt install ansible -y
```

## Alternative: Install via pip
```bash
sudo apt install python3-pip -y
pip3 install ansible
```

## Verify Installation
```bash
ansible --version
```

## Basic Configuration

Create inventory file:
```bash
mkdir -p ~/ansible
echo "[local]" > ~/ansible/inventory
echo "localhost ansible_connection=local" >> ~/ansible/inventory
```

## Test Ansible
```bash
ansible localhost -m ping
```
