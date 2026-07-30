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

## Hardware

| Item | Value |
|------|-------|
| Hostname | fw01 |
| Device | Fanless Mini PC |
| CPU | Intel Celeron J6412 |
| Memory | 8 GB RAM |
| Storage | 128 GB SSD |
| Network Interfaces | 6 × Intel i226-V 2.5 GbE |
| Software | pfSense CE 2.8.1 |

## Network Design

## Installation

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

Configuration Type: DHCP

Reason:
The WAN interface receives its IP address automatically from the ISP/home router.
## Interface Configuration

## VLAN Configuration

## DHCP Configuration

## DNS Configuration

## Firewall Rules

## NAT Configuration

## Backup

## Troubleshooting

## Notes
