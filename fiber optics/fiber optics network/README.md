[🏠 Portfolio](../../) / [💡 Fiber Optics](../) / **Fiber Optics Network**

# 🔌 Fiber Optic LAN & Media Converter Benchmarking

<p>
  <img src="https://img.shields.io/badge/Media_Converter-ZimmLink_MFC--110B-FF6F00?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Benchmark-AIDA32-3B82F6?style=for-the-badge" />
</p>

> Physical-to-data-link testing of **Fiber Media Converters** (`1310 nm` Type A ↔ `1550 nm` Type B) across four progressive LAN topologies.

## 🏗️ Topologies Tested
1. **Peer-to-Peer Optical Link:** Direct laptop-to-laptop benchmark via **AIDA32** (*Master–Slave* mode) and ICMP `ping`.
2. **Router-Backed Optical LAN:** Internet sharing through **D-Link DGS-108GL** UTP Switch and paired Media Converters.
3. **Fiber Switch Star Topology:** Multi-client optical distribution using paired A–B ports on an **Ethernet Fiber Switch** (`6 FO + 2 RJ-45`).
4. **Fiber Switch + Passive Splitter (1:2):** Experimental failure analysis on point-to-multipoint continuous-mode lasers.

> [!IMPORTANT]
> **Key Finding:** Using a passive `1:2` optical splitter with continuous-mode media converters causes **optical collision** (2 clients lose connectivity) and an **optical capture effect** (only the dominant link passes traffic).

## 📁 Files
- [`SKSO_Unit5_Hilman Amirul Haq.pdf`](./SKSO_Unit5_Hilman%20Amirul%20Haq.pdf)
