# Raspberry Pi Infrastructure Node (`rpi01`)

## Overview
`rpi01` serves as the primary always-on Linux container node for the Enterprise Home Lab. It is located on **VLAN 20 (SERVERS)** and hosts core management and monitoring services.

| Setting | Value |
| :--- | :--- |
| **Hostname** | `rpi01` |
| **IP Address** | `10.0.20.10/24` |
| **Default Gateway** | `10.0.20.1` |
| **VLAN** | VLAN 20 - SERVERS |
| **Switch Port** | `sw01` Port 4 |
| **Port Mode** | Untagged VLAN 20 |
| **PVID** | `20` |
| **Operating System** | Raspberry Pi OS 64-bit |

---

## 1. Purpose & Architectural Role

The Raspberry Pi provides a low-power, always-on platform for essential infrastructure services.

* **Host Docker Containers:** Centralized host for containerized management stacks.
* **Infrastructure Monitoring:** Continuous availability monitoring for network devices and hosts.
* **Web-Based Docker Management:** Graphical interface for container administration.
* **Low-Power, Always-On Host:** Remains online when primary hypervisors (`hv01`) or larger servers undergo maintenance.
* **Network Segmentation:** Places infrastructure services on the dedicated VLAN 20 (SERVERS), providing Layer 2 separation from other VLANs. Inter-VLAN access is controlled by pfSense.

---
## 2. Raspberry Pi OS Installation

### Installation Method

A fresh installation of **Raspberry Pi OS Lite 64-bit** was performed using Raspberry Pi Imager.

### Raspberry Pi Imager Configuration

The microSD card was prepared using Raspberry Pi Imager with the following settings:

| Setting | Value |
| :--- | :--- |
| **Device** | Raspberry Pi 3B+ |
| **Operating System** | Raspberry Pi OS Lite 64-bit |
| **Hostname** | `rpi01` |
| **Username** | `sergey` |
| **SSH** | Enabled |
| **Time Zone** | America/Halifax |

After imaging was completed, the microSD card was installed in the Raspberry Pi and the system was booted.

### Operating System Verification

The installed operating system and architecture were verified using:

```bash
cat /etc/rpi-issue
cat /etc/os-release
uname -m
```
The system reported:

| Setting | Value |
| :--- | :--- |
| Operating System | Raspberry Pi OS |
| Debian Base | Debian GNU/Linux 13 (Trixie) |
| Architecture | aarch64 (64-bit ARM) |
| Hostname | rpi01 |

### Remote Access Verification
SSH access to the Raspberry Pi was tested successfully:
```bash
ssh sergey@10.0.20.10
```
## 3. Network Configuration

### Physical Connection
The Raspberry Pi Ethernet interface is connected directly to **Port 4** on the managed switch (`sw01`).

### Switch Configuration
| Setting | Value |
| :--- | :--- |
| **Switch** | `sw01` |
| **Port** | `4` |
| **VLAN** | `20 - SERVERS` |
| **VLAN Membership** | Untagged |
| **PVID** | `20` |

*Note: The Raspberry Pi does not process 802.1Q tags directly. The switch port configuration automatically places untagged frames from Port 4 into VLAN 20.*

### IP & Static Reservation
| Setting | Value |
| :--- | :--- |
| **IP Address** | `10.0.20.10` |
| **Subnet Mask** | `/24` (`255.255.255.0`) |
| **Gateway** | `10.0.20.1` |
| **Assignment Method** | pfSense DHCP Static Mapping |

A DHCP static mapping was created under **Services → DHCP Server → SERVERS** so `rpi01` consistently receives the same IP address without requiring hardcoded static network configuration files on the host OS:

| Setting | Value |
| :--- | :--- |
| **MAC Address** | `<RPI_MAC_ADDRESS>` |
| **IP Address** | `10.0.20.10` |
| **Hostname** | `rpi01` |
| **Description** | `Raspberry Pi Infrastructure Node` |

---

## 4. Docker Engine Setup

### Purpose
Docker provides a standardized containerization engine to deploy and manage infrastructure applications in isolated environments.

### Installation Steps Executed
1. Download the official Docker installation script:
```bash
  curl -fsSL https://get.docker.com -o get-docker.sh
```
2. Execute the installer script:
 ```bash
    sudo sh get-docker.sh
 ```  
### User Permissions
The primary user (`sergey`) was added to the `docker` group to allow Docker commands to be executed without `sudo`.

    sudo usermod -aG docker $USER
newgrp docker
Membership was verified using:

    groups

The `docker` group was present in the user's group membership.

### Automatic Startup
 Docker was configured to start automatically during system boot:
 ```bash
    sudo systemctl enable --now docker
```
The Docker service configuration and current state were verified using:
```bash
    systemctl is-enabled docker
    systemctl is-active docker
```
Verification returned:
```text
   enabled
   active
```
### Verification

