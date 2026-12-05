[🏠 Portfolio](../../) / [🐧 Linux Server](../) / **DNS Server (BIND9)**

# 🌐 Local Authoritative DNS Server with BIND9

[https://img.shields.io/badge/Ubuntu-Server-E95420?style=for-the-badge&logo=ubuntu&logoColor=white]
[https://img.shields.io/badge/Service-BIND9_DNS-3B82F6?style=for-the-badge]

> Deploying an internal authoritative **DNS Server** on Ubuntu Server using **BIND9** to handle forward (`A`/`CNAME`) and reverse (`PTR`) name resolution.

## ⚙️ Key Configuration Scope
- **Zone Definitions (`/etc/bind/named.conf.local`):** Registered local forward and reverse lookup zones.
- **Forwarders & Recursion (`/etc/bind/named.conf.options`):** Configured upstream DNS forwarders for external queries.
- **Resource Records:** Defined `SOA`, `NS`, `A`, and `PTR` records in zone database files.

## 🔍 Validation Commands
```bash
named-checkconf && named-checkzone <domain> /etc/bind/db.<zone>
dig @localhost <domain>
nslookup <server-ip>
```

## 📁 Documentation
- [`Check this report`](./Unit6_544609_Hilman%20Amirul%20Haq.pdf)