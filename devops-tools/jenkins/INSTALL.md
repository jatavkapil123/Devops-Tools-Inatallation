# Jenkins Installation Guide - Ubuntu Linux

## Prerequisites
- Ubuntu 20.04 LTS or later
- Java 11 or 17

## Installation Steps

### 1. Install Java
```bash
sudo apt update
sudo apt install openjdk-17-jdk -y
java -version
```

### 2. Add Jenkins repository key
```bash
curl -fsSL https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key | sudo tee /usr/share/keyrings/jenkins-keyring.asc > /dev/null
```

### 3. Add Jenkins repository
```bash
echo deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] https://pkg.jenkins.io/debian-stable binary/ | sudo tee /etc/apt/sources.list.d/jenkins.list > /dev/null
```

### 4. Install Jenkins
```bash
sudo apt update
sudo apt install jenkins -y
```

### 5. Start Jenkins service
```bash
sudo systemctl start jenkins
sudo systemctl enable jenkins
```

## Access Jenkins

Open browser: `http://localhost:8080`

### Get initial admin password
```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

## Verify Installation
```bash
sudo systemctl status jenkins
```
