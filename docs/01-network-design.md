# Network Design

## Purpose
This document describes the architecture and design decisions for the Enterprise Home Lab. It serves as the reference for network configuration, addressing, VLANs, and physical connectivity.

## Design Goals
* Keep the network simple.
* Separate devices using VLANs.
* Use static IP addresses for infrastructure.
* Use DHCP for client devices.
* Document every configuration change.
* Keep backups after major changes.
* Follow enterprise networking best practices.

## Physical Topology
```text
Internet
   │
ISP Router (192.168.2.1)
   │ (WAN - igc0)
fw01 (pfSense)
   │ (LAN - igc1 / Trunk Port 8)
sw01 (TP-Link TL-SG108PE)
   │
   ├── Port 7: VLAN 10 (Management Laptop)
   ├── VLAN 10 - Management
   ├── VLAN 20 - Servers
   ├── VLAN 30 - Workstations
   ├── VLAN 40 - IoT
   └── VLAN 50 - Guest
```
---

# Logical Network Design

| VLAN | Name | Network Subnet | Gateway IP | Purpose |
|------|------|---------|---------|---------|
| 1 | Default/LAN | 10.0.0.0/24 | 10.0.0.1 | Base parent interface / Trunk native traffic |
| 10 | Management | 10.0.10.0/24 | 10.0.10.1 | Network devices (pfSense WebGUI, switch, APs) |
| 20 | Servers | 10.0.20.0/24 | 10.0.20.1 | Active Directory (dc01), Raspberry Pi (rpi01), Docker |
| 30 | Workstations | 10.0.30.0/24 | 10.0.30.1 | PCs and laptops | 
| 40 | IoT | 10.0.40.0/24 | 10.0.40.1 | Cameras and smart devices |
| 50 | Guest | 10.0.50.0/24 | 10.0.50.1 | Guest wireless network |

---

# Hostname Standards

| Device | Hostname | Description |
|:---|:---|:---|
| Firewall | fw01 | Central Security Gateway |
| Switch | sw01 | Managed L2 Switch |
| Raspberry Pi | rpi01 | Container Node & Services Host |
| Windows Server | dc01 | Domain Controller |
| Proxmox | hv01 | Virtualization Host |

---

# Infrastructure IP Assignments

| Device | Subnet / Interface | Assignment Type | IP Address |
| :--- | :--- | :--- | :--- |
| **fw01** | LAN Parent (`igc1`) | Static | `10.0.0.1/24` |
| **fw01** | MGMT (`VLAN 10`) | Static | `10.0.10.1/24` |
| **sw01** | MGMT (`VLAN 10`) | Static | `10.0.10.2/24` |
| **rpi01** | SERVERS (`VLAN 20`) | Static Mapping (DHCP) | `10.0.20.10/24` |

---

# Physical Connections

| Device | Connected To | Port/Notes|
|---------|--------------|------|
| ISP Router | fw01 WAN(igc0) | WAN Connection(DHCP:192.168.2.1) ||
| fw01 | sw01 Switch | Port 8(Trunk: Tagged VLAN 10-50, Untagged VLAN 1) |
| sw01 |Management Laptop |Port 7 (Access: Untagged VLAN 10, PVID 10)
| sw01 | rpi01 | TBD(VLAN 20) |
| sw01 | dc01 | TBD(VLAN 20) |

---

# Future Expansion

- Remote VPN
- Proxmox cluster
- NAS
- Wireless VLANs
- Monitoring
- Backup server
