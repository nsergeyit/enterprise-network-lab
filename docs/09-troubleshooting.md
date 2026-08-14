# Troubleshooting Log

## 1. IP Subnet Overlap (LAN vs. VLAN 10)
* **Issue:** pfSense rejected assignment of `10.0.10.1/24` to VLAN 10 while the main LAN interface also shared the `10.0.10.x` network range.
* **Cause:** In pfSense, every physical or logical interface must occupy a separate, non-overlapping IP subnet.
* **Solution:** Reconfigured the parent LAN interface IP to `10.0.0.1/24` with a DHCP range of `10.0.0.10`–`10.0.0.200`. Assigned `10.0.10.1/24` strictly to the **MGMT (VLAN 10)** interface.

## 2. Laptop Not Getting VLAN 10 IP Address on Switch Port 7
* **Issue:** Laptop connected to Port 7 was not assigned an IP address in the `10.0.10.x` DHCP range.
* **Cause:** Although Port 7 was set as an untagged member of VLAN 10 in the switch's 802.1Q settings, its default Port VLAN ID (PVID) remained set to `1`.
* **Solution:** Changed Port 7's PVID to `10` in the TP-Link switch settings (**802.1Q VLAN PVID**). Re-enabled the network adapter on the laptop to receive a `10.0.10.x` lease via DHCP.

## 3. WebGUI Unreachable at `10.0.0.1` from VLAN 10
* **Issue:** Administration laptop on VLAN 10 (`10.0.10.x`) lost web interface access to pfSense at `10.0.0.1`.
* **Cause:** pfSense isolates interfaces and blocks cross-subnet/inter-VLAN traffic by default.
* **Solution:** Temporarily set a static IP on the laptop (`10.0.0.50`), logged into `10.0.0.1`, and created a firewall pass rule under **Firewall > Rules > MGMT** allowing `MGMT subnets` access to `Any` destination.
