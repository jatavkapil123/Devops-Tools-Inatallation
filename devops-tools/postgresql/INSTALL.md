# PostgreSQL Installation Guide - Ubuntu Linux

## Prerequisites
- Ubuntu 20.04 LTS or later

## Installation Steps

### 1. Update system
```bash
sudo apt update
```

### 2. Install PostgreSQL
```bash
sudo apt install postgresql postgresql-contrib -y
```

### 3. Start PostgreSQL service
```bash
sudo systemctl start postgresql
sudo systemctl enable postgresql
```

## Verify Installation
```bash
sudo systemctl status postgresql
psql --version
```

## Initial Configuration

### Switch to postgres user
```bash
sudo -i -u postgres
```

### Access PostgreSQL prompt
```bash
psql
```

### Create new user
```sql
CREATE USER myuser WITH PASSWORD 'mypassword';
```

### Create database
```sql
CREATE DATABASE mydb OWNER myuser;
```

### Grant privileges
```sql
GRANT ALL PRIVILEGES ON DATABASE mydb TO myuser;
```

### Exit psql
```sql
\q
```

## Connect to database
```bash
psql -U myuser -d mydb -h localhost
```

## Configuration files
- Main config: `/etc/postgresql/[version]/main/postgresql.conf`
- Access control: `/etc/postgresql/[version]/main/pg_hba.conf`

## Basic Commands
```bash
sudo systemctl start postgresql
sudo systemctl stop postgresql
sudo systemctl restart postgresql
sudo systemctl status postgresql
```
