Corporate Office VLAN & Wireless Network — Cisco Packet Tracer

Project Overview

This project is a simulated corporate office network built in Cisco Packet Tracer.
The goal was to design a small business network that separates departments using VLANs while supporting both wired and wireless devices.

The network uses a Cisco 2911 router, a Cisco 2960 switch, VLAN segmentation, 802.1Q trunking, router-on-a-stick inter-VLAN routing, DHCP, departmental wireless access points, PCs, printers, laptops, tablets, and a smartphone.

This project helped me practice core networking concepts used in entry-level IT support and network administration roles.

Network Topology

The office is divided into three departments:

VLAN 10 — Admin / IT

VLAN 20 — Finance / HR

VLAN 30 — Customer Services / Reception

A Cisco 2960 switch provides Layer 2 connectivity and VLAN separation.

The switch connects to a Cisco 2911 router through an 802.1Q trunk.
The router uses subinterfaces on GigabitEthernet0/0 to provide a default gateway and inter-VLAN routing for each department.

Devices Used

Device Type

Quantity

Cisco 2911 Router

1

Cisco 2960-24TT Switch

1

Wireless Access Points

3

Desktop PCs

3

Printers

3

Laptops

4

Tablets

2

Smartphone

1

The Packet Tracer project contains 18 active network devices plus a Packet Tracer power-distribution object.

VLAN and IP Addressing Plan

The 192.168.1.0/24 network was subnetted into /26 networks.

VLAN

Department

Network

Default Gateway

Usable Host Range

10

Admin / IT

192.168.1.0/26

192.168.1.1

192.168.1.1 - 192.168.1.62

20

Finance / HR

192.168.1.64/26

192.168.1.65

192.168.1.65 - 192.168.1.126

30

Customer Services / Reception

192.168.1.128/26

192.168.1.129

192.168.1.129 - 192.168.1.190

Each /26 subnet provides up to 62 usable IPv4 addresses.

Router-on-a-Stick

The router is connected to the switch using a trunk link.

Router subinterfaces:

GigabitEthernet0/0.10
VLAN 10
Gateway: 192.168.1.1/26

GigabitEthernet0/0.20
VLAN 20
Gateway: 192.168.1.65/26

GigabitEthernet0/0.30
VLAN 30
Gateway: 192.168.1.129/26

802.1Q encapsulation is used on each router subinterface.

This allows devices in different VLANs to communicate through the router while keeping each department in its own Layer 2 broadcast domain.

Switch Port Assignment

The switch uses FastEthernet0/1 as the trunk connection to the router.

VLAN 10 — Admin / IT

Fa0/2 — PC

Fa0/3 — Printer

Fa0/4 — Admin wireless access point

VLAN 20 — Finance / HR

Fa0/5 — PC

Fa0/6 — Printer

Fa0/7 — Finance wireless access point

VLAN 30 — Customer Services / Reception

Fa0/8 — PC

Fa0/9 — Printer

Fa0/10 — Customer Services wireless access point

DHCP Configuration

The Cisco 2911 router acts as the DHCP server for all three departments.

Three DHCP pools are configured:

Admin-pool
Finance-pool
Customer_services-pool

Each pool assigns clients an address from the correct /26 subnet and provides the VLAN gateway.

Examples of wireless DHCP assignments found in the completed simulation include:

Admin laptop — 192.168.1.4

Admin smartphone — 192.168.1.5

Finance tablet — 192.168.1.68

Finance laptop — 192.168.1.69

Finance laptop — 192.168.1.70

Customer Services laptop — 192.168.1.130

Customer Services tablet — 192.168.1.131

Wireless Network Design

Each department has its own access point and SSID.

Department

SSID

VLAN

Admin / IT

Admin

10

Finance / HR

Finance

20

Customer Services / Reception

Customer services

30

The wireless networks are password protected with separate pre-shared keys.

Wireless devices connect to their department's access point and receive addressing from the same DHCP pool as wired devices in that VLAN.

Security note: The .pkt lab file contains the simulated wireless credentials. Do not reuse real-world passwords in a public Packet Tracer project.

Department Device Groups

Admin / IT

Desktop PC

Network printer

Wireless access point

Laptop

Smartphone

Finance / HR

Desktop PC

Network printer

Wireless access point

Multiple laptops

Tablet

Customer Services / Reception

Desktop PC

Network printer

Wireless access point

Laptop

Tablet

Networking Concepts Practiced

This project demonstrates hands-on practice with:

Cisco Packet Tracer

IPv4 addressing

IPv4 subnetting

/26 subnet design

VLAN creation

VLAN access-port assignment

802.1Q trunking

Router-on-a-stick

Router subinterfaces

Inter-VLAN routing

DHCP pools

Default gateways

Wired LAN connectivity

Wireless LAN configuration

Departmental network segmentation

Cisco IOS CLI configuration

Basic network troubleshooting

Useful Verification Commands

Commands used to verify or troubleshoot the network include:

show vlan brief
show interfaces trunk
show ip interface brief
show ip route
show ip dhcp binding
show running-config
show mac address-table

Client-side testing can be performed with:

ipconfig
ping <default-gateway>
ping <device-in-another-vlan>

What I Learned

Building this lab helped me better understand how a business can logically divide one physical network into multiple departmental networks.

I practiced how switches assign traffic to VLANs, how an 802.1Q trunk carries multiple VLANs over one link, and how a router can use subinterfaces to route between those VLANs.

I also learned how DHCP can centrally assign IP configuration to both wired and wireless users while keeping each department in the correct subnet.

Future Improvements

The current project focuses on VLANs, subnetting, DHCP, inter-VLAN routing, and departmental Wi-Fi.

Future versions can add:

Extended ACLs to restrict traffic between departments

Dedicated Guest Wi-Fi VLAN

SSH-based router and switch administration

Switch management SVI

Dedicated DNS server

DHCP excluded-address ranges

Descriptive VLAN names in the switch configuration

Port security

BPDU Guard and PortFast

DHCP snooping

Firewall

NAT/PAT

Internet/ISP simulation

Centralized servers

Logging and monitoring

Redundancy

These additions would turn the lab into a more complete secure small-business network.

Project File

The Cisco Packet Tracer .pkt file is included in this repository.

Open the project using Cisco Packet Tracer 8.2.1 or a compatible newer version.

Repository Structure

.
├── Project-1.pkt
└── README.md

Project Status

Completed — Version 1

The core VLAN, trunking, DHCP, wired, wireless, and inter-VLAN routing configuration is implemented.

The next version will focus on network security and access-control improvements.

Author

Hamza

Networking / IT Support Portfolio Project
