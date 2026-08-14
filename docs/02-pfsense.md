---

### File: `docs/02-pfsense.md`

```markdown
# pfSense Configuration

## Purpose
pfSense is the central firewall, router, and security gateway for the Enterprise Home Lab.

### Responsibilities
* Route traffic between VLANs
* Protect the network with firewall rules
* Provide DHCP services
* Perform Network Address Translation (NAT)
* Support VPN access
* Act as the default gateway for all internal networks

## Hardware
| Item | Value |
| :--- | :--- |
| **Hostname** | `fw01` |
| **Domain** | `lab.home` |
| **Device** | Fanless Mini PC |
| **CPU** | Intel Celeron J6413 |
| **Memory** | 8 GB RAM |
| **Storage** | 128 GB SSD |
| **Physical Interfaces** | 6 × Intel i226-V 2.5 GbE |
| **Software** | pfSense CE 2.8.1 |
| **WAN Connection** | DHCP from ISP Router |
| **LAN Address** | `10.0.0.1/24` (Parent Interface) |
| **MGMT Address** | `10.0.10.1/24` (VLAN 10) |

## Base & Interface Setup

### Initial Interface Assignment
* **WAN Interface:** `igc0` (Connected to ISP Router)
* **LAN Interface:** `igc1` (Connected to Switch Port 8)

### WAN Configuration
| Setting | Value |
| :--- | :--- |
| **Interface** | WAN |
| **Physical Interface** | `igc0` |
| **Type** | DHCP |
| **MAC Address** | Default |
| **MTU / MSS** | Default |
| **IPv6** | Disabled |
| **Block Private Networks (RFC1918)** | Disabled |
| **Block Bogon Networks** | Disabled |

*Reason:* The WAN interface receives an IPv4 address from the upstream ISP router via DHCP (`192.168.2.x`). Both RFC1918 and Bogon network blocking are disabled to permit private upstream traffic.

### LAN Configuration
| Setting | Value |
| :--- | :--- |
| **Interface** | LAN |
| **Physical Interface** | `igc1` |
| **Type** | Static IPv4 |
| **IPv4 Address** | `10.0.0.1/24` |
| **IPv6** | Disabled |

### VLAN 10 (MGMT) Interface Configuration
| Setting | Value |
| :--- | :--- |
| **Parent Interface** | `LAN (igc1)` |
| **VLAN Tag** | `10` |
| **Description** | `MGMT` |
| **IPv4 Address** | `10.0.10.1/24` |

## DHCP Configuration (VLAN 10)
| Setting | Value |
| :--- | :--- |
| **Interface** | `MGMT` (VLAN 10) |
| **DHCP Server** | Enabled |
| **Subnet Range** | `10.0.10.10` – `10.0.10.254` |

## Firewall Rules

### VLAN 10 Rules
| Action | Interface | Address Family | Protocol | Source | Destination | Description |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Pass** | MGMT | IPv4 | Any | `MGMT subnets` | Any | Allow Management traffic outbound |
File: docs/03-switch.md
