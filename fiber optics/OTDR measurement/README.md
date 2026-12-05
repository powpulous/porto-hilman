[🏠 Portfolio](../../) / [💡 Fiber Optics](../) / **OTDR Measurement**

# 📈 OTDR Measurement & Optical Link Characterization

<p>
  <img src="https://img.shields.io/badge/OTDR-JoinWit_JW3302E-FF6F00?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Wavelength-1310_/_1550_nm-0EA5E9?style=for-the-badge" />
</p>

> Optical link attenuation measurement, power budgeting, and fault-trace analysis using **OTDR JoinWit JW3302E** (`8 m` dead zone, `32/30 dB` dynamic range, `0.001 dB` loss resolution).

## 🔧 Test Scenarios & Analysis
- **Visual Continuity (VFL 650 nm):** Tested `60 m`, `200 m`, and `60 m + 1:4 splitter` links across Normal, `1 Hz`, `2 Hz`, and Close modes.
- **Power Level Testing (OLS JW3109 & OPM):** Measured received optical power (`uW` / `nW` / `dBm`) across `5 m`, `60 m`, and `200 m` spans at `1310 nm` and `1550 nm`.
- **OTDR Trace Diagnostics:**
  - `60 m` span: Linear attenuation slope ending at the fiber end noise floor.
  - `80 m + 1:2 splitter`: Identified *non-reflective step* drop from optical power splitting.
  - `100 m + 60 m + X`: Diagnosed an immediate drop after the dead zone indicating a *fiber break* / severe connector loss.

## 📁 Files
- [`SKSO_Unit4_Hilman Amirul Haq.pdf`](./SKSO_Unit4_Hilman%20Amirul%20Haq.pdf)
