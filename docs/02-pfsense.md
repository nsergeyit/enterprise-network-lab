# pfSense

## Purpose

pfSense is the central firewall and router for the home lab.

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
| Network Interfaces | 6 × Intel i226-V 2.5 GbE |
| Software | pfSense CE 2.8.1 |
| WAN Connection | DHCP from ISP Router |
| LAN Address | 10.0.10.1/24 |

## Network Design

### Topology

Internet
│
ISP Router
│
fw01 (pfSense)
│
sw01 (TP-Link TL-SG108PE)
│
├── VLAN 10 - Management
├── VLAN 20 - Workstations
├── VLAN 30 - IoT
└── VLAN 40 - Servers

### Addressing Plan

| VLAN | Name | Network | Gateway |
|------|------|---------|---------|
| 10 | Management | 10.0.10.0/24 | 10.0.10.1 |
| 20 | Workstations | 10.0.20.0/24 | 10.0.20.1 |
| 30 | IoT | 10.0.30.0/24 | 10.0.30.1 |
| 40 | Servers | 10.0.40.0/24 | 10.0.40.1 |

## Installation

### Software

- pfSense CE 2.8.1

### Installation Method

- Fresh installation
- Factory default configuration
- Initial Setup Wizard
  
## Initial Setup Wizard
### General Settings

Hostname: fw01

Domain: lab.local

Primary DNS: (leave blank for now)

Secondary DNS: (leave blank)

Allow DNS Override: Disabled

### Time Configuration

Time Zone: America/Halifax

Time Server:
- 0.pool.ntp.org

### Admin Password

Changed from the default during setup.

### WAN Configuration

#### Objective

Configure the WAN interface to connect to the upstream ISP router.

#### Configuration

| Setting | Value |
|---------|-------|
| Configuration Type | DHCP |
| MAC Address | Default |
| MTU | Default |
| MSS | Default |

#### Reason

The ISP router assigns an IP address to the pfSense WAN interface using DHCP. This simplifies management while allowing the upstream router to provide a consistent address using a DHCP reservation if desired.

#### Verification

- WAN interface receives an IP address.
- pfSense has Internet connectivity.
- DNS resolution works.
  
 Additional WAN Settings

| Setting | Value |
|---------|-------|
| Block RFC1918 Private Networks | Disabled |
| Block Bogon Networks | Disabled |

Reason:
The WAN interface is connected to an upstream home router that uses a private IP address.

### LAN Configuration

LAN Address: 10.0.10.1/24

## Interface Configuration

## VLAN Configuration
## Planned VLANs

| VLAN | Name | Subnet | Purpose |
|------|------|--------|---------|
| 10 | Management | 10.0.10.0/24 | Network devices (pfSense, switch, APs) |
| 20 | Servers | 10.0.20.0/24 | Raspberry Pi, Windows Server, Docker |
| 30 | Clients | 10.0.30.0/24 | PCs and laptops |
| 40 | IoT | 10.0.40.0/24 | Cameras, smart devices |
| 50 | Guest | 10.0.50.0/24 | Guest Wi-Fi |
| 60 | Voice | 10.0.60.0/24 | VoIP phones |
## DHCP Configuration

## DNS Configuration

## Firewall Rules

## NAT Configuration

## Backup

## Troubleshooting

## Notes
