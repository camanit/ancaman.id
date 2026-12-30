# 🛡️ Ancaman Antivirus — Pusat Unduhan & Rilis Resmi

[![Website](https://img.shields.io/badge/Website-ancaman.id-06b6d4?style=flat-square&logo=google-chrome)](https://ancaman.id)
[![Edition](https://img.shields.io/badge/Edition-Enterprise%20PQC%20v0.2.0-10b981?style=flat-square)](https://ancaman.id/#harga)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011%20(64--bit)-blue?style=flat-square&logo=windows)](https://ancaman.id/#unduhan)
[![PQC](https://img.shields.io/badge/PQC-NIST%20FIPS%20203%2F204%20%7C%20CycloneDX%201.6-7c3aed?style=flat-square)](https://ancaman.id)

Repositori distribusi resmi untuk paket instalasi **Antivirus Ancaman (Indonesian Sovereign Cyber Defense)** — rilis biner siap pakai tanpa menyertakan kode sumber internal.

---

## 📥 Unduh Rilis Terbaru

| Berkas | Versi | Platform | Verifikasi | Tautan Unduh |
| :--- | :--- | :--- | :--- | :--- |
| **Ancaman Antivirus Installer (Rilis Berversi)** | `v0.2.0-PQC` | Windows 10 / 11 (64-bit) | [`SHA256SUMS.txt`](releases/SHA256SUMS.txt) | [⬇️ **Download Ancaman-v0.2.0-windows-x64.zip**](releases/Ancaman-v0.2.0-windows-x64.zip?raw=true) |
| **Ancaman Antivirus Installer (Alias Terbaru)** | `v0.2.0-PQC` | Windows 10 / 11 (64-bit) | [`SHA256SUMS.txt`](releases/SHA256SUMS.txt) | [⬇️ **Download AncamanSetup.zip**](AncamanSetup.zip?raw=true) |

> 🌐 **Portal Resmi:** Informasi fitur & pembaruan tersedia di [https://ancaman.id](https://ancaman.id).

---

## 🚀 Cara Instalasi (1-Klik)

1. **Unduh** [`Ancaman-v0.2.0-windows-x64.zip`](releases/Ancaman-v0.2.0-windows-x64.zip?raw=true) (atau [`AncamanSetup.zip`](AncamanSetup.zip?raw=true)).
2. *(Opsional)* Verifikasi integritas SHA-256 terhadap [`releases/SHA256SUMS.txt`](releases/SHA256SUMS.txt).
3. **Ekstrak** isi file `.zip` ke komputer Anda.
4. Klik kanan **`Setup.bat`** -> **Run as administrator** (atau double-click `Setup.bat` lalu klik **Yes** pada prompt UAC).
5. Selesai! Antivirus Ancaman otomatis:
   * Terpasang di `C:\Program Files\Ancaman`
   * Mengaktifkan layanan latar belakang **`AncamanAgent`** (*Auto-Start* saat Windows menyala)
   * Menambahkan ikon perisai di **System Tray** & shortcut Desktop
   * Mengaktifkan menu klik kanan Windows Explorer (**Scan with Ancaman Antivirus**)

---

## 📁 Struktur Paket Rilis

```
AncamanSetup/
├── Setup.bat          <-- Klik kanan -> Run as administrator untuk install
├── install.ps1        <-- Skrip instalasi layanan & shortcut
├── uninstall.ps1      <-- Skrip pencopotan bersih
├── README.txt         <-- Panduan ringkas
├── ancaman-gui.exe    <-- Aplikasi Desktop (Tauri v2)
├── ancaman-server.exe <-- Engine & Dashboard Server lokal
├── ancaman-agent.exe  <-- Layanan proteksi real-time otomatis
├── ancaman.exe        <-- CLI Scanner
├── signatures/        <-- Aturan YARA-X bawaan
└── web/dist/          <-- Antarmuka Web UI lokal
```

---

## 📜 Kebijakan & Kontak
* **Ketentuan Penggunaan:** [`terms.html`](terms.html)
* **Kebijakan Privasi:** [`privacy.html`](privacy.html)
* **Layanan Pelanggan & Lisensi Pro/Enterprise:** WhatsApp `+62 812-6000-6666`

---
© 2026 PT Antivirus Ancaman Indonesia. Seluruh hak cipta dilindungi undang-undang.
