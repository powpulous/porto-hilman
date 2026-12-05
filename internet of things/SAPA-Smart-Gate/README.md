[🏠 Portfolio](../../) / [🤖 Internet of Things](../) / **SAPA Smart Gate**

# 🚪 SAPA — Smart Access Control & Biometric Gate

<p>
  <img src="https://img.shields.io/badge/Hardware-ESP32-E7352C?style=for-the-badge&logo=espressif&logoColor=white" />
  <img src="https://img.shields.io/badge/AI-Face_%26_Liveness-8B5CF6?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Backend-Python_%26_FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" />
</p>

> Collaborative IoT + AI access-control system (**Sistem Akses Pengenalan Anggota**) combining an **ESP32** smart gate mechanism, facial recognition with liveness detection, and a **Python** monitoring dashboard.

## 🏗️ System Architecture

```mermaid
flowchart LR
    A[ESP32 Smart Gate] -->|Capture / Trigger| B[AI Face & Liveness Detection]
    B -->|Verification Result| C[SAPA Dashboard - Python / FastAPI]
    C -->|Open / Lock Command| A
    C -->|Access Logs| D[(Monitoring UI)]
```

## 📸 Prototype Documentation

| Closed Prototype | Open Prototype | Team |
| :---: | :---: | :---: |
| ![Prototype](./documentation/prototype.jpeg) | ![Prototype Open](./documentation/prototype%20while%20open.jpeg) | ![Our Team](./documentation/our%20team.jpeg) |

## 👥 Team Members
- **Hilman Amirul Haq** (`24/544609/SV/25472`)
- **Muhammad Haikal Hidayat** (`24/540024/SV/24751`)
- **M Farhan Wijayanto** (`24/542465/SV/25024`)
- **Ghaniy Zulianto** (`24/544392/SV/25406`)

## 🔗 Source Code Repository
👉 **[powpulous/SAPA-Dashboard](https://github.com/powpulous/SAPA-Dashboard)**
