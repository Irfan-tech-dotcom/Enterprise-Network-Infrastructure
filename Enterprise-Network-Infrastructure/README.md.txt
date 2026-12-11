# Enterprise Network Infrastructure

## Project Overview

Designed and implemented a simulated enterprise network using Cisco Packet Tracer to provide departmental communication, network security, centralized services and external network connectivity.

## Network Topology

![Enterprise Network Topology](Screenshots/Final_Network_Topology.png)

## Objectives

- Design a structured enterprise network.
- Separate departments using VLANs.
- Enable inter-VLAN communication.
- Automate IP address allocation.
- Implement departmental security.
- Provide internal and external website access.

## Technologies Used

- Cisco Packet Tracer
- Cisco IOS CLI
- VLAN and 802.1Q Trunking
- Router-on-a-Stick
- DHCP
- DNS and HTTP
- Extended Access Control Lists
- NAT and PAT
- Static and Default Routing

## Network Architecture

The network consists of 17 devices, including two routers, four switches, nine computers and two servers.

| Department | VLAN | Subnet |
|---|---|---|
| HR | 10 | 192.168.10.0/24 |
| Finance | 20 | 192.168.20.0/24 |
| IT | 30 | 192.168.30.0/24 |
| Server | 40 | 192.168.40.0/24 |

## Network Features

- Departmental network segmentation.
- Automatic IP address allocation using DHCP.
- Inter-VLAN routing using router subinterfaces.
- HR and Finance traffic isolation using extended ACLs.
- Centralized DNS and internal web hosting.
- Simulated internet connectivity using NAT Overload.

## Testing and Troubleshooting

- Verified network connectivity using ICMP.
- Resolved IP address overlap errors.
- Troubleshot external network connectivity.
- Verified NAT translations and routing tables.
- Tested internal and external websites.

## Project Outcome

Successfully implemented an enterprise network simulation demonstrating practical networking, configuration, security and troubleshooting skills.

## Author

Mohammed Irfan Ahamed
