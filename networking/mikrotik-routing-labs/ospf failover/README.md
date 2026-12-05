[🏠 Portfolio](../../../) / [🌐 Networking](../../) / [📡 MikroTik Routing](../) / **OSPF Failover**

# 🛡️ High-Availability Link Failover: Recursive Gateway & Netwatch

<p>
  <img src="https://img.shields.io/badge/MikroTik-RouterOS-24292e?style=for-the-badge&logo=mikrotik&logoColor=white" />
  <img src="https://img.shields.io/badge/Failover-Recursive_%2B_Netwatch-10B981?style=for-the-badge" />
</p>

> [!NOTE]
> **Engineering Goal:** Eliminate single points of failure on WAN uplinks by combining **Recursive Next-Hop Lookup** with **Netwatch** active probing, ensuring automatic traffic rerouting when the primary gateway becomes unreachable.

## 🔄 Failover Decision Flow

```mermaid
flowchart TD
    T[Client Outbound Traffic] --> C{Recursive Check:<br/>Gateway 40.2 Reachable?}
    C -->|UP / Active| P[Primary Path via 40.2]
    C -->|DOWN / Timeout| N[Netwatch Trigger]
    N --> B[Automatic Reroute via Backup 30.1]
```

## ⚙️ What I Configured

```routeros
# Recursive Next-Hop Probe via Primary Gateway (40.2)
/ip route add dst-address=8.8.8.8/32 gateway=40.2 scope=10
/ip route add dst-address=0.0.0.0/0 gateway=8.8.8.8 check-gateway=ping distance=1 target-scope=10

# Backup Default Route (30.1)
/ip route add dst-address=0.0.0.0/0 gateway=30.1 distance=2
```

## 🧪 Failure Simulation & Results

| Test Scenario | Primary Gateway (`40.2`) | Active Forwarding Path | Outcome |
| :--- | :---: | :---: | :--- |
| **Normal Operation** | `UP` | `40.2` (Distance 1) | Traffic flows via primary uplink |
| **Simulated Outage** | `DOWN` (Disabled) | `30.1` (Distance 2) | Recursive check fails; traffic automatically shifts to backup `30.1` |

## 📁 Files
- [`PJK2_8_hilman amirul haq_544609.pdf`](./PJK2_8_hilman%20amirul%20haq_544609.pdf) — Technical documentation (32 pages)
- [`PJK2-failover.docx`](./PJK2-failover.docx) — Failover test notes
