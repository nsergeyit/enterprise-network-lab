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
ISP Router (192.168.2.x)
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

---

# Logical Network Design

| VLAN | Name | Network | Gateway |
|------|------|---------|---------|
| 10 | Management | 10.0.10.0/24 | 10.0.10.1 |
| 20 | Servers | 10.0.20.0/24 | 10.0.20.1 |
| 30 | Workstations | 10.0.30.0/24 | 10.0.30.1 |
| 40 | IoT | 10.0.40.0/24 | 10.0.40.1 |
| 50 | Guest | 10.0.50.0/24 | 10.0.50.1 |

---

# Hostname Standards

| Device | Hostname |
|---------|----------|
| Firewall | fw01 |
| Switch | sw01 |
| Raspberry Pi | rpi01 |
| Windows Server | dc01 |
| Proxmox | hv01 |

---

# Infrastructure IP Addresses

| Device | IP Address |
|---------|------------|
| fw01 | 10.0.10.1 |
| sw01 | 10.0.10.2 |
| rpi01 | 10.0.10.10 |
| dc01 | 10.0.40.10 |

---

# Physical Connections

| Device | Connected To | Port |
|---------|--------------|------|
| ISP Router | fw01 | WAN |
| fw01 | sw01 | LAN |
| sw01 | rpi01 | TBD |
| sw01 | dc01 | TBD |

---

# Future Expansion

- Remote VPN
- Proxmox cluster
- NAS
- Wireless VLANs
- Monitoring
- Backup server
