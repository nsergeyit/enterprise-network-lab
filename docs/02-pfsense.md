# pfSense

## Purpose

pfSense is the central firewall, router, and security gateway for the Enterprise Home Lab.

Responsibilities:
- Route traffic between VLANs
- Protect the network with firewall rules
- Provide DHCP services
- Perform Network Address Translation (NAT)
- Support VPN access
- Act as the default gateway for all internal networks

## Hardware

| Item | Value |
|------|-------|
| Hostname | fw01 |
| Domain | lab.home |
| Device | Fanless Mini PC |
| CPU | Intel Celeron J6413 |
| Memory | 8 GB RAM |
| Storage | 128 GB SSD |
| Physical Interfaces | 6 × Intel i226-V 2.5 GbE |
| Software | pfSense CE 2.8.1 |
| WAN Connection | DHCP from ISP Router |
| LAN Address | 10.0.10.1/24 |

## Design Principles

- Keep the network simple.
- Separate devices using VLANs.
- Use static IP addresses for infrastructure.
- Use DHCP for client devices.
- Document every configuration change.
- Create backups after major changes.

## Network Design 

### Topology

```text
Internet
    │
ISP Router
    │
fw01 (pfSense)
    │
sw01 (TP-Link TL-SG108PE)
    │
├── VLAN 10 - Management
├── VLAN 20 - Servers
├── VLAN 30 - Workstations
├── VLAN 40 - IoT
└── VLAN 50 - Guest
```

### Addressing Plan

| VLAN | Name | Network | Gateway |
|------|------|---------|---------|
| 10 | Management | 10.0.10.0/24 | 10.0.10.1 |
| 20 | Servers | 10.0.20.0/24 | 10.0.20.1 |
| 30 | Workstations | 10.0.30.0/24 | 10.0.30.1 |
| 40 | IoT | 10.0.40.0/24 | 10.0.40.1 |
| 50 | Guest | 10.0.50.0/24 | 10.0.50.1 |

## Installation

### Software:
- pfSense CE 2.8.1

### Installation Method:
- Fresh installation
- Factory default configuration

### Installation Status:
- pfSense installation completed
- Initial Setup Wizard completed
  
## Initial Setup Wizard
### General Settings

Hostname: fw01

Domain: lab.home

Primary DNS: (leave blank for now)

Secondary DNS: (leave blank)

Allow DNS Override: Disabled

### Time Configuration

Time Zone: America/Halifax

Time Server:
- 0.pool.ntp.org

### Admin Password

Changed from the default during setup.

## Interface Configuration

### WAN Configuration

#### Objective

Configure the WAN interface to connect to the upstream ISP router.

#### Configuration

| Setting | Value |
|---------|-------|
| Interface | WAN |
| Type | DHCP |
| MAC Address | Default |
| MTU | Default |
| MSS | Default |
| IPv6 | Disabled |
| Block Private Networks (RFC1918) | Disabled |
| Block Bogon Networks | Disabled |

#### Reason

The WAN interface receives its IPv4 address from the upstream ISP router using DHCP. Since the upstream router uses a private IP address, both RFC1918 and Bogon network blocking are disabled.

#### Verification

- WAN interface receives an IP address.
- pfSense has Internet connectivity.
- DNS resolution works.
  
### LAN Configuration

| Setting      | Value            |
| ------------ | ---------------- |
| Interface    | LAN              |
| Type         | Static           |
| IPv4 Address | 10.0.10.1/24     |
| IPv6         | Disabled         |
| DHCP         | Configured later |

#### Verification

- LAN interface is accessible at 10.0.10.1.
- pfSense WebGUI opens successfully.
  
## VLAN Configuration

### Purpose

Create separate networks for management, servers, workstations, IoT devices, and guests while allowing firewall rules to control communication between them.

### Planned VLANs

| VLAN | Name | Subnet | Purpose |
|------|------|--------|---------|
| 10 | Management | 10.0.10.0/24 | Network devices (pfSense, switch, APs) |
| 20 | Servers | 10.0.20.0/24 | Raspberry Pi, Windows Server, Docker |
| 30 | Workstations | 10.0.30.0/24 | PCs and laptops |
| 40 | IoT | 10.0.40.0/24 | Cameras, smart devices |
| 50 | Guest | 10.0.50.0/24 | Guest Wi-Fi |

## DHCP Configuration

## DNS Configuration

## Firewall Rules

## NAT Configuration

## Backup

## Troubleshooting

## Notes
