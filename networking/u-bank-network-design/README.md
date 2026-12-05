[🏠 Portfolio](../../) / [🌐 Networking](../) / **U-Bank Network Design**

# 🏦 U-Bank Enterprise Network Architecture (Top-Down Design)

<p>
  <img src="https://img.shields.io/badge/Cisco-Packet_Tracer-005A9C?style=for-the-badge&logo=cisco&logoColor=white" />
  <img src="https://img.shields.io/badge/Design-Hierarchical_3--Tier-6366F1?style=for-the-badge" />
</p>

> [!NOTE]
> **Case Study:** End-to-end enterprise network design for **U-Bank**, built using a **top-down hierarchical approach** to isolate departmental traffic, enforce Layer-2 security, and automate dynamic routing.

![U-Bank Network Topology](./screenshots/01-network-topology.png)

## 🧱 What Was Implemented

| Domain | Technologies & Protocols | Engineering Purpose |
| :--- | :--- | :--- |
| **Segmentation** | **IEEE 802.1Q VLAN** & Port Assignment | Isolates broadcast domains across bank departments |
| **Core / Distribution** | **Multilayer Switch SVI** (Inter-VLAN Routing) | High-speed Layer-3 switching between VLANs |
| **Dynamic Routing** | **OSPF** & **VLSM Subnetting** | Efficient IP allocation and dynamic path selection |
| **Network Services** | **DHCP Server** & **WLAN** | Automated IP assignment and wireless client access |
| **Security Hardening** | **SSH v2** & **Switching Security** | Encrypted remote CLI management and Layer-2 port protection |

## 📁 Files
- [`simulation/544609_Perancangan & Design Jaringan Sistem U Bank_Hilman.pkt`](./simulation/544609_Perancangan%20%26%20Design%20Jaringan%20Sistem%20U%20Bank_Hilman.pkt) — Cisco Packet Tracer simulation
- [`report/544609_Hilman_Week 9_RI4B1_PPJ.pdf`](./report/544609_Hilman_Week%209_RI4B1_PPJ.pdf) — Full design specification (32 pages)
