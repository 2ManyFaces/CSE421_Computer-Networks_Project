<div align="center">

# 🌐 CSE421 — Computer Networks Project

### Multi-Site Network Design & Simulation using Cisco Packet Tracer

[![Cisco Packet Tracer](https://img.shields.io/badge/Cisco-Packet%20Tracer-1BA0D7?style=for-the-badge\&logo=cisco\&logoColor=white)](https://www.netacad.com/cisco-packet-tracer)
[![Networking](https://img.shields.io/badge/Computer-Networks-0A66C2?style=for-the-badge)](#)
[![Routing](https://img.shields.io/badge/Routing-OSPF-success?style=for-the-badge)](#)
[![Subnetting](https://img.shields.io/badge/Subnetting-VLSM-orange?style=for-the-badge)](#)

A complete **CSE421 Computer Networks** project featuring multi-site network design, VLSM-based IP addressing, dynamic routing, DHCP, network services, and end-to-end connectivity using **Cisco Packet Tracer**.

</div>

---

## 📌 Project Overview

This project simulates a multi-site organizational network where several LANs are interconnected through routers and WAN links.

The network was designed to apply fundamental computer networking concepts in a realistic topology while ensuring efficient address allocation, reliable routing, centralized network services, and successful communication between all network segments.

The implementation incorporates:

* **VLSM-based IPv4 addressing**
* **OSPF dynamic routing**
* **Static and default routing**
* **DHCP**
* **DNS, Web, and Mail services**
* **WAN connectivity**
* **Route propagation**
* **Connectivity testing and troubleshooting**

---

## 🖼️ Network Topology

<div align="center">

<img src="Labeled%20Topology%20Diagram.png" alt="CSE421 Network Topology" width="900"/>

</div>

---

## ✨ Key Features

* 🌐 Multi-router network architecture connecting multiple LANs
* 📐 Efficient IPv4 address allocation using **VLSM**
* 🔄 Dynamic routing using **OSPF**
* 🔗 Point-to-point WAN connections between routers
* 📡 Automatic host configuration using **DHCP**
* 🌍 **DNS and Web Server** configuration
* 📧 **Mail Server** configuration
* 🛣️ Static and default route configuration
* 🔁 Default route propagation
* 🆔 Unique router IDs for OSPF
* 🖥️ Multiple client and server networks
* 🧪 End-to-end connectivity verification
* 📄 Complete addressing and configuration documentation
* 🛠️ Network troubleshooting and validation

---

## 🛠️ Technologies & Networking Concepts

| Category             | Technology / Concept     |
| -------------------- | ------------------------ |
| Network Simulator    | Cisco Packet Tracer      |
| Dynamic Routing      | OSPF                     |
| Additional Routing   | Static & Default Routing |
| IP Addressing        | IPv4                     |
| Subnetting           | VLSM                     |
| Host Configuration   | DHCP                     |
| Name Resolution      | DNS                      |
| Application Services | HTTP / Web & Mail        |
| WAN Connectivity     | Router-to-Router Links   |
| Network Testing      | Ping & Traceroute        |
| Troubleshooting      | Cisco IOS Commands       |

---

## 🧠 Core Networking Concepts

### 1. VLSM Address Planning

**Variable Length Subnet Masking (VLSM)** is used to divide the available address space according to the actual host requirements of each network.

Instead of assigning identical subnet sizes, each LAN receives an appropriately sized subnet.

This provides:

* Better IPv4 address utilization
* Reduced address wastage
* More scalable network design
* Structured subnet allocation

---

### 2. OSPF Dynamic Routing

The routers exchange routing information using **Open Shortest Path First (OSPF)**.

OSPF allows routers to dynamically discover remote networks and determine efficient paths for packet delivery.

The implementation demonstrates:

* OSPF configuration
* Router IDs
* Network advertisements
* Neighbor relationships
* Route learning
* Routing table verification
* End-to-end communication between remote networks

---

### 3. DHCP Configuration

**Dynamic Host Configuration Protocol (DHCP)** is used to automatically assign network configuration to end devices.

DHCP reduces manual configuration and provides clients with information such as:

* IP address
* Subnet mask
* Default gateway
* DNS server

---

### 4. Network Services

The topology includes server infrastructure providing common application-layer services.

Configured services include:

**DNS**

Provides hostname-to-IP address resolution.

**Web Server**

Allows clients from different networks to access hosted web resources.

**Mail Server**

Demonstrates email communication between configured users across the network.

---

### 5. WAN Connectivity

Routers connect geographically separated LANs through point-to-point links.

Smaller subnet allocations are used for router-to-router communication to avoid wasting IPv4 addresses.

---

### 6. Routing & Redundancy

The project combines dynamic and manually configured routing concepts to demonstrate how routers forward traffic between different networks.

Routing concepts include:

* OSPF
* Static routes
* Default routes
* Default route propagation
* Floating static route concepts

---

## 📂 Repository Structure

```text
CSE421_Computer-Networks_Project/
│
├── CSE421_Project_Final.pkt
│
├── Labeled Topology Diagram.png
│
├── VLSM Tree + Address Table +
│   Configuration Commands + Assumptions .pdf
│
├── Work Distribution.pdf
│
├── 9. End of the Experiment.pdf
│
└── README.md
```

### File Description

| File                                                                    | Description                                                                  |
| ----------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| `CSE421_Project_Final.pkt`                                              | Complete Cisco Packet Tracer network simulation                              |
| `Labeled Topology Diagram.png`                                          | Labeled visual representation of the network                                 |
| `VLSM Tree + Address Table + Configuration Commands + Assumptions .pdf` | Addressing design, VLSM calculations, configuration commands and assumptions |
| `Work Distribution.pdf`                                                 | Team contribution and work distribution                                      |
| `9. End of the Experiment.pdf`                                          | Final testing and experiment documentation                                   |

---

## 🚀 Running the Project

### Prerequisites

Install **Cisco Packet Tracer** before opening the project.

### Clone the Repository

```bash
git clone https://github.com/tarek-codes/CSE421_Computer-Networks_Project.git
```

Navigate to the project directory:

```bash
cd CSE421_Computer-Networks_Project
```

Open:

```text
CSE421_Project_Final.pkt
```

using Cisco Packet Tracer.

Allow the routing protocols to converge before performing connectivity tests.

---

## 🔍 Network Verification

Several Cisco IOS commands can be used to inspect and troubleshoot the network.

### Check Interface Status

```text
show ip interface brief
```

### Check Routing Table

```text
show ip route
```

### Check OSPF Neighbors

```text
show ip ospf neighbor
```

### Check Routing Protocols

```text
show ip protocols
```

### Inspect Router Configuration

```text
show running-config
```

### Test Connectivity

```text
ping <destination-ip>
```

### Trace Packet Path

```text
traceroute <destination-ip>
```

These commands help verify interface configuration, learned routes, OSPF relationships, and communication between different networks.

---

## 🧪 Testing & Validation

The completed network was tested for:

* Local LAN connectivity
* Inter-network communication
* Router-to-router communication
* OSPF route advertisement
* OSPF neighbor establishment
* DHCP address assignment
* DNS resolution
* Web server accessibility
* Mail communication
* Default route propagation
* Routing table correctness
* End-to-end packet delivery

Packet Tracer's simulation tools were also used to observe packet movement and diagnose configuration issues.

---

## 🎯 Learning Outcomes

Through this project, we gained practical experience in:

* Designing structured computer networks
* Creating IPv4 addressing plans
* Calculating subnets using VLSM
* Configuring Cisco routers and switches
* Configuring router interfaces
* Implementing OSPF routing
* Configuring static and default routes
* Setting up DHCP
* Configuring DNS, Web, and Mail servers
* Connecting multiple LANs through WAN links
* Reading and analyzing routing tables
* Testing network connectivity
* Troubleshooting routing and addressing problems
* Documenting a complete network implementation

---

## 📄 Project Documentation

Additional technical documentation is included in the repository.

### 📐 VLSM, Addressing & Configuration

[VLSM Tree, Address Table, Configuration Commands & Assumptions](./VLSM%20Tree%20%2B%20Address%20Table%20%2B%20%20Configuration%20Commands%20%2B%20Assumptions%20.pdf)

Contains the subnetting strategy, addressing table, router configuration commands, and design assumptions.

### 👥 Work Distribution

[Work Distribution](./Work%20Distribution.pdf)

Contains the responsibilities and contributions of the project members.

### 🧪 Experiment Results

[End of the Experiment](./9.%20End%20of%20the%20Experiment.pdf)

Contains the final testing and validation documentation for the network.

---

## 👨‍💻 Author

**Tarek Alam Bhuiyan**
Computer Science & Engineering
BRAC University

[![GitHub](https://img.shields.io/badge/GitHub-tarek--codes-181717?style=flat-square\&logo=github)](https://github.com/tarek-codes)

---

<div align="center">

### ⭐ If you found this project useful, consider giving the repository a star!

**CSE421 — Computer Networks**

Built and simulated using **Cisco Packet Tracer**

</div>
