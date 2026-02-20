# Prometheus Installation Guide - Ubuntu Linux

## Prerequisites
- Ubuntu 20.04 LTS or later

## Installation Steps

### 1. Create Prometheus user
```bash
sudo useradd --no-create-home --shell /bin/false prometheus
```

### 2. Create directories
```bash
sudo mkdir /etc/prometheus
sudo mkdir /var/lib/prometheus
```

### 3. Download Prometheus
```bash
cd /tmp
wget https://github.com/prometheus/prometheus/releases/download/v2.45.0/prometheus-2.45.0.linux-amd64.tar.gz
tar -xvf prometheus-2.45.0.linux-amd64.tar.gz
cd prometheus-2.45.0.linux-amd64
```

### 4. Copy binaries
```bash
sudo cp prometheus /usr/local/bin/
sudo cp promtool /usr/local/bin/
sudo cp -r consoles /etc/prometheus
sudo cp -r console_libraries /etc/prometheus
```

### 5. Create configuration file
```bash
sudo cp prometheus.yml /etc/prometheus/
```

### 6. Set ownership
```bash
sudo chown -R prometheus:prometheus /etc/prometheus
sudo chown -R prometheus:prometheus /var/lib/prometheus
sudo chown prometheus:prometheus /usr/local/bin/prometheus
sudo chown prometheus:prometheus /usr/local/bin/promtool
```

### 7. Create systemd service
```bash
sudo tee /etc/systemd/system/prometheus.service > /dev/null <<EOF
[Unit]
Description=Prometheus
Wants=network-online.target
After=network-online.target

[Service]
User=prometheus
Group=prometheus
Type=simple
ExecStart=/usr/local/bin/prometheus \
    --config.file /etc/prometheus/prometheus.yml \
    --storage.tsdb.path /var/lib/prometheus/

[Install]
WantedBy=multi-user.target
EOF
```

### 8. Start Prometheus
```bash
sudo systemctl daemon-reload
sudo systemctl start prometheus
sudo systemctl enable prometheus
```

## Access Prometheus
Open browser: `http://localhost:9090`

## Verify Installation
```bash
sudo systemctl status prometheus
```
