# Networking-Project
IP Addressing and VLSM Network Plan ,DHCP Server Configuration, DNS and Web Server Deployment, OSPF Dynamic Routing Configuration, VLAN Architecture and Traffic Isolation , NAT-PAT Edge Configuration.

1. IP Addressing and VLSM Network Plan
Assigned Base IPv4 Block(CIDR)- 10.110.0.0/23
Core LAN Host Sizes (Router 1 to 6)- R1: 55, R2: 35, R3: 20, R4: 14, R5: 7, R6: 7
Core Router-to-Router Link Size- 4
VLAN IDs & Host Sizes- VLAN 5 (35), VLAN 15 (20), VLAN 25 (10)
NAT Router LAN Host Size- 30 Hosts

The VLSM plan starts from 10.110.0.0/23 and allocates the largest LANs first./26 provides 62 usable addresses ,/27 provides 30 ,/28 provides 14 .

The project explains how different networking technologies can work jointly to generate a working multi-router network. VLSM successfully utilizes IP addresses by using different subnet sizes according to the network requirements, thus reducing the wastage of IP addresses. DHCP provides an IP configuration to PCs, DNS allows users to access services using domain names instead of IP addresses. Web Servers demonstrate how the application layer can communicate using HTTP.
OSPF gives dynamic routing between the 6 core routers by automatically sharing routing information and changing routing tables. VLAN are used to sensibly split segments of a network. NAT-PAT allows multiple internal hosts to share one external IP address. Successful testing of DHCP, DNS, Web access, OSPF, VLAN and NAT-PAT show how these technologies can be integrated to build a complete and reliable network architecture.
