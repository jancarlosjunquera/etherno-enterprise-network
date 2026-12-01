
# ETHERNO — Enterprise Network Infrastructure
## Network Topology

![ETHERNO Enterprise Network](network-topology.png)

## Project Overview

A multi-site enterprise network designed and implemented in Cisco Packet Tracer to demonstrate practical network engineering, administration, security, and troubleshooting skills.

The infrastructure consists of a headquarters in Miami, a branch office, and a simulated Internet service provider.

**Author:** Jan Carlos Junquera  
**Certifications:** Cisco CCNA | CompTIA Network+  
**Platform:** Cisco Packet Tracer

## Network Architecture

- 2 corporate sites
- 26 network devices and endpoints
- 8 unique VLAN IDs
- 3 OSPF areas
- Redundant Layer 3 infrastructure
- Centralized network services
- Simulated Internet connectivity

## Technologies Implemented

| Category | Technologies |
|---|---|
| Routing | Multi-Area OSPF, Inter-VLAN Routing |
| Switching | VLANs, 802.1Q Trunking, LACP EtherChannel |
| High Availability | HSRP, Rapid PVST+ |
| Network Services | DHCP, DHCP Relay, DNS, HTTP |
| Security | Extended ACLs, Port Security, BPDU Guard, DHCP Snooping |
| Internet Access | NAT/PAT |
| Administration | SSH v2, Management VLANs |

## VLAN and IP Addressing

| VLAN | Department | Subnet |
|---|---|---|
| 10 | IT | 10.10.10.0/24 |
| 20 | Human Resources | 10.10.20.0/24 |
| 30 | Finance | 10.10.30.0/24 |
| 40 | Sales | 10.10.40.0/24 |
| 50 | Servers | 10.10.50.0/24 |
| 60 | Branch Users | 10.20.60.0/24 |
| 99 | HQ Management | 10.10.99.0/24 |
| 99 | Branch Management | 10.20.99.0/24 |
| 999 | Native VLAN | No IP Address |

## Security Policies

- IT can initiate ICMP connectivity tests across departments.
- Other departments cannot initiate interdepartmental communication through the configured ACLs, except for explicitly permitted services.
- All user departments have access to DHCP, DNS, the corporate intranet, and simulated Internet services.
- Administrative SSH access is restricted to the IT subnet.
- Access ports are protected using Port Security and BPDU Guard.
- DHCP Snooping protects user access networks.

## High Availability

- HSRP provides redundant default gateways.
- Rapid PVST+ prevents Layer 2 loops.
- LACP EtherChannel provides link aggregation and redundancy.
- OSPF provides dynamic routing and alternative network paths.

## Troubleshooting

During implementation, several technical incidents were diagnosed and addressed:

- Native VLAN mismatch.
- LACP EtherChannel VLAN mask mismatch.
- DHCP address allocation failure at the branch office.
- OSPF default route installation failure.

## Validation

- Inter-VLAN connectivity
- Inter-site routing
- HSRP failover
- EtherChannel redundancy
- DHCP address allocation
- DNS resolution
- NAT/PAT connectivity
- ACL traffic filtering
- SSH access restrictions

## Disclaimer

This project is a simulated enterprise environment created for educational and professional portfolio purposes.
