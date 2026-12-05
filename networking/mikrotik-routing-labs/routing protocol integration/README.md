[🏠 Portfolio](../../../) / [🌐 Networking](../../) / [📡 MikroTik Routing](../) / **Routing Protocol Integration**

# 🔀 Dynamic Routing Interoperability: RIPv2 & OSPF Redistribution

<p>
  <img src="https://img.shields.io/badge/MikroTik-RouterOS-24292e?style=for-the-badge&logo=mikrotik&logoColor=white" />
  <img src="https://img.shields.io/badge/Routing-RIPv2_%2B_OSPF-0EA5E9?style=for-the-badge" />
</p>

> [!NOTE]
> **Engineering Goal:** Bridging two separate dynamic routing domains (**RIPv2** and **OSPF**) using an Autonomous System Boundary Router (ASBR) so client networks across both domains achieve full end-to-end reachability.

## 🗺️ Inter-Domain Topology

```mermaid
flowchart LR
    PC1[Client A] --> R1[RIPv2 Domain]
    R1 <-->|Redistribute as Type 1| ASBR[Border Router / ASBR<br/>Bridge: loopback]
    ASBR <-->|OSPF Area 0| R2[OSPF Domain]
    R2 --> PC2[Client B]
```

## ⚙️ What I Configured

```routeros
# 1. Stable Loopback Interface
/interface bridge add name=loopback
/ip address add address=1.1.1.1/32 interface=loopback

# 2. RIP Instance & Redistribution
/routing rip interface add interface=ether2 receive=v2 send=v2
/routing rip network add network=10.10.10.0/30
/routing rip set redistribute-ospf=as-type-1 redistribute-connected=as-type-1

# 3. OSPF Instance & External Route Injection (as-type-1)
/routing ospf instance set [ find default=yes ] router-id=1.1.1.1 redistribute-rip=as-type-1 redistribute-connected=as-type-1
/routing ospf network add network=20.20.20.0/30 area=backbone
```

## 🔍 Verification & Results
- **`DAr` (Dynamic, Active, RIP):** OSPF subnets successfully learned by the RIP router.
- **`DAo` (Dynamic, Active, OSPF):** External RIP subnets injected as Type-1 routes across the OSPF domain.
- **End-to-End Check:** Configured client PCs in both domains and verified bidirectional ICMP `ping` connectivity.

## 📁 Files
- [`PJK2_7_hilman amirul haq_544609.pdf`](./PJK2_7_hilman%20amirul%20haq_544609.pdf) — Technical documentation (25 pages)
- [`PJK2-7.docx`](./PJK2-7.docx) — Configuration notes
