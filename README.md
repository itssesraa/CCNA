# CCNA
# Multi-Branch Enterprise Network Simulation (Cisco Packet Tracer)

## 📌 Project Overview
This project presents the design and implementation of a multi-branch enterprise network simulated using **Cisco Packet Tracer**. The topology interconnects four distinct regional/departmental networks through a central core router using WAN serial links, demonstrating end-to-end connectivity, routing protocols, and LAN switching techniques.

## 🏗️ Network Architecture
The network is segmented into **four main zones** connected via a central backbone router:

1. **Zone 1 (Yellow Network):**
   - Consists of a local area network (LAN) with end devices connected through an access switch.
   - Multi-hop routing setup using serial interfaces before connecting to the core router.
   - Implements routing protocols (such as RIP / OSPF) for internal and external path selection.

2. **Zone 2 (Green Network):**
   - A compact branch network featuring end hosts connected to a Layer 2 switch and an edge router.
   - Directly linked to the central router via a serial WAN connection.

3. **Zone 3 (Orange Network):**
   - A larger multi-subnet branch featuring a distribution router connected to two separate LAN segments.
   - Each LAN segment includes its own switch and multiple end devices, demonstrating hierarchical network design and inter-subnet communication.

4. **Zone 4 (Magenta/Pink Network):**
   - Features a multi-router transit path connected to a switched LAN.
   - Implements **VLANs** (Virtual Local Area Networks) and **Sub-interfaces (Router-on-a-Stick)** to segment traffic between different host groups within the same physical switch.

## 🛠️ Technologies & Protocols Used
- **Simulation Tool:** Cisco Packet Tracer
- **Routing:** Static Routing & Dynamic Routing Protocols (RIP / OSPF / EIGRP)
- **Switching:** VLANs, Trunking (802.1Q), Inter-VLAN Routing (Sub-interfaces)
- **WAN Connectivity:** Serial DCE/DTE links with clock rate configurations
- **IP Addressing:** Subnetting (VLSM / CIDR) across multiple network segments

## 🚀 How to Run the Project
1. Download and install **Cisco Packet Tracer** (version 8.0 or higher recommended).
2. Clone this repository or download the `.pkt` file:
   ```bash
   git clone https://github.com
   ```
3. Open the `.pkt` file in Cisco Packet Tracer.
4. Wait for the spanning-tree and routing tables to converge (all link lights turn green).
5. Use the `ping` command or the **Simple PDU** tool to test connectivity between end devices across different colored zones.

## 📸 Network Topology
![Network Topology](image_1pF-4b.png)
*(Note: Ensure the image file is placed in the root directory of your repository and matches the filename above).*
