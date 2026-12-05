[🏠 Portfolio](../../) / [☁️ Cloud Computing × AMJ](../) / **Smart Phishing Detection System**

# 🛡️ Smart Phishing Detection System (Cloud Computing × AMJ)

<p>
  <img src="https://img.shields.io/badge/Architecture-Hybrid_Cloud-0EA5E9?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Backend-FastAPI_%2B_Docker-009688?style=for-the-badge&logo=fastapi&logoColor=white" />
  <img src="https://img.shields.io/badge/Frontend-Vercel_Edge-000000?style=for-the-badge&logo=vercel&logoColor=white" />
  <img src="https://img.shields.io/badge/Tunnel-Cloudflare_Tunnel-F38020?style=for-the-badge&logo=cloudflare&logoColor=white" />
</p>

> A real-time **Hybrid Cloud URL Threat Intelligence** platform built for **Cloud Computing × Administrasi Manajemen Jaringan (AMJ)**. The system classifies URLs as `SAFE`, `SUSPICIOUS`, or `PHISHING` (0–100 risk score) without ever rendering untrusted pages on the client device.

🔗 **Live Frontend:** [phisingtest-frontend.vercel.app](https://phisingtest-frontend.vercel.app/) · **Source Code:** [Ghaniy25/phisingtest](https://github.com/Ghaniy25/phisingtest)

---

## 👨‍💻 My Role: System Architecture, Network & Security Integration

- **Hybrid Cloud Network Bridging:** Designed the decoupled architecture connecting the public **Vercel Edge** frontend (HTTPS) to an internal Campus **Ubuntu VPS** (`10.33.109.93`) via **Cloudflare Tunnel (`cloudflared`)** with an auto-healing watchdog and **Apache2 Reverse Proxy** (`:80` → `:8000` with `X-Forwarded-For`), eliminating Mixed Content issues without requiring a static public IP.
- **4-Layer Backend Security Hardening (`backend/security.py`):**
  1. **Anti-SSRF & DNS Rebinding Defense:** `validate_and_normalize_url()` blocks `localhost`, loopback (`127.0.0.1`), RFC1918 private subnets (`10.x`, `172.16.x`, `192.168.x`), and Cloud Metadata (`169.254.169.254`), re-validating resolved IPs before TLS handshakes.
  2. **Sliding-Window Rate Limiting:** Enforces `30 req/min` on `/api/v1/analyze` and `60 req/min` on `/api/v1/history` per client IP.
  3. **Constant-Time Admin Auth:** Protects destructive endpoints (`DELETE /api/v1/history`) with `X-API-Key` verified via `hmac.compare_digest`.
  4. **ASGI Security Headers Middleware:** Injects `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, and `Referrer-Policy: strict-origin-when-cross-origin`.
- **Passive Network Inspection:** Integrated **RDAP** domain-age queries, passive **DNS resolution**, and **TLS/SSL (Port 443)** certificate handshake validation.

---

## 🏗️ Hybrid Cloud Architecture

```mermaid
flowchart LR
    U[User Browser] -->|HTTPS| V[Vercel Edge Frontend<br/>Vanilla JS + Tailwind]
    V -->|POST /api/v1/analyze| CF[Cloudflare Tunnel<br/>cloudflared + Watchdog]
    CF -->|Encrypted Bridge| AP[Apache2 Reverse Proxy<br/>Campus VPS 10.33.109.93:80]
    AP -->|Port 8000| FA[FastAPI Docker Container<br/>Security + Heuristic Engine]
    FA -->|Primary DB| FS[(Google Cloud Firestore)]
    FA -.->|Graceful Fallback| SQ[(SQLite Persistent Volume)]
```

---

## 🔬 Detection Engine & Classification Overview

- **10 Heuristic & Network Features:** URL length (`>= 75` chars), raw IPv4/IPv6 host anomaly, sensitive symbols (`@`, `-`), multi-label TLD subdomain depth, HTTPS check, RDAP domain age (`< 30` days), social-engineering keywords, URL shortener detection, Levenshtein/homoglyph brand typosquatting, and passive DNS + TLS/SSL verification.
- **5 Explainable Rules (`R-01` – `R-05`):** Maps triggered rules to transparent risk verdicts: `SAFE` (`0–29`), `SUSPICIOUS` (`30–59`), and `PHISHING` (`>= 60`).

---

## 🛠️ Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | Vanilla JavaScript (ES6+), HTML5, Tailwind CSS, Lucide Icons, Vercel Edge |
| **Network & Tunnel** | Cloudflare Tunnel (`cloudflared`), Apache2 Reverse Proxy, RDAP, Passive DNS/TLS |
| **Backend & Container** | Python 3.11, FastAPI, Uvicorn ASGI, Pydantic v2, Docker & Docker Compose (non-root) |
| **Persistence** | Google Cloud Firestore + SQLite Volume Fallback (*Graceful Degradation*) |

---

## 👥 Project Team

| Name | NIM | Role |
| :--- | :--- | :--- |
| **Ghaniy Zulianto** | `24/544392/SV/25406` | Cloud Infrastructure, Backend API, Frontend & Deployment |
| **Hilman Amirul Haq** | `24/544609/SV/25472` | **System Architecture, Network & Security Integration** |
| **Noni Cindy Klaudia Matatar** | `24/545671/SV/25729` | Testing, Quality Assurance & Documentation |
| **Zikra Zahida Naila** | `24/544292/SV/25376` | Detection Heuristic Engine, Rule-Based Classifier & Dataset |
