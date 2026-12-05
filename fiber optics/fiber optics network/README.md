# 🔌 Fiber Optic LAN & Media Converter Benchmarking

> Physical-to-data-link testing of **Fiber Media Converters** (`1310 nm` Type A ↔ `1550 nm` Type B) across four progressive LAN topologies.

**Hardware & Tools:** `ZimmLink MFC-110B` · `D-Link DGS-108GL` · `Ethernet Fiber Switch (6 FO + 2 RJ-45)` · `OPM JW3208` · `AIDA32 Network Benchmark`

## 🏗️ Topologies Tested
1. **Peer-to-Peer Optical Link:** Direct laptop-to-laptop benchmark via AIDA32 (*Master–Slave* mode) and ICMP `ping`.
2. **Router-Backed Optical LAN:** Internet sharing through UTP Switch and paired Media Converters.
3. **Fiber Switch Star Topology:** Multi-client optical distribution using paired A–B ports.
4. **Fiber Switch + Passive Splitter (1:2):** Experimental failure analysis on point-to-multipoint continuous-mode lasers.

> [!IMPORTANT]
> **Key Lab Finding:** Using a passive `1:2` optical splitter with continuous-mode media converters causes **optical collision** (2 clients lose connectivity) and an **optical capture effect** (only the stronger/first-handshaked link passes traffic).

## 📄 Lab Report
- [`Check this report`](./SKSO_Unit5_Hilman%20Amirul%20Haq.pdf)