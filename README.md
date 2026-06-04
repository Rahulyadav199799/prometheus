# prometheus
It is been used for monitoring server.

## Pre-Requisite:
1) Docker latest version

# Docker Installation on Ubuntu

## Prerequisites

* Ubuntu Server
* `sudo` privileges
* Internet connectivity

---

## Step 1: Install Docker

### Add Docker's Official GPG Key

```bash
sudo apt update
sudo apt install -y ca-certificates curl

sudo install -m 0755 -d /etc/apt/keyrings

sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
  -o /etc/apt/keyrings/docker.asc

sudo chmod a+r /etc/apt/keyrings/docker.asc
```

### Add Docker Repository

```bash
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF
```

### Update Package Index

```bash
sudo apt update
```

### Install Docker Engine and Docker Compose

```bash
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

---

## Step 2: Verify Installation

Check the installed Docker version:

```bash
docker --version
```

Example output:

```text
Docker version 28.x.x, build xxxxxxx
```

Verify Docker Compose:

```bash
docker compose version
```

---

## Step 3: Verify Docker Service

Check Docker service status:

```bash
sudo systemctl status docker
```

Enable Docker to start on boot:

```bash
sudo systemctl enable docker
```

---




