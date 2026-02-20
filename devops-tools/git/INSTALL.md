# Git Installation Guide - Ubuntu Linux

## Prerequisites
- Ubuntu 20.04 LTS or later

## Installation Steps

### 1. Update system
```bash
sudo apt update
```

### 2. Install Git
```bash
sudo apt install git -y
```

## Verify Installation
```bash
git --version
```

## Initial Configuration
```bash
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```

## View configuration
```bash
git config --list
```

## Optional: Install Git GUI tools
```bash
sudo apt install gitk git-gui -y
```
