[🏠 Portfolio](../../) / [🌐 Networking](../) / **MikroTik Routing Labs**

# 📡 MikroTik Routing & Automated Failover

<p>
  <img src="https://img.shields.io/badge/MikroTik-RouterOS-24292e?style=for-the-badge&logo=mikrotik&logoColor=white" />
  <img src="https://img.shields.io/badge/Protocols-OSPF_%7C_RIPv2_%7C_Netwatch-10B981?style=for-the-badge" />
</p>

> Hands-on **MikroTik RouterOS** implementations covering dynamic routing interoperability (**RIP + OSPF**) and automated WAN redundancy (**Recursive Gateway + Netwatch**).

| # | Topic | Implementation & Verification | Directory |
| :---: | :--- | :--- | :--- |
| 01 | **Routing Protocol Integration** | Loopback bridge, `redistribute RIP as type 1`, route flags (`DAr`, `DAo`) | [`routing protocol integration`](./routing%20protocol%20integration) |
| 02 | **OSPF Failover** | Recursive gateway check (`40.2` down → reroute via `30.1`) + Netwatch | [`ospf failover`](./ospf%20failover) |
