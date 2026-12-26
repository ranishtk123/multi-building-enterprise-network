# Multi-Building Enterprise Network Design

## Project Overview

This project demonstrates the design and implementation of a multi-building enterprise network using Cisco Packet Tracer.

The network connects two separate buildings through a routed WAN connection. Each building has redundant multilayer switches, departmental VLANs, access switches, and a dedicated company server.

The design focuses on network segmentation, inter-VLAN communication, routing, high availability, centralized DHCP services, and Layer 2 security.

## Network Architecture

The enterprise network consists of two buildings:

### Building 1
- 1 Cisco 2911 Router (Router1)
- 2 Multilayer Switches (MLS1 and MLS2)
- 3 Access Switches
- Company Server 1
- Departmental VLANs:
  - VLAN 10 – Finance
  - VLAN 20 – Accounts
  - VLAN 30 – Sales
  - VLAN 500 – Server Network

### Building 2
- 1 Cisco 2911 Router (Router2)
- 2 Multilayer Switches (MLS3 and MLS4)
- 3 Access Switches
- Company Server 2
- Departmental VLANs:
  - VLAN 40 – Editing
  - VLAN 50 – Marketing
  - VLAN 60 – HR and Administration
  - VLAN 600 – Server Network

## Network Topology

The network uses a hierarchical design with multilayer switches providing inter-VLAN routing and redundant default gateways.

- Each building has two multilayer switches.
- Access switches connect departmental end devices.
- EtherChannel provides bundled links between multilayer switches.
- HSRP provides gateway redundancy.
- OSPF enables dynamic routing between buildings.
- A serial WAN connection connects the two building routers.

### Topology Diagram

![Enterprise Network Topology](Enterprise-network%20design.png)

## VLAN and IP Addressing

| VLAN | Department | Network | Default Gateway |
|---|---|---|---|
| 10 | Finance | 192.168.10.0/24 | 192.168.10.1 |
| 20 | Accounts | 192.168.20.0/24 | 192.168.20.1 |
| 30 | Sales | 192.168.30.0/24 | 192.168.30.1 |
| 500 | Server 1 | 192.168.100.0/24 | 192.168.100.1 |
| 40 | Editing | 192.168.73.0/24 | 192.168.73.1 |
| 50 | Marketing | 192.168.74.0/24 | 192.168.74.1 |
| 60 | HR and Administration | 192.168.75.0/24 | 192.168.75.1 |
| 600 | Server 2 | 192.168.110.0/24 | 192.168.110.1 |

## Technologies and Features Implemented

### Layer 2 Technologies
- VLAN creation and management
- Access and trunk port configuration
- 802.1Q trunking
- EtherChannel
- Rapid PVST+
- Port Security with sticky MAC address learning

### Layer 3 Technologies
- Inter-VLAN routing using multilayer switches
- OSPF dynamic routing
- Routed point-to-point links
- HSRP for default gateway redundancy

### Network Services
- DHCP service
- DHCP relay using IP helper-address
- Centralized DHCP services for departmental networks
- Dedicated server networks in both buildings

### Network Security
- DHCP Snooping
- Dynamic ARP Inspection (DAI)
- Port Security
- VLAN-based network segmentation

## Server Configuration

**Company Server 1**
- IP Address: 192.168.100.10
- Network: VLAN 500
- Role: Centralized DHCP server

**Company Server 2**
- IP Address: 192.168.110.10
- Network: VLAN 600
- Role: Dedicated server for Building 2

## Testing and Verification

The following connectivity and redundancy tests were performed:

- Verified communication between departmental VLANs.
- Tested connectivity between departments in different buildings.
- Verified communication between Company Server 1 and Company Server 2.
- Verified OSPF neighbor relationships and route learning.
- Tested HSRP failover between multilayer switches.
- Tested EtherChannel link redundancy.
- Verified DHCP Snooping and Dynamic ARP Inspection configuration.
- Verified Port Security and sticky MAC address learning.

### Key Test Results

| Test | Result |
|---|---|
| Inter-building departmental connectivity | Successful |
| Server 1 to Server 2 communication | Successful |
| OSPF route learning | Successful |
| HSRP failover | Successful |
| EtherChannel link redundancy | Successful |
| DHCP Snooping configuration | Verified on Finance switch |
| DAI configuration | Verified on Finance switch |
| Sticky MAC learning | Successful |
| Port Security violations | 0 |

## Skills Demonstrated

- Cisco Routing and Switching
- VLAN and Subnetting
- OSPF
- HSRP
- EtherChannel
- DHCP and DHCP Relay
- Network Troubleshooting
- Network Security Fundamentals
- Cisco Packet Tracer

## Project Files

- `Multi-Building Enterprise Network.pkt` – Cisco Packet Tracer project file
- `Enterprise-network design.png` – Network topology diagram
- `README.md` – Project documentation

## Conclusion

This project provided practical experience in designing, configuring, and troubleshooting a multi-building enterprise network.

It demonstrates how network segmentation, dynamic routing, redundancy, centralized services, and Layer 2 security can be combined to build a reliable enterprise network infrastructure.

**Tools Used:** Cisco Packet Tracer

**Project Type:** Enterprise Network Design and Implementation
