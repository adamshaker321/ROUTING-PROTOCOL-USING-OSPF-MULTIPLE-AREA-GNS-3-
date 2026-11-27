# Multi-Area OSPF Routing Project | GNS3

## 📌 Project Overview

This project demonstrates the design, configuration, and implementation of a **Multi-Area OSPFv2 (Open Shortest Path First)** network using GNS3.

The network consists of 9 routers distributed across three OSPF areas (Area 0, Area 1, and Area 2), with each router connected to its own LAN.

The project focuses on implementing dynamic routing, establishing OSPF neighbor relationships, configuring Area Border Routers (ABRs), and testing network connectivity, redundancy, and routing convergence.

## 🏗️ Network Topology

The network is divided into three areas:

- **Area 0 (Backbone Area):** Contains 3 routers connected in a triangular topology.
- **Area 1:** Contains 3 routers connected in a triangular topology.
- **Area 2:** Contains 3 routers connected in a triangular topology.

Each area uses redundant WAN links to provide alternative routing paths in case of link failure.

## 🌐 IP Addressing Scheme

### LAN Networks

Each router has its own LAN using a /24 subnet:

| Router | LAN Network |
|---|---|
| R1 | 192.168.1.0/24 |
| R2 | 192.168.2.0/24 |
| R3 | 192.168.3.0/24 |
| R4 | 192.168.4.0/24 |
| R5 | 192.168.5.0/24 |
| R6 | 192.168.6.0/24 |
| R7 | 192.168.7.0/24 |
| R8 | 192.168.8.0/24 |
| R9 | 192.168.9.0/24 |

### WAN Networks

- Point-to-point connections between routers.
- /30 subnet masks are used for WAN links.
- Separate IP subnets are assigned to each point-to-point connection.

### Loopback Interfaces

Each router uses a Loopback0 interface as its OSPF Router ID:

- R1: 1.1.1.1
- R2: 2.2.2.2
- R3: 3.3.3.3
- R4: 4.4.4.4
- R5: 5.5.5.5
- R6: 6.6.6.6
- R7: 7.7.7.7
- R8: 8.8.8.8
- R9: 9.9.9.9

## ⚙️ Technologies & Protocols

- GNS3 Network Simulator
- Cisco IOS
- OSPFv2
- Multi-Area OSPF
- Area Border Routers (ABRs)
- Loopback Interfaces
- IPv4 Addressing
- Point-to-Point WAN Links
- Dynamic Routing

## 🎯 Project Objectives

1. Configure OSPFv2 on all routers.
2. Establish OSPF neighbor relationships.
3. Implement Single-Area and Multi-Area OSPF.
4. Configure and understand Area Border Routers (ABRs).
5. Analyze routing tables and OSPF metrics.
6. Verify end-to-end connectivity between LAN networks.
7. Test network redundancy and OSPF convergence after link failures.

## 🧪 Verification & Testing

The following Cisco IOS commands are used to verify the OSPF configuration and network operation:

```cisco
show ip ospf neighbor
show ip route ospf
show ip ospf interface brief
show ip protocols
show ip ospf database
```

Connectivity is verified using ICMP Ping tests between different LAN networks.

Link failure scenarios are also tested to observe how OSPF recalculates routes and selects alternative paths.

## 📚 Key Learning Outcomes

Through this project, I gained practical experience in:

- Designing multi-area enterprise routing topologies.
- Configuring and troubleshooting OSPFv2.
- Understanding OSPF neighbor formation.
- Implementing backbone and non-backbone areas.
- Understanding ABR functionality.
- Analyzing OSPF routing information and metrics.
- Testing dynamic routing convergence and fault recovery.

## 🖥️ Project Environment

- **Simulator:** GNS3
- **Routing Protocol:** OSPFv2
- **Number of Routers:** 9
- **Number of OSPF Areas:** 3
- **Number of LANs:** 9

---

**Project Type:** Practical Networking Project  
**Focus:** Enterprise Routing & Network Infrastructure
