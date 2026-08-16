# Raspberry Pi Infrastructure Node (`rpi01`)

## Overview
`rpi01` serves as the primary always-on Linux container node for the Enterprise Home Lab. It is located on **VLAN 20 (SERVERS)** and hosts core management and monitoring services.

| Setting | Value |
| :--- | :--- |
| **Hostname** | `rpi01` |
| **IP Address** | `10.0.20.10/24` |
| **Default Gateway** | `10.0.20.1` |
| **VLAN** | VLAN 20 - SERVERS |
| **Switch Port** | `sw01` Port 2 |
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
* **Network Isolation:** Separates infrastructure management services from workstation and IoT subnets at Layer 2.

---

## 2. Network Configuration

### Physical Connection
The Raspberry Pi Ethernet interface is connected directly to **Port 2** on the managed switch (`sw01`).

### Switch Configuration
| Setting | Value |
| :--- | :--- |
| **Switch** | `sw01` |
| **Port** | `2` |
| **VLAN** | `20 - SERVERS` |
| **VLAN Membership** | Untagged |
| **PVID** | `20` |

*Note: The Raspberry Pi does not process 802.1Q tags directly. The switch port configuration automatically places untagged frames from Port 2 into VLAN 20.*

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

## 3. Docker Engine Setup

### Purpose
Docker provides a standardized containerization engine to deploy and manage infrastructure applications in isolated environments.

### Installation Steps Executed
1. Download the official Docker installation script:
    curl -fsSL [https://get.docker.com](https://get.docker.com) -o get-docker.sh
2. Execute the installer script:
    sudo sh get-docker.sh

### User Permissions
Granted non-root Docker execution permissions to the primary user (`sergey`):
    sudo usermod -aG docker $USER
    newgrp docker

### Automatic Startup
 Configured the Docker system daemon to start automatically on system boot:
 ```bash
    sudo systemctl enable --now docker

### Verification
    docker version
    docker compose version

---

## 4. Container Services

### Portainer CE
* **Purpose:** Web-based container management interface for monitoring containers, images, volumes, and stacks.
* **Primary URL:** `[https://10.0.20.10:9443](https://10.0.20.10:9443)`
* **HTTP Fallback URL:** `[http://10.0.20.10:9000](http://10.0.20.10:9000)`

### Uptime Kuma
* **Purpose:** Infrastructure availability monitoring utilizing HTTP/S, ICMP Ping, and TCP port checks.
* **Management URL:** `[http://10.0.20.10:3001](http://10.0.20.10:3001)`

---

## 5. Docker Compose Deployment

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

### Stack Deployment Commands
    cd ~/docker/management
    docker compose up -d

### Verification Commands
    docker ps
    docker compose ps

---

## 6. Deployed Services Summary

| Service | Container Name | Port | Purpose |
| :--- | :--- | :--- | :--- |
| **Portainer HTTPS** | `portainer` | `9443` | Primary Web UI for Docker |
| **Portainer HTTP** | `portainer` | `9000` | Alternative Web UI for Docker |
| **Uptime Kuma** | `uptime-kuma` | `3001` | Infrastructure availability monitoring |

---

## 7. Verification Checklist

- [x] `rpi01` receives `10.0.20.10` via pfSense DHCP.
- [x] Default gateway is reachable at `10.0.20.1`.
- [x] Internet connectivity works for outbound package pulls.
- [x] Docker daemon starts automatically on system boot.
- [x] `portainer` container status is reported as **Up**.
- [x] `uptime-kuma` container status is reported as **Up**.
- [x] Portainer Web UI opens successfully via browser.
- [x] Uptime Kuma Web UI opens successfully via browser.
