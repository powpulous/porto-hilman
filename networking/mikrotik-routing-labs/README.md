# 📡 MikroTik Routing & Automated Failover Labs

> Hands-on **MikroTik RouterOS** experiments covering dynamic routing interoperability (**RIP + OSPF**) and link redundancy (**Recursive Gateway + Netwatch**).

| Lab | Protocol / Mechanism | Verification | Directory |
| :---: | :--- | :--- | :--- |
| **01** | **RIP–OSPF Integration** | Loopback bridge, `redistribute RIP as type 1`, route table (`DAr`, `DAo`) | [`routing protocol integration`](./routing%20protocol%20integration) |
| **02** | **OSPF Failover** | Recursive gateway check (`40.2` down → reroute via `30.1`) + Netwatch | [`ospf failover`](./ospf%20failover) |

## 🔄 Failover Decision Flow (Lab 02)

```mermaid
flowchart LR
    T[Client Traffic] --> R{Gateway 40.2<br/>Reachable?}
    R -->|Yes| M[Primary Link via 40.2]
    R -->|No - Netwatch / Recursive| B[Backup Link via 30.1]
```