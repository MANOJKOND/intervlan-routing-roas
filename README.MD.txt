VLAN Network Topology with Router-on-a-Stick (ROAS)

Project Overview:-
--------------------

This project demonstrates the implementation of VLANs (Virtual Local Area Networks) and inter-VLAN routing using the Router-on-a-Stick (ROAS) method. The goal was to segment network traffic by department and enable controlled communication between VLANs through a single router interface.

The design was built and tested using Cisco Packet Tracer.

### Departments and VLANs

| Department   | VLAN ID   | Subnet            | IP Range                       | Example Hosts    |
|--------------|----------|-----------------|------------------------------|-----------------------|
| DEVELOPMENT  | 10       | 192.168.1.0/26  | 192.168.1.1 – 192.168.1.62   | PC0, PC1, PC6, PC7    |
| OPERATIONS   | 20       | 192.168.1.64/26 | 192.168.1.65 – 192.168.1.126 | PC2, PC3, PC8, PC9    |
| TESTING      | 30       | 192.168.1.128/26| 192.168.1.129 – 192.168.1.190| PC4, PC5, PC10, PC11  |


Router-on-a-Stick configuration allows all VLANs to communicate via sub-interfaces on a single router interface using 802.1Q trunking.

Key Configurations
-------------------

VLAN Creation (on Switches):-

Switch(config)# vlan 10
Switch(config-vlan)# name DEVELOPMENT

Switch(config)# vlan 20
Switch(config-vlan)# name OPERATIONS

Switch(config)# vlan 30
Switch(config-vlan)# name TESTING

Assigning VLANs to Ports:-

Switch(config)# interface fa0/1
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan 10

Trunk Configuration:-

Switch(config)# interface g0/1
Switch(config-if)# switchport mode trunk
Switch(config-if)# switchport trunk encapsulation dot1q

Router-On-a-Stick Setup:-

Router(config)# interface g0/1.10
Router(config-subif)# encapsulation dot1Q 10
Router(config-subif)# ip address 192.168.1.1 255.255.255.192

Router(config)# interface g0/1.20
Router(config-subif)# encapsulation dot1Q 20
Router(config-subif)# ip address 192.168.1.65 255.255.255.192

Router(config)# interface g0/1.30
Router(config-subif)# encapsulation dot1Q 30
Router(config-subif)# ip address 192.168.1.129 255.255.255.192

Concepts Demonstrated:-
-----------------------

VLAN Segmentation for departmental isolation

Subnetting a /24 network into multiple /26 subnets

Inter-VLAN Routing using ROAS

Trunking with IEEE 802.1Q

Cisco Switch & Router configuration basics

Tools Used:-
-------------

Cisco Packet Tracer (Network simulation and testing)

Cisco IOS CLI (Switch & Router configuration)

























