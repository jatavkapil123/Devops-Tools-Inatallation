# Nginx Installation Guide - Ubuntu Linux

## Prerequisites
- Ubuntu 20.04 LTS or later

## Installation Steps

### 1. Update system
```bash
sudo apt update
```

### 2. Install Nginx
```bash
sudo apt install nginx -y
```

### 3. Start Nginx service
```bash
sudo systemctl start nginx
sudo systemctl enable nginx
```

## Verify Installation
```bash
sudo systemctl status nginx
nginx -v
```

## Access Nginx
Open browser: `http://localhost`

## Firewall Configuration
```bash
sudo ufw allow 'Nginx Full'
sudo ufw status
```

## Important Directories
- Configuration: `/etc/nginx/`
- Main config: `/etc/nginx/nginx.conf`
- Site configs: `/etc/nginx/sites-available/`
- Enabled sites: `/etc/nginx/sites-enabled/`
- Web root: `/var/www/html/`
- Logs: `/var/log/nginx/`

## Basic Commands
```bash
sudo systemctl start nginx
sudo systemctl stop nginx
sudo systemctl restart nginx
sudo systemctl reload nginx
sudo nginx -t  # Test configuration
```
