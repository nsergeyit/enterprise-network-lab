
# Switch Configuration

## Switch Information
* **Device:** TP-Link TL-SG108PE (8-Port Gigabit Easy Smart Switch)
* **Hostname:** `sw01`
* **Management IP:** `10.0.10.2/24`
* **Management VLAN:** VLAN 10

## 802.1Q VLAN Membership
| Port | Connected Device | VLAN 1 (Default) | VLAN 10 (MGMT) | PVID |
| :---: | :--- | :---: | :---: | :---: |
| **Port 7** | Admin Laptop | Removed / None | Untagged | `10` |
| **Port 8** | pfSense (`igc1`) | Untagged | Tagged | `1` |

## Configuration Notes
* **Port 8 (Trunk Port):** Configured as a trunk port to pfSense. Passes untagged VLAN 1 traffic and tagged VLAN 10 traffic.
* **Port 7 (Access Port):** Assigned as an access port for VLAN 10. Untagged membership is assigned to VLAN 10 and the **PVID** is set to `10` to tag untagged incoming traffic from client devices.
