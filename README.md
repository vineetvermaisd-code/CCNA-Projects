# Multi-Branch Enterprise Network

I built this network in Cisco Packet Tracer to understand how multiple offices of a company can stay connected and communicate with each other.

The setup has three branches, each with separate departments and VLANs. All three branches are connected through WAN links, and OSPF is used to exchange routes between them.

### What I worked on

- Created separate VLANs for CS & Reception, IT/Admin, and HR/Finance.
- Planned IP addressing using VLSM.
- Configured inter-VLAN routing using Router-on-a-Stick.
- Connected the branches through WAN links.
- Configured OSPF (Area 0) for routing between branches.
- Used DHCP for automatic IP assignment.
- Configured NAT Overload (PAT) for external network access.
- Set up a DNS and HTTP server to simulate Internet access.

### Tools & Technologies

Cisco Packet Tracer | IPv4 | VLSM | VLAN | 802.1Q | OSPF | DHCP | DNS | HTTP | NAT/PAT

### About the Lab

The project includes a simulated ISP network and an external web server. It is a hands-on lab focused on understanding enterprise networking, routing, and connectivity between multiple locations.

**Tool:** Cisco Packet Tracer