Docker Engine and Docker Compose installations were verified using:

```bash
docker --version
docker compose version
```
| Component | Version |
| :--- | :--- |
| **Docker Engine** | `29.7.2` |
| **Docker Compose** | `v5.4.0` |

---

## 5. Container Services

### Portainer CE
* **Purpose:** Web-based container management interface for managing containers, images, volumes, and stacks.
* **Primary URL:** `https://10.0.20.10:9443`
* **HTTP Fallback URL:** `http://10.0.20.10:9000`
* **Container:** `portainer`
* **Docker Compose Project:** `management`
* **Persistent Volume:** `management_portainer_data`
* **Status:** Running

The initial administrator account was configured through the Portainer Web UI.

The local Docker environment was verified as connected. Portainer successfully detects and displays the containers running on `rpi01`, including Portainer and Uptime Kuma.

### Uptime Kuma
* **Purpose:** Infrastructure and service availability monitoring using HTTP/S and ICMP Ping checks.
* **Management URL:** `http://10.0.20.10:3001`
* **Container:** `uptime-kuma`
* **Docker Compose Project:** `management`
* **Persistent Volume:** `management_uptime-kuma-data`
* **Status:** Running (healthy)

The initial administrator account was configured through the Uptime Kuma Web UI.

#### Configured Monitors

| Monitor | Type | Target | Interval |
| :--- | :--- | :--- | :--- |
| `fw01` | Ping | `10.0.20.1` | 60 seconds |
| `rpi01` | Ping | `10.0.20.10` | 60 seconds |
| `Portainer - rpi01` | HTTP(S) | `https://10.0.20.10:9443` | 60 seconds |
| `Uptime Kuma - rpi01` | HTTP(S) | `http://10.0.20.10:3001` | 60 seconds |

The Portainer monitor is configured to ignore TLS certificate errors because Portainer currently uses a self-signed certificate.

All four monitors were verified as **Up**.

---

## 6. Docker Compose Deployment
### Deployment Verification

The Compose project and running containers were verified using:

```bash
docker compose ls
docker ps
```
The deployment is managed as the `management` Compose project using:

`/home/sergey/docker/management/docker-compose.yml`

Both containers were confirmed running:

| Container | Status |
| :--- | :--- |
| `portainer` | Up |
| `uptime-kuma` | Up (healthy) | 

### Persistent Storage

Docker volumes were verified using:

```bash
docker volume ls
```
The following persistent volumes are present:

| Volume | Purpose |
| :--- | :--- |
| `management_portainer_data` | Stores Portainer configuration and data |
| `management_uptime-kuma-data` | Stores Uptime Kuma configuration, monitors, and history| 

### Directory Structure
* **Stack Directory:** `~/docker/management/`
* **Compose File:** `~/docker/management/docker-compose.yml`

### `docker-compose.yml`
    services:
      portainer:
        image: portainer/portainer-ce:latest
        container_name: portainer
        restart: unless-stopped
        security_opt:
          - no-new-privileges:true
        volumes:
          - /etc/localtime:/etc/localtime:ro
          - /var/run/docker.sock:/var/run/docker.sock:ro
          - portainer_data:/data
        ports:
          - "9000:9000"
          - "9443:9443"

      uptime-kuma:
        image: louislam/uptime-kuma:1
        container_name: uptime-kuma
        restart: unless-stopped
        volumes:
          - uptime-kuma-data:/app/data
        ports:
          - "3001:3001"

    volumes:
      portainer_data:
      uptime-kuma-data:


---

## 7. Deployed Services Summary

| Service | Container Name | Port | Purpose |
| :--- | :--- | :--- | :--- |
| **Portainer HTTPS** | `portainer` | `9443` | Primary Web UI for Docker |
| **Portainer HTTP** | `portainer` | `9000` | Alternative Web UI for Docker |
| **Uptime Kuma** | `uptime-kuma` | `3001` | Infrastructure availability monitoring |

---

## 8. Verification Checklist

- [x] `rpi01` receives `10.0.20.10` via pfSense DHCP.
- [x] Default gateway is reachable at `10.0.20.1`.
- [x] Internet connectivity works for outbound package pulls.
- [x] Docker daemon starts automatically on system boot.
- [x] `portainer` container status is reported as **Up**.
- [x] `uptime-kuma` container status is reported as **Up**.
- [x] Portainer Web UI opens successfully via browser.
- [x] Uptime Kuma Web UI opens successfully via browser.
- [x]  Portainer initial administrator account configured.
- [x] Portainer local Docker environment connected and verified.
- [x] Uptime Kuma initial administrator account configured.
- [x] `fw01` availability monitored using ICMP Ping.
- [x] `rpi01` availability monitored using ICMP Ping.
- [x] Portainer availability monitored using HTTPS.
- [x] Uptime Kuma availability monitored using HTTP.
- [x] All configured Uptime Kuma monitors report **Up**.
