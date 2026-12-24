# Cisco Packet Tracer Networking Lab — Multi-VLAN Home Network

A hands-on network simulation built in **Cisco Packet Tracer** demonstrating VLAN segmentation, inter-VLAN routing, DHCP, OSPF dynamic routing, and wireless security.

## Topology File
- `topologies/multi-vlan-home-network.pkt` — Complete Cisco Packet Tracer simulation

## Key Networking Concepts Demonstrated
- **VLAN Segmentation:** Isolates devices across separate broadcast domains (user, IoT, and management zones)
- **802.1Q Trunking & Inter-VLAN Routing:** Enables controlled communication between VLANs
- **OSPF Routing:** Dynamic routing protocol configuration and verification
- **DHCP Address Pools:** Automated IP assignment with conflict avoidance
- **Wireless Security:** Cisco WRT300N router configured with WPA2 security

## Repository Structure
- `topologies/` — Cisco Packet Tracer `.pkt` simulation file
- `screenshots/` — Topology diagrams and ping/connectivity verification captures
- `configs/` — CLI configuration snippets and verification outputs (`show vlan brief`, `show ip route`)
