[🏠 Portfolio](../../) / [🐧 Linux Server](../) / **Proxy Server (Squid)**

# 🛡️ HTTP Caching & Access Control Proxy with Squid

[https://img.shields.io/badge/Ubuntu-Server-E95420?style=for-the-badge&logo=ubuntu&logoColor=white]
[https://img.shields.io/badge/Service-Squid_Proxy-10B981?style=for-the-badge]

> Implementing a **Squid HTTP Proxy** on Ubuntu Server to enforce domain/keyword filtering policies via **Access Control Lists (ACL)** and optimize bandwidth through caching.

## ⚙️ Key Configuration Scope
- **Network & Port Binding (`/etc/squid/squid.conf`):** Configured `http_port` and allowed local client subnet ACLs.
- **Content Filtering Rules:** Created `dstdomain` / `url_regex` ACLs paired with `http_access deny` rules to block restricted websites.
- **Client Verification:** Routed browser traffic through the proxy IP:port and inspected `/var/log/squid/access.log` (`TCP_DENIED` vs. `TCP_MISS`/`TCP_HIT`).

## 📁 Documentation
- [`Check this report`](./Unit7_544609_Hilman%20Amirul%20Haq.pdf)