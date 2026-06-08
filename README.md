# TechBridge Solutions Inc. — Enterprise Network Documentation

> **Networking Capstone Project**
> Polytechnic University of the Philippines
> BSIT — Networking Concentration

---

## Table of Contents

1. [Company Profile](#1-company-profile)
2. [Network Overview](#2-network-overview)
3. [Network Topology](#3-network-topology)
4. [VLAN Design](#4-vlan-design)
5. [IP Addressing & VLSM](#5-ip-addressing--vlsm)
6. [Server Assignments](#6-server-assignments)
7. [WAN & Point-to-Point Links](#7-wan--point-to-point-links)
8. [Subnet Size Justification](#8-subnet-size-justification)
9. [Device List](#9-device-list)
10. [Cable Assignments](#10-cable-assignments)
11. [Security Design](#11-security-design)
12. [High Availability Design](#12-high-availability-design)
13. [IOS Configuration](#13-ios-configuration)
14. [Test Plan](#14-test-plan)

---

## 1. Company Profile

**Company Name:** TechBridge Solutions Inc.
**Industry:** Information Technology Services & Consultancy
**Location:** Rockwell Business Center, Makati City, Metro Manila, Philippines
**Founded:** March 14, 2011
**Total Employees:** 150+

### History

TechBridge Solutions Inc. was established in 2011 by three PUP Information Technology graduates — Rafael Montoya, Clarisse Delacruz, and Jerome Aquino. Starting as a 12-person startup in Ortigas, the company has grown into a full-scale IT organization serving over 200 active corporate clients across various industries including banking, retail, healthcare, and government.

### Mission

To deliver reliable, secure, and scalable information technology solutions that empower Philippine businesses to operate efficiently, adapt to change, and grow with confidence in an increasingly connected world.

### Vision

To be the most trusted IT infrastructure partner for enterprises in Southeast Asia, known for technical excellence, innovation, and a deep commitment to client success.

### Organizational Structure

| Department | Head | Employees | VLAN |
|---|---|---|---|
| IT Infrastructure & Operations | Jerome Aquino | 30 | VLAN 10 |
| Human Resources & Payroll | Maria Santos | 25 | VLAN 20 |
| Sales & Marketing | Clarisse Delacruz | 40 | VLAN 30 |
| Business Operations | Kevin Lim | 35 | VLAN 40 |
| Executive & Administration | Rafael Montoya | 20 | VLAN 50 |
| Guest Users | — | 10 | VLAN 60 |
| **Total** | | **160** | |

---

## 2. Network Overview

TechBridge Solutions Inc. required a redesigned enterprise network to support its growing workforce of 150+ employees across five departments, plus guest users. The network was designed and implemented as a proof-of-concept using Cisco Packet Tracer.

### Key Design Requirements

- Proper network segmentation per department using VLANs
- Dedicated and restricted guest network — FTP access only
- Centralized IP address management via DHCP server
- High availability through HSRP and redundant links
- Secure remote device management via SSH
- Scalable design to accommodate future growth
- Isolated server VLAN for DHCP, FTP, and DNS servers

### Technologies Used

| Technology | Purpose |
|---|---|
| VLANs | Network segmentation per department |
| OSPF | Dynamic routing between all subnets |
| HSRP | Gateway redundancy and high availability |
| Rapid-PVST+ | Spanning Tree loop prevention |
| ACL | Guest network traffic restriction |
| DHCP | Centralized dynamic IP assignment |
| SSH | Secure remote device management |
| Port Security | Limit one device per access port |

---

## 3. Network Topology

```
                        Internet / ISP
                              |
                         ISP-Router
                        /           \
                      R1             R2
                (Active HSRP)   (Standby HSRP)
                      |               |
                   L3-SW1 --------- L3-SW2
                (Distribution)   (Distribution)
               /    |    |    \        |    |    \
           SW-IT SW-HR SW-Sales SW-Guest SW-Servers SW-Ops SW-Exec
             |     |     |       |         |    |    |       |
           PCs    PCs   PCs    PCs        DHCP FTP  DNS     PCs
```

### Tier Description

| Tier | Devices | Role |
|---|---|---|
| Internet | ISP-Router | Simulates internet gateway |
| Core | R1, R2 | WAN termination, HSRP, OSPF |
| Distribution | L3-SW1, L3-SW2 | Inter-VLAN routing, SVI gateways, STP root |
| Access | SW-IT, SW-HR, SW-Sales, SW-Guest, SW-Servers, SW-Ops, SW-Exec | End device connectivity, VLAN assignment |
| End Devices | PCs, Servers | User workstations and infrastructure servers |

---

## 4. VLAN Design

| VLAN ID | VLAN Name | Department | Users |
|---|---|---|---|
| VLAN 10 | IT_Dept | IT Infrastructure | 30 |
| VLAN 20 | HR_Payroll | HR & Payroll | 25 |
| VLAN 30 | Sales_Mktg | Sales & Marketing | 40 |
| VLAN 40 | Operations | Business Operations | 35 |
| VLAN 50 | Executive | Executive & Admin | 20 |
| VLAN 60 | Guest_Net | Guest Users | 10 |
| VLAN 80 | Server_VLAN | Servers only | 3 devices |
| VLAN 99 | Management | Device management | 9 devices |

> **Note:** VLAN 99 is a management-only VLAN. No physical access port is assigned to it. Every network device (routers and switches) has a static management IP on VLAN 99 for SSH access. No end users are assigned to this VLAN.

---

## 5. IP Addressing & VLSM

**Base Network:** 192.168.0.0/16 (individual /24s per VLAN)

### VLAN 10 — IT Department (/26)

| Field | Value |
|---|---|
| Network Address | 192.168.10.0 |
| Subnet Mask | 255.255.255.192 |
| CIDR | /26 |
| Gateway (HSRP Virtual IP) | 192.168.10.1 |
| R1 (L3-SW1) IP | 192.168.10.2 |
| R2 (L3-SW2) IP | 192.168.10.3 |
| DHCP Range | 192.168.10.10 – 192.168.10.62 |
| Broadcast | 192.168.10.63 |
| Max Hosts | 62 |

### VLAN 20 — HR & Payroll (/27)

| Field | Value |
|---|---|
| Network Address | 192.168.20.0 |
| Subnet Mask | 255.255.255.224 |
| CIDR | /27 |
| Gateway (HSRP Virtual IP) | 192.168.20.1 |
| R1 (L3-SW1) IP | 192.168.20.2 |
| R2 (L3-SW2) IP | 192.168.20.3 |
| DHCP Range | 192.168.20.10 – 192.168.20.30 |
| Broadcast | 192.168.20.31 |
| Max Hosts | 30 |

### VLAN 30 — Sales & Marketing (/26)

| Field | Value |
|---|---|
| Network Address | 192.168.30.0 |
| Subnet Mask | 255.255.255.192 |
| CIDR | /26 |
| Gateway (HSRP Virtual IP) | 192.168.30.1 |
| R1 (L3-SW1) IP | 192.168.30.2 |
| R2 (L3-SW2) IP | 192.168.30.3 |
| DHCP Range | 192.168.30.10 – 192.168.30.62 |
| Broadcast | 192.168.30.63 |
| Max Hosts | 62 |

### VLAN 40 — Business Operations (/26)

| Field | Value |
|---|---|
| Network Address | 192.168.40.0 |
| Subnet Mask | 255.255.255.192 |
| CIDR | /26 |
| Gateway (HSRP Virtual IP) | 192.168.40.1 |
| R1 (L3-SW1) IP | 192.168.40.2 |
| R2 (L3-SW2) IP | 192.168.40.3 |
| DHCP Range | 192.168.40.10 – 192.168.40.62 |
| Broadcast | 192.168.40.63 |
| Max Hosts | 62 |

### VLAN 50 — Executive & Administration (/27)

| Field | Value |
|---|---|
| Network Address | 192.168.50.0 |
| Subnet Mask | 255.255.255.224 |
| CIDR | /27 |
| Gateway (HSRP Virtual IP) | 192.168.50.1 |
| R1 (L3-SW1) IP | 192.168.50.2 |
| R2 (L3-SW2) IP | 192.168.50.3 |
| DHCP Range | 192.168.50.10 – 192.168.50.30 |
| Broadcast | 192.168.50.31 |
| Max Hosts | 30 |

### VLAN 60 — Guest Network (/28)

| Field | Value |
|---|---|
| Network Address | 192.168.60.0 |
| Subnet Mask | 255.255.255.240 |
| CIDR | /28 |
| Gateway (HSRP Virtual IP) | 192.168.60.1 |
| R1 (L3-SW1) IP | 192.168.60.2 |
| R2 (L3-SW2) IP | 192.168.60.3 |
| DHCP Range | 192.168.60.10 – 192.168.60.14 |
| Broadcast | 192.168.60.15 |
| Max Hosts | 14 |

> **ACL Restriction:** Guest VLAN can only access the FTP server (192.168.80.2) on ports 21 and 20. All other LAN access is blocked.

### VLAN 80 — Server VLAN (/29)

| Field | Value |
|---|---|
| Network Address | 192.168.80.0 |
| Subnet Mask | 255.255.255.248 |
| CIDR | /29 |
| Gateway (L3-SW1 SVI) | 192.168.80.4 |
| DHCP Range | None — static only |
| Broadcast | 192.168.80.7 |
| Max Hosts | 6 |

> **Note:** VLAN 80 does not use HSRP. A single SVI gateway at 192.168.80.4 is sufficient since all servers use static IPs and do not require seamless gateway failover.

### VLAN 99 — Management (/28)

| Field | Value |
|---|---|
| Network Address | 192.168.99.0 |
| Subnet Mask | 255.255.255.240 |
| CIDR | /28 |
| Gateway (HSRP Virtual IP) | 192.168.99.1 |
| R1 (L3-SW1) IP | 192.168.99.2 |
| R2 (L3-SW2) IP | 192.168.99.3 |
| DHCP Range | None — static only |
| Broadcast | 192.168.99.15 |
| Max Hosts | 14 |

#### Management IP Assignments

| Device | IP Address |
|---|---|
| HSRP Virtual IP | 192.168.99.1 |
| R1 | 192.168.99.2 |
| R2 | 192.168.99.3 |
| L3-SW1 | 192.168.99.4 |
| L3-SW2 | 192.168.99.5 |
| SW-IT | 192.168.99.6 |
| SW-HR | 192.168.99.7 |
| SW-Sales | 192.168.99.8 |
| SW-Ops | 192.168.99.9 |
| SW-Exec | 192.168.99.10 |
| SW-Guest | 192.168.99.11 |
| SW-Servers | 192.168.99.12 |

---

## 6. Server Assignments

All servers are statically assigned in VLAN 80 (Server_VLAN).

| Server | Purpose | IP Address | Subnet Mask | Gateway |
|---|---|---|---|---|
| DHCP-Server | Assigns IPs to all VLANs | 192.168.80.1 | 255.255.255.248 | 192.168.80.4 |
| FTP-Server | Guest network can access this only | 192.168.80.2 | 255.255.255.248 | 192.168.80.4 |
| DNS-Server | Resolves internal hostnames | 192.168.80.3 | 255.255.255.248 | 192.168.80.4 |

### DHCP Pools

| Pool Name | Default Gateway | DNS Server | Start IP | Subnet Mask | Max Users |
|---|---|---|---|---|---|
| VLAN10_IT | 192.168.10.1 | 192.168.80.3 | 192.168.10.10 | 255.255.255.192 | 50 |
| VLAN20_HR | 192.168.20.1 | 192.168.80.3 | 192.168.20.10 | 255.255.255.224 | 21 |
| VLAN30_Sales | 192.168.30.1 | 192.168.80.3 | 192.168.30.10 | 255.255.255.192 | 53 |
| VLAN40_Ops | 192.168.40.1 | 192.168.80.3 | 192.168.40.10 | 255.255.255.192 | 53 |
| VLAN50_Exec | 192.168.50.1 | 192.168.80.3 | 192.168.50.10 | 255.255.255.224 | 21 |
| VLAN60_Guest | 192.168.60.1 | 192.168.80.3 | 192.168.60.10 | 255.255.255.240 | 5 |

---

## 7. WAN & Point-to-Point Links

| Link | Purpose | Network | CIDR | Subnet Mask | Device A IP | Device B IP | Broadcast |
|---|---|---|---|---|---|---|---|
| R1 ↔ ISP | Internet uplink (R1 side) | 203.0.113.0 | /30 | 255.255.255.252 | 203.0.113.2 (R1) | 203.0.113.1 (ISP) | 203.0.113.3 |
| R2 ↔ ISP | Internet uplink (R2 side) | 203.0.113.4 | /30 | 255.255.255.252 | 203.0.113.6 (R2) | 203.0.113.5 (ISP) | 203.0.113.7 |
| R1 ↔ R2 | Router interconnect | 10.0.0.0 | /30 | 255.255.255.252 | 10.0.0.1 (R1) | 10.0.0.2 (R2) | 10.0.0.3 |
| R1 ↔ L3-SW1 | Core to distribution | 192.168.1.0 | /30 | 255.255.255.252 | 192.168.1.1 (R1) | 192.168.1.2 (L3-SW1) | 192.168.1.3 |
| R2 ↔ L3-SW2 | Core to distribution | 192.168.2.0 | /30 | 255.255.255.252 | 192.168.2.1 (R2) | 192.168.2.2 (L3-SW2) | 192.168.2.3 |

> **/30 is used for all point-to-point links** because it provides exactly 2 usable host addresses — one per end of the link. No addresses are wasted.

---

## 8. Subnet Size Justification

| VLAN | Users | Subnet | Max Hosts | Spare | Justification |
|---|---|---|---|---|---|
| VLAN 10 | 30 | /26 | 62 | 32 | Room for device and staff growth |
| VLAN 20 | 25 | /27 | 30 | 5 | Tight but HR rarely adds users |
| VLAN 30 | 40 | /26 | 62 | 22 | Sales grows fast and needs headroom |
| VLAN 40 | 35 | /26 | 62 | 27 | Operations may expand |
| VLAN 50 | 20 | /27 | 30 | 10 | Executive count is fixed |
| VLAN 60 | 10 | /28 | 14 | 4 | Guests are limited by policy |
| VLAN 80 | 3 devices | /29 | 6 | 3 | Only 3 servers with static IPs, single SVI gateway |
| VLAN 99 | 9 devices | /28 | 14 | 2 | Covers all 9 network devices with room for future additions |

---

## 9. Device List

### Routers

| Hostname | PT Model | Role |
|---|---|---|
| ISP-Router | Cisco 2911 | Simulated ISP gateway |
| R1 | Cisco 2911 | Active HSRP router, WAN uplink |
| R2 | Cisco 2911 | Standby HSRP router, WAN uplink |

> All routers require the **HWIC-2T** module for serial ports.

### Layer 3 Switches — Distribution

| Hostname | PT Model | Role |
|---|---|---|
| L3-SW1 | Cisco 3650-24PS | Primary distribution, STP root, HSRP Active |
| L3-SW2 | Cisco 3650-24PS | Redundant distribution, STP backup, HSRP Standby |

### Layer 2 Switches — Access

| Hostname | PT Model | VLAN Served |
|---|---|---|
| SW-IT | Cisco 2960-24TT | VLAN 10 |
| SW-HR | Cisco 2960-24TT | VLAN 20 |
| SW-Sales | Cisco 2960-24TT | VLAN 30 |
| SW-Guest | Cisco 2960-24TT | VLAN 60 |
| SW-Servers | Cisco 2960-24TT | VLAN 80 |
| SW-Ops | Cisco 2960-24TT | VLAN 40 |
| SW-Exec | Cisco 2960-24TT | VLAN 50 |

### Servers

| Hostname | PT Model | Service | VLAN |
|---|---|---|---|
| DHCP-Server | Server-PT | DHCP | VLAN 80 |
| FTP-Server | Server-PT | FTP | VLAN 80 |
| DNS-Server | Server-PT | DNS | VLAN 80 |

### End Devices

| Hostname | PT Model | VLAN | Purpose |
|---|---|---|---|
| PC-IT | PC-PT | VLAN 10 | IT dept test device |
| PC-Admin | PC-PT | VLAN 10 | Network admin, SSH access |
| PC-HR | PC-PT | VLAN 20 | HR dept test device |
| PC-Sales | PC-PT | VLAN 30 | Sales dept test device |
| PC-Guest | PC-PT | VLAN 60 | Guest network test device |
| PC-Ops | PC-PT | VLAN 40 | Operations test device |
| PC-Exec | PC-PT | VLAN 50 | Executive test device |

**Total devices: 22**

---

## 10. Cable Assignments

### WAN Links

| Cable Type | From | Port | To | Port |
|---|---|---|---|---|
| Serial DCE | ISP-Router | Se0/0/0 | R1 | Se0/0/0 |
| Serial DCE | ISP-Router | Se0/0/1 | R2 | Se0/0/0 |
| Serial DCE | R1 | Se0/0/1 | R2 | Se0/0/1 |

### Core to Distribution

| Cable Type | From | Port | To | Port |
|---|---|---|---|---|
| Copper crossover | R1 | Gi0/0 | L3-SW1 | Gi1/0/1 |
| Copper crossover | R2 | Gi0/0 | L3-SW2 | Gi1/0/1 |

### Inter-Distribution Trunk

| Cable Type | From | Port | To | Port |
|---|---|---|---|---|
| Copper crossover | L3-SW1 | Gi1/0/2 | L3-SW2 | Gi1/0/2 |

### L3-SW1 to Access Switches

| Cable Type | From | Port | To | Port |
|---|---|---|---|---|
| Copper crossover | L3-SW1 | Gi1/0/3 | SW-IT | Gi0/1 |
| Copper crossover | L3-SW1 | Gi1/0/4 | SW-HR | Gi0/1 |
| Copper crossover | L3-SW1 | Gi1/0/5 | SW-Sales | Gi0/1 |
| Copper crossover | L3-SW1 | Gi1/0/6 | SW-Guest | Gi0/1 |

### L3-SW2 to Access Switches

| Cable Type | From | Port | To | Port |
|---|---|---|---|---|
| Copper crossover | L3-SW2 | Gi1/0/3 | SW-Servers | Gi0/1 |
| Copper crossover | L3-SW2 | Gi1/0/4 | SW-Ops | Gi0/1 |
| Copper crossover | L3-SW2 | Gi1/0/5 | SW-Exec | Gi0/1 |

### Access Switches to End Devices

| Cable Type | From | Port | To | Port |
|---|---|---|---|---|
| Copper straight-through | SW-IT | Fa0/1 | PC-IT | Fa0 |
| Copper straight-through | SW-IT | Fa0/2 | PC-Admin | Fa0 |
| Copper straight-through | SW-HR | Fa0/1 | PC-HR | Fa0 |
| Copper straight-through | SW-Sales | Fa0/1 | PC-Sales | Fa0 |
| Copper straight-through | SW-Guest | Fa0/1 | PC-Guest | Fa0 |
| Copper straight-through | SW-Ops | Fa0/1 | PC-Ops | Fa0 |
| Copper straight-through | SW-Exec | Fa0/1 | PC-Exec | Fa0 |
| Copper straight-through | SW-Servers | Fa0/1 | DHCP-Server | Fa0 |
| Copper straight-through | SW-Servers | Fa0/2 | FTP-Server | Fa0 |
| Copper straight-through | SW-Servers | Fa0/3 | DNS-Server | Fa0 |

**Total cables: 21**

---

## 11. Security Design

### Guest Network ACL

Guest users (VLAN 60) are restricted to FTP access only. All other LAN access is denied.

```
ip access-list extended GUEST_POLICY
 permit tcp 192.168.60.0 0.0.0.15 host 192.168.80.2 eq 21
 permit tcp 192.168.60.0 0.0.0.15 host 192.168.80.2 eq 20
 deny ip 192.168.60.0 0.0.0.15 192.168.0.0 0.0.255.255
 permit ip 192.168.60.0 0.0.0.15 any

interface vlan 60
 ip access-group GUEST_POLICY in
```

### SSH Configuration

All routers and switches are configured with SSH v2. Telnet is disabled.

```
ip domain-name techbridge.local
username admin secret Cisco123
crypto key generate rsa (1024 bits)
ip ssh version 2
line vty 0 4
 login local
 transport input ssh
```

### Port Security

Applied on all access switch ports connected to end user PCs.

```
switchport port-security
switchport port-security maximum 1
switchport port-security violation restrict
switchport port-security mac-address sticky
```

### Password Policy

```
enable secret Cisco123
service password-encryption
banner motd #Authorized Access Only - TechBridge Solutions Inc.#
```

### VLAN 99 Management Isolation

- No physical access port is ever assigned to VLAN 99
- All network devices have a static management IP on VLAN 99
- Access is only possible via SSH from authorized devices
- Protects device administration from regular user traffic

---

## 12. High Availability Design

### HSRP (Hot Standby Router Protocol)

Two distribution switches share a virtual gateway IP per VLAN. If L3-SW1 fails, L3-SW2 takes over automatically.

| Role | Device | Priority | Behavior |
|---|---|---|---|
| Active | L3-SW1 | 110 | Handles all traffic normally |
| Standby | L3-SW2 | 100 | Takes over if L3-SW1 fails |

- HSRP group number matches VLAN ID for easy tracking
- Preempt is enabled on L3-SW1 so it reclaims Active role after recovery
- Virtual IP (.1 of each subnet) is what all PCs use as their default gateway

### Rapid-PVST+ Spanning Tree

- Prevents switching loops on redundant inter-distribution trunk
- L3-SW1 is root bridge for all VLANs (priority 4096)
- L3-SW2 is backup root bridge (priority 8192)
- Rapid-PVST+ converges faster than standard STP

### Redundant Links

| Link | Purpose |
|---|---|
| L3-SW1 ↔ L3-SW2 trunk | Ensures all VLANs remain reachable if one uplink to a router fails |
| ISP → R1 and ISP → R2 | Two separate WAN uplinks for internet redundancy |
| R1 ↔ R2 serial link | Direct router interconnect for HSRP heartbeat and OSPF adjacency |

### OSPF Dynamic Routing

- All subnets are advertised via OSPF area 0
- If a link fails, OSPF recalculates paths automatically
- Default route is redistributed from routers to distribution switches

---

## 13. IOS Configuration

### ISP-Router

```
hostname ISP-Router
interface serial 0/0/0
 ip address 203.0.113.1 255.255.255.252
 clock rate 64000
 no shutdown
interface serial 0/0/1
 ip address 203.0.113.5 255.255.255.252
 clock rate 64000
 no shutdown
ip route 0.0.0.0 0.0.0.0 203.0.113.2
enable secret Cisco123
service password-encryption
banner motd #Authorized Access Only - TechBridge Solutions Inc.#
```

### R1

```
hostname R1
interface serial 0/0/0
 ip address 203.0.113.2 255.255.255.252
 no shutdown
interface serial 0/0/1
 ip address 10.0.0.1 255.255.255.252
 clock rate 64000
 no shutdown
interface gigabitEthernet 0/0
 no shutdown
router ospf 1
 network 203.0.113.0 0.0.0.3 area 0
 network 10.0.0.0 0.0.0.3 area 0
 default-information originate
ip route 0.0.0.0 0.0.0.0 203.0.113.1
ip domain-name techbridge.local
username admin secret Cisco123
crypto key generate rsa (1024)
ip ssh version 2
line vty 0 4
 login local
 transport input ssh
enable secret Cisco123
service password-encryption
banner motd #Authorized Access Only - TechBridge Solutions Inc.#
```

### R2

```
hostname R2
interface serial 0/0/0
 ip address 203.0.113.6 255.255.255.252
 no shutdown
interface serial 0/0/1
 ip address 10.0.0.2 255.255.255.252
 no shutdown
interface gigabitEthernet 0/0
 no shutdown
router ospf 1
 network 203.0.113.4 0.0.0.3 area 0
 network 10.0.0.0 0.0.0.3 area 0
 default-information originate
ip route 0.0.0.0 0.0.0.0 203.0.113.5
ip domain-name techbridge.local
username admin secret Cisco123
crypto key generate rsa (1024)
ip ssh version 2
line vty 0 4
 login local
 transport input ssh
enable secret Cisco123
service password-encryption
banner motd #Authorized Access Only - TechBridge Solutions Inc.#
```

### L3-SW1 (key configuration)

```
hostname L3-SW1
ip routing
! VLANs, SVIs, HSRP, OSPF, ACL, STP configured
! See full config in project .pkt file
spanning-tree mode rapid-pvst
spanning-tree vlan 10,20,30,40,50,60,80,99 priority 4096
ip route 0.0.0.0 0.0.0.0 192.168.1.1
```

### L3-SW2 (key configuration)

```
hostname L3-SW2
ip routing
! VLANs, SVIs, HSRP, OSPF configured
! See full config in project .pkt file
spanning-tree mode rapid-pvst
spanning-tree vlan 10,20,30,40,50,60,80,99 priority 8192
ip route 0.0.0.0 0.0.0.0 192.168.2.1
```

### Access Switches (common pattern)

```
hostname SW-[NAME]
vlan [ID]
 name [VLAN_NAME]
vlan 99
 name Management
interface gigabitEthernet 0/1
 switchport mode trunk
 switchport trunk allowed vlan all
interface fastEthernet 0/1
 switchport mode access
 switchport access vlan [ID]
 switchport port-security
 switchport port-security maximum 1
 switchport port-security violation restrict
 switchport port-security mac-address sticky
interface vlan 99
 ip address 192.168.99.[X] 255.255.255.240
ip default-gateway 192.168.99.1
spanning-tree mode rapid-pvst
ip ssh version 2
```

---

## 14. Test Plan

| Test # | Test Case | Expected Result | Verification Command |
|---|---|---|---|
| 1 | VLAN 10 DHCP | PC-IT gets 192.168.10.x address | `ipconfig` on PC-IT |
| 2 | VLAN 20 DHCP | PC-HR gets 192.168.20.x address | `ipconfig` on PC-HR |
| 3 | VLAN 30 DHCP | PC-Sales gets 192.168.30.x address | `ipconfig` on PC-Sales |
| 4 | VLAN 40 DHCP | PC-Ops gets 192.168.40.x address | `ipconfig` on PC-Ops |
| 5 | VLAN 50 DHCP | PC-Exec gets 192.168.50.x address | `ipconfig` on PC-Exec |
| 6 | VLAN 60 DHCP | PC-Guest gets 192.168.60.x address | `ipconfig` on PC-Guest |
| 7 | Inter-VLAN routing | PC-IT pings PC-HR | `ping 192.168.20.10` |
| 8 | Inter-VLAN routing | PC-IT pings PC-Sales | `ping 192.168.30.10` |
| 9 | Server reachability | PC-IT pings DHCP server | `ping 192.168.80.1` |
| 10 | Guest blocked from LAN | PC-Guest cannot ping PC-IT | `ping 192.168.10.10` — must fail |
| 11 | Guest FTP access | PC-Guest can reach FTP server | `ftp 192.168.80.2` — must succeed |
| 12 | HSRP active state | L3-SW1 shows as Active | `show standby brief` |
| 13 | HSRP failover | Shut L3-SW1 vlan 10, ping continues | Continuous ping from PC-IT |
| 14 | STP root bridge | L3-SW1 is root for all VLANs | `show spanning-tree summary` |
| 15 | SSH remote access | PC-Admin SSHs into SW-IT | `ssh -l admin 192.168.99.6` |
| 16 | Port security | Second PC on same port blocked | Connect second PC to Fa0/1 |
| 17 | OSPF routes | All subnets in routing table | `show ip route` on L3-SW1 |
| 18 | Default route | Gateway of last resort is set | `show ip route` — check S* entry |

---

## Credentials Reference

| Purpose | Username | Password |
|---|---|---|
| Enable secret | — | Cisco123 |
| Console access | — | Cisco123 |
| SSH login | admin | Cisco123 |

---

## Project Files

| File | Description |
|---|---|
| `TechBridge_Network.pkt` | Cisco Packet Tracer topology file |
| `TechBridge_Network_Documentation.md` | This document |
| `ip_addressing.pdf` | IP addressing and VLSM tables |

---

*TechBridge Solutions Inc. — Networking Capstone Project*
*Polytechnic University of the Philippines*
*BSIT Networking Concentration*
