[🏠 Portfolio](../../) / [🐧 Linux Server](../) / **Samba File Sharing**

# 📂 Cross-Platform Network File Sharing (Samba / SMB)

[https://img.shields.io/badge/Ubuntu-Server-E95420?style=for-the-badge&logo=ubuntu&logoColor=white]
[https://img.shields.io/badge/Protocol-SMB_/_CIFS-8B5CF6?style=for-the-badge]

> Configuring **Samba** on Ubuntu Server to enable seamless directory and file sharing between Linux servers and Windows/Linux clients.

## ⚙️ Key Configuration Scope
- **Share Definitions (`/etc/samba/smb.conf`):** Created shared directory blocks with controlled read/write permissions (`valid users`, `writable`, `browseable`).
- **Authentication:** Provisioned dedicated Samba credentials (`smbpasswd -a <user>`) and verified daemon status (`testparm` & `systemctl status smbd`).
- **Client Mount Test:** Accessed shared folders from client machines over the local network to verify read/write operations.

## 📁 Documentation
- [`Check this report`](./Unit2_544609_Hilman%20Amirul%20Haq.pdf)