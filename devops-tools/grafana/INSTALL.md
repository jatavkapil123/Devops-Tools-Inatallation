# Grafana Installation Guide - Ubuntu Linux

## Prerequisites
- Ubuntu 20.04 LTS or later

## Installation Steps

### 1. Install dependencies
```bash
sudo apt update
sudo apt install -y software-properties-common wget
```

### 2. Add Grafana GPG key
```bash
wget -q -O - https://packages.grafana.com/gpg.key | sudo apt-key add -
```

### 3. Add Grafana repository
```bash
echo "deb https://packages.grafana.com/oss/deb stable main" | sudo tee /etc/apt/sources.list.d/grafana.list
```

### 4. Install Grafana
```bash
sudo apt update
sudo apt install grafana -y
```

### 5. Start Grafana service
```bash
sudo systemctl start grafana-server
sudo systemctl enable grafana-server
```

## Access Grafana

Open browser: `http://localhost:3000`

Default credentials:
- Username: `admin`
- Password: `admin`

## Verify Installation
```bash
sudo systemctl status grafana-server
```

## Configuration file location
```
/etc/grafana/grafana.ini
```
