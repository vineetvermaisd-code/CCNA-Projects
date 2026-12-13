# Multi-Branch Enterprise Network

A Cisco Packet Tracer project where I designed and configured a multi-branch enterprise network with centralized connectivity between three branch offices.

## Project Overview

The network consists of three branches, each having separate departments and VLANs. All branches are interconnected using WAN links, with OSPF handling dynamic routing.

A central router provides connectivity to a simulated ISP network using NAT/PAT.

## Key Features

- Three interconnected branch networks.
- VLAN segmentation for CS & Reception, IT/Admin, and HR & Finance.
- VLSM-based IP addressing.
- Inter-VLAN routing using Router-on-a-Stick.
- OSPF dynamic routing (Area 0).
- DHCP for automatic IP allocation.
- NAT Overload (PAT) for shared external access.
- DNS and HTTP services using a simulated Internet Server.

## Technologies Used

Cisco Packet Tracer, VLAN, 802.1Q, IPv4, VLSM, OSPF, DHCP, DNS, HTTP, NAT/PAT, and WAN routing.

## Learning Outcomes

This project helped me understand enterprise network design, inter-branch communication, dynamic routing, IP address management, NAT configuration, and network troubleshooting.

## Project Status

Core network configuration and primary ISP connectivity have been implemented and tested in Cisco Packet Tracer.

*Note: The ISP and Internet Server are simulated within Packet Tracer.*
