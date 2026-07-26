# OSPF and Extended ACL

## Overview

This project combines **OSPF (Open Shortest Path First)** dynamic routing with **Extended Access Control Lists (ACLs)** to demonstrate both network connectivity and basic network security.

OSPF is responsible for allowing routers to discover remote networks automatically, while Extended ACLs are used to control which traffic is allowed or denied between different LANs.

The goal of this lab is to understand how routing and security policies work together inside an enterprise network.



# Network Topology

The network consists of three routers connected together through OSPF.

- **LAN 1 (192.168.1.0/24)**
  - Two client PCs
  - Web Server (web1.com)

- **LAN 2 (192.168.2.0/24)**
  - Two client PCs
  - Web Server (web2.com)

- **LAN 3 (192.168.3.0/24)**
  - Two client PCs
  - Laptop
  - Web Server (web3.com)

Each LAN is connected to its own router.



# OSPF

OSPF is a **Link-State Dynamic Routing Protocol**.

Instead of manually configuring routes, routers exchange routing information and automatically learn the best path to every destination network.

### Advantages

- Automatic route discovery
- Faster convergence
- Scalable for enterprise networks
- Supports hierarchical routing using Areas



# OSPF Areas

This topology uses multiple OSPF Areas.

```
Area 0
│
├── 192.168.100.0
└──192.168.200.0

Area 1
└── 192.168.1.0

Area 2
└── 192.168.2.0
```

Area 0 acts as the **Backbone Area**, while the remaining areas connect through it.



# Extended ACL

An Extended ACL filters traffic using multiple parameters, including

- Source IP
- Destination IP
- Protocol
- Port Number

Unlike Standard ACLs, Extended ACLs provide much more precise traffic filtering.



# Security Policy

This lab demonstrates a simple security policy.

### LAN 1

Blocked from accessing:

- web2.com
- HTTP (Port 80)
- HTTPS (Port 443)

All other traffic is allowed.

This was implemented using an Extended ACL applied on the router interface.



# Why Extended ACL?

Instead of blocking an entire network, Extended ACL allows blocking only specific services.

For example,

Allowed

- ICMP (Ping)
- Routing traffic

Blocked

- HTTP
- HTTPS

This provides much finer control over network communication.


# Technologies Used

- Cisco Packet Tracer
- OSPF
- Extended ACL
- HTTP
- HTTPS
- IPv4 Routing
- Packet Simulation Mode


# Key Learning Outcomes

Through this project I learned how to:

- Configure OSPF dynamic routing
- Design a multi-area OSPF topology
- Configure Extended ACLs
- Filter HTTP and HTTPS traffic
- Apply ACLs on router interfaces
- Understand inbound vs outbound ACL placement
- Verify routing tables
- Troubleshoot routing failures
- Troubleshoot incorrect ACL placement
- Observe packet flow using Packet Tracer Simulation Mode


# Real-World Applications

Concepts used in this lab are commonly found in enterprise environments, including:

- Corporate office networks
- Campus networks
- Branch office routing
- Access control between departments
- Network segmentation
- Basic network security


# Conclusion

This project combines dynamic routing with access control to simulate how enterprise networks maintain connectivity while enforcing security policies.

Rather than allowing unrestricted communication, routers can intelligently route traffic using OSPF while simultaneously controlling access to critical resources using Extended ACLs.
