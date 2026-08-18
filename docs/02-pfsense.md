---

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
### Physical Installation Requirements

The initial pfSense installation and console configuration were completed directly on the firewall mini PC.

Required equipment:

* Monitor connected to the mini PC
* USB keyboard connected to the mini PC
* pfSense installation media
* Network cables for WAN and LAN

The monitor and keyboard were required to:

* Install pfSense
* View the console menu
* Assign physical network interfaces
* Configure the initial LAN address
* Confirm that pfSense started successfully

After the LAN interface and WebGUI were configured, most administration could be completed remotely through the pfSense WebGUI.

### Initial Interface Assignment

During the initial console setup, the physical interfaces were assigned as follows:

| pfSense Interface | Physical Interface | Purpose                                               |
| ----------------- | ------------------ | ----------------------------------------------------- |
| WAN               | igc0               | Connection to the upstream ISP router                 |
| LAN               | igc1               | Connection to the internal network and managed switch |

The pfSense console also provided the option to configure additional optional interfaces.

Optional interfaces were not assigned during the initial installation. They can be added later if dedicated physical ports are needed for services such as:

* Separate management network
* Dedicated server network
* Wireless access point
* DMZ
* High-availability synchronization
* Additional isolated networks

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

### Assigned VLAN Interfaces
| Interface | Parent | Tag | Interface IP | Subnet |
| :--- | :--- | :---: | :--- | :--- |
| **MGMT** | `igc1` | `10` | `10.0.10.1` | `/24` |
| **SERVERS** | `igc1` | `20` | `10.0.20.1` | `/24` |
| **WORKSTATIONS** | `igc1` | `30` | `10.0.30.1` | `/24` |
| **IOT** | `igc1` | `40` | `10.0.40.1` | `/24` |
| **GUEST** | `igc1` | `50` | `10.0.50.1` | `/24` |

## DHCP Pools
| Interface | Enabled | Dynamic IP Range |
| :--- | :---: | :--- |
| **MGMT (VLAN 10)** | Yes | `10.0.10.10` – `10.0.10.254` |
| **SERVERS (VLAN 20)** | Yes | `10.0.20.100` – `10.0.20.200` |
| **WORKSTATIONS (VLAN 30)** | Yes | `10.0.30.10` – `10.0.30.200` |
| **IOT (VLAN 40)** | Yes | `10.0.40.10` – `10.0.40.200` |
| **GUEST (VLAN 50)** | Yes | `10.0.50.10` – `10.0.50.200` |

## Firewall Aliases

### `Private_IPs` (RFC 1918 Networks)
* **Type:** Network(s)
* **Subnets Included:**
  * `10.0.0.0/8`
  * `172.16.0.0/12`
  * `192.168.0.0/16`
* **Purpose:** Defines all internal private network spaces to enforce isolation policies on IoT and Guest networks.

## Firewall Rules Summary

### MGMT (VLAN 10)
| Action | Interface | Protocol | Source | Destination | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Pass** | MGMT | Any | `MGMT subnets` | Any | Full outbound & Inter-VLAN management access |

### SERVERS (VLAN 20)
| Action | Interface | Protocol | Source | Destination | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Pass** | SERVERS | Any | `SERVERS subnets` | Any | Outbound internet and inter-VLAN access |

### WORKSTATIONS (VLAN 30)
| Action | Interface | Protocol | Source | Destination | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Pass** | WORKSTATIONS | Any | `WORKSTATIONS subnets` | Any | Outbound internet and inter-VLAN access |

### IOT (VLAN 40) - Isolated Network
| Order | Action | Interface | Protocol | Source | Destination | Description |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | **Block** | IOT | Any | `IOT subnets` | `Private_IPs` | Block access to internal private subnets |
| **2** | **Pass** | IOT | Any | `IOT subnets` | Any | Allow outbound internet traffic only |

### GUEST (VLAN 50) - Isolated Network
| Order | Action | Interface | Protocol | Source | Destination | Description |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | **Block** | GUEST | Any | `GUEST subnets` | `Private_IPs` | Block access to internal private subnets |
| **2** | **Pass** | GUEST | Any | `GUEST subnets` | Any | Allow outbound internet traffic only |
