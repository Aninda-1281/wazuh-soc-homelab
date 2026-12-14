# Wazuh Docker Deployment

## Objective

Deploy a single-node Wazuh SIEM environment using Docker Compose.

## Environment

- OS: Kali Linux ARM64
- Virtualization: UTM on Apple Silicon Mac
- Docker: Docker Engine
- Docker Compose: Docker Compose V2
- Wazuh Version: 4.14.11

## Components

The deployment contains three main services:

1. Wazuh Manager
2. Wazuh Indexer
3. Wazuh Dashboard

## Deployment Steps

### 1. Install Docker

```bash
sudo apt update
sudo apt install -y docker.io docker-compose
```

### 2. Verify Docker

```bash
sudo docker --version
sudo docker compose version
```

### 3. Deploy Wazuh

Navigate to the single-node deployment directory:

```bash
cd ~/wazuh-docker/single-node
```

Start the services:

```bash
sudo docker compose up -d
```

### 4. Verify Containers

```bash
sudo docker compose ps
```

### 5. Access Dashboard

Open:

```text
https://localhost
```

Accept the self-signed certificate warning only for this local lab.

## Security Configuration

- Dashboard and Indexer host ports are bound to localhost.
- Certificates were generated for the Wazuh services.
- The lab is intended for local educational use.

## Result

Successfully deployed Wazuh Manager, Indexer, and Dashboard using Docker Compose.

The Dashboard was accessible through the local browser.

## Notes

Do not publish passwords, private keys, certificates, or sensitive configuration files in this repository.
