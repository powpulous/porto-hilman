[🏠 Portfolio](../../) / [🐧 Linux Server](../) / **Samba File Sharing**

# 📂 Cross-Platform Network File Sharing (Samba / SMB)

<p>
  <img src="https://img.shields.io/badge/Ubuntu-Server-E95420?style=for-the-badge&logo=ubuntu&logoColor=white" />
  <img src="https://img.shields.io/badge/Protocol-SMB_/_CIFS-8B5CF6?style=for-the-badge" />
</p>

> Configuring **Samba** on Ubuntu Server to enable authenticated directory and file sharing between Linux servers and Windows/Linux clients.

## ⚙️ What I Configured
- **Share Definitions (`/etc/samba/smb.conf`):** Defined shared directory blocks with controlled read/write permissions (`valid users`, `writable`, `browseable`).
- **User Provisioning:** Created dedicated Samba credentials (`smbpasswd -a <user>`) and verified syntax & service health (`testparm` & `systemctl status smbd`).
- **Client Verification:** Mounted and tested read/write file transfers from client machines over the local network.

## 📁 Files
- [`Unit2_544609_Hilman Amirul Haq.pdf`](./Unit2_544609_Hilman%20Amirul%20Haq.pdf)
