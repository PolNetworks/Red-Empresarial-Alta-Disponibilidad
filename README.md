# 🖧 High-Availability-Enterprise-Network
***
## **🌐 Project Overview 🌐**

Full-Mesh corporate network infrastructure with High Availability (HA) across all layers. Designed in Cisco Packet Tracer.

The architecture is designed to eliminate Single Points of Failure (SPOF) and guarantee seamless traffic flow through a Full-Mesh topology in the following layers:

**✅Edge (2x Edge + 2x ISP):** Guarantees uninterrupted Internet access. If a router or service provider fails, traffic automatically fails over to the secondary link.

**✅Core (2x Core L3):** The brain of the network. Supports inter-VLAN routing and high availability through physical and logical redundancy.

**✅Access:** VLAN segmentation to isolate traffic, enhance security, and reduce network congestion.

The design relies on advanced traffic segmentation and the integration of critical Layer 2 and Layer 3 protocols, ensuring a scalable, secure, and enterprise-grade network.

***

## **🖼️ Topology 🖼️**

![Network Topology](./topology/Redundant-Enterprise-Network-Topology.png)

***

## **📋 Addressing and Segmentation Plan 📋**

### 1) VLAN Segmentation (Access Layer)

The private network ***192.168.0.0/16*** was used for VLAN management.

Assigning a Class C subnet (255.255.255.0) to each logical segment:

| Department | VLAN | Network / Prefix | Virtual Gateway (HSRP) |
| :--- | :---: | :--- | :--- |
| **Administration** | 10 | 192.168.10.0/24 | 192.168.10.1 |
| **HR** | 20 | 192.168.20.0/24 | 192.168.20.1 |
| **Marketing** | 30 | 192.168.30.0/24 | 192.168.30.1 |
| **Accounting** | 40 | 192.168.40.0/24 | 192.168.40.1 |
| **IT / Systems** | 50 | 192.168.50.0/24 | 192.168.50.1 |
| **Management (Mgmt)** | 99 | 192.168.99.0/24 | *N/A* |
| **Native** | 666 | 192.168.66.0/24 | *N/A* |


---

### 2) Interconnection Networks (Core, Edge, and ISP)

Point-to-point links with /30 masks **(2 usable hosts)** were used.

Using ***10.0.0.0/8*** addressing for internal transit, and ***200.0.0.0/24*** networks to simulate WAN/Internet connectivity.

| Link / Segment | Network / Prefix | Device A IP | Device B IP | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Core 1 ↔ Core 2** | 10.0.0.0/30 | 10.0.0.1 (C1) | 10.0.0.2 (C2) | Keepalive/Transit Link |
| **Core 1 ↔ Edge 1** | 10.0.1.0/30 | 10.0.1.1 (C1) | 10.0.1.2 (E1) | Primary OSPF Adjacency |
| **Core 2 ↔ Edge 2** | 10.0.2.0/30 | 10.0.2.1 (C2) | 10.0.2.2 (E2) | Backup OSPF Adjacency |
| **Core 1 ↔ Edge 2** | 10.0.3.0/30 | 10.0.3.1 (C1) | 10.0.3.2 (E2) | Full-Mesh Redundancy |
| **Core 2 ↔ Edge 1** | 10.0.4.0/30 | 10.0.4.1 (C2) | 10.0.4.2 (E1) | Full-Mesh Redundancy |
| **Edge 1 ↔ ISP 1** | 200.0.1.0/30 | 200.0.1.2 (E1) | 200.0.1.1 (ISP) | Primary WAN Output (NAT) |
| **Edge 2 ↔ ISP 2** | 200.0.2.0/30 | 200.0.2.2 (E2) | 200.0.2.1 (ISP) | Backup WAN Output (NAT) |

---


## **🛠️ Implemented Protocol Stack 🛠️**

This section details the protocols configured to ensure the network is intelligent, redundant, and capable of recovering from failures autonomously.

### **1. Layer 3: Routing and Global Connectivity**

#### **1. OSPF (Open Shortest Path First):**

- **Location:** Configured in Area 0 (Backbone) connecting the Core and Edge nodes.

- **Purpose:** Enables dynamic routing across the entire infrastructure. Cost tuning was applied to the interfaces to ensure traffic prefers specific paths, preventing asymmetric routing and optimizing available bandwidth.

#### **2. NAT Overload (PAT):**

