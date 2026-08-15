# Raspberry Pi Infrastructure Node (`rpi01`)

## Overview
`rpi01` serves as the primary, always-on Linux container node for the Enterprise Home Lab. Located on **VLAN 20 (SERVERS)**, it hosts core management services, status dashboards, and container orchestration tools.

* **Hostname:** `rpi01`
* **IP Address:** `10.0.20.10/24`
* **Default Gateway:** `10.0.20.1` (`fw01` SERVERS interface)
* **VLAN Assignment:** VLAN 20 (SERVERS)
* **Connected Switch Port:** `sw01` Port 2 (Untagged VLAN 20, PVID 20)
* **Operating System:** Raspberry Pi OS 64-bit (Linux)

---

## 1. Purpose & Architectural Role

### Why a Dedicated Raspberry Pi?
* **High Availability & Low Power:** Runs 24/7 with minimal power consumption, keeping critical monitoring services active even if hypervisors (`hv01`) or main servers undergo maintenance.
* **Network Isolation:** Located on VLAN 20 (SERVERS), separating the Raspberry Pi at Layer 2 from devices on other VLANs. Layer 3 inter-VLAN traffic is controlled by pfSense firewall rules.
* **Centralized Container Host:** Acts as a lightweight host for Docker-based infrastructure and monitoring applications.

---

## 2. Base System & Network Installation

### Physical & Switch Configuration
1. Connected the Raspberry Pi Ethernet interface to **Port 2** on the TP-Link switch (`sw01`).
2. Configured **Port 2** as an **Untagged** port in **VLAN 20 (SERVERS)**.
3. Updated the 802.1Q PVID setting for **Port 2** to `20`.

### pfSense DHCP Static Reservation
To ensure `rpi01` always retains a consistent IP address without hardcoding static network files on the host:
1. Located the Ethernet MAC address of `rpi01`.
2. Created a Static DHCP Mapping under **Services > DHCP Server > SERVERS**:
   * **MAC Address:** `<RPI_MAC_ADDRESS>`
   * **IP Address:** `10.0.20.10`
   * **Hostname:** `rpi01`
   * **Description:** `Raspberry Pi Infrastructure Node`

---

## 3. Docker & Docker Compose Engine Setup

### What is Docker?
Docker is an open-source containerization platform that packages applications and their dependencies into lightweight, isolated execution environments called containers.

### Why Use Docker?
* **Isolation:** Services run in independent environments without dependency conflicts.
* **Portability:** Container configurations can be defined as code and easily backed up or redeployed.
* **Low Overhead:** Containers share the host operating system kernel, making them significantly faster and lighter than full virtual machines.

### Installation Steps Executed
1. **Installed Docker Engine via the Official Automated Script:**
   ```bash
   curl -fsSL [https://get.docker.com](https://get.docker.com) -o get-docker.sh
   sudo sh get-docker.sh