- **Location:** Configured on the Edge routers.

- **Purpose:** Allows private networks to access the WAN using the ISPs' public IPs.

#### **3. Static Routing and Floating Routes:**

A three-tier static routing strategy has been implemented to ensure Internet output and traffic return, serving as a critical backup to dynamic routing.

| Layer / Device | Location | Key Configuration | Technical Purpose |
| :--- | :--- | :--- | :--- |
| **ISP (Routers)** | Interfaces toward Edge | Route to `192.168.0.0/16` | **Traffic return:** Primary route + Floating route (**AD 10**) for inbound failover. |
| **Edge (Routers)** | Interfaces toward ISP | Default route `0.0.0.0/0` | **Internet output:** Final exit point where **NAT** (PAT) is applied. |
| **Core (L3 Switches)**| Interfaces toward Edge | Default route `0.0.0.0/0` | **Gateway of last resort:** Primary route + Floating (**AD 5**) to prevent loops if OSPF fails. |

#### **Why this structure?**
* **Determinism:** **Administrative Distances (5 and 10)** ensure control over which link is primary, avoiding unexpected decisions by dynamic protocols.
* **Full Redundancy:** If OSPF stops propagating the default route, static routes act as a physical "life insurance" so packets never get trapped in the Core.
* **Security:** By using static routes at the Edge and ISP, the internal enterprise topology (VLANs) is not exposed to the public network through dynamic protocols.

### **2. Layer 2: High Availability and Link Redundancy**

**1. HSRP (Hot Standby Router Protocol):**
* **Location:** Configured on the Switch Virtual Interfaces (SVI) of Core 1 and Core 2 switches.
* **Purpose:** Provides a redundant **Virtual Gateway (.1)**. If the primary Core fails, traffic fails over to the backup Core in milliseconds. Configured with `priority 110` and `preempt` on Core 1 to secure its role as primary.

**2. LACP / EtherChannel (802.3ad):**
* **Location:** Trunk links between Core switches and Access switches.
* **Purpose:** Bundles physical interfaces into a high-speed logical channel. Increases available bandwidth and provides **fault tolerance**: if a cable is disconnected, data flow is not interrupted.

**3. STP / Rapid-PVST+ (Spanning Tree Protocol):**
* **Location:** Across the entire switching infrastructure.
* **Purpose:** Prevents Layer 2 loops. **Root Bridge** priorities were adjusted so that the logical path always aligns with the active HSRP Gateway, preventing unnecessary latency.


### **3. Security and Network Management**

* **VLAN 99 (Management):** Isolated segment for SSH administrative access to all devices, out of reach from regular users.
* **VLAN 666 (Native):** Configured on all trunks to mitigate **VLAN Hopping** attacks, complying with Cisco security standards.
* **Passive-Interface:** Configured in OSPF on user-facing interfaces, preventing unnecessary routing packets from being sent to user departments.
---

## **🚀 Scalability and Future Improvements**

Although the current infrastructure is robust, the following areas for improvement have been identified for future project phases:

* **QoS (Quality of Service):** Prioritization of critical traffic (Voice over IP and Video) over conventional data traffic to ensure quality in real-time services.
* **Advanced Security:** Implementation of extended Access Control Lists (ACLs) and dedicated Firewall services at the Edge layer for deeper traffic inspection.
* **Monitoring (SNMP):** Integration with management tools to monitor link status and device load in real time.

---

## **✅ Verification and Failover Testing**

To validate **High Availability**, the following successful tests were performed:

1. **ISP Link Failure:** Upon shutting down the ISP 1 interface, traffic automatically failed over to ISP 2 thanks to the floating routes (AD 10).
2. **Core Failure:** Upon disabling Core 1, end hosts maintained connection to the external DNS server through Core 2 via HSRP.
3. **Loop Simulation:** Rapid-PVST+ correctly blocked redundant links, preventing network collapse.

---

## 📂 Repository Structure
* ` /configs `: Configuration files `.txt` for each device.
* ` /topology `: Cisco Packet Tracer source file `.pkt`.
---

## **✒️ Author**

**Pol Tormo**

| 🌐 LinkedIn | 🖥️ GitHub |
| :--- | :--- |
| [linkedin.com/in/pol-tormo](https://linkedin.com/in/pol-tormo) | [github.com/PolNetworks](https://github.com/PolNetworks) |

---
