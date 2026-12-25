# 🌳 Gramps Web — Indonesian Localization (100%)

![Status](https://img.shields.io/badge/Translation-100%25%20Complete-2EA44F?style=for-the-badge&logo=weblate&logoColor=white)
![Language](https://img.shields.io/badge/Language-Indonesian%20(id)-EE0000?style=for-the-badge)
![Deployment](https://img.shields.io/badge/Docker-Volume%20Inject-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![License](https://img.shields.io/badge/License-AGPL--3.0-blue?style=for-the-badge)

[🇮🇩 Bahasa Indonesia](#-bahasa-indonesia) | [🇬🇧 English](#-english)

---

## 🇮🇩 Bahasa Indonesia

Repositori ini berisi berkas lokalisasi **Bahasa Indonesia (100% / 560 strings)** untuk antarmuka pengguna [Gramps Web](https://grampsweb.org), aplikasi silsilah keluarga berbasis web (*open-source*).

Terjemahan ini telah dikontribusikan secara resmi ke proyek hulu melalui platform komunitas [Gramps Hosted Weblate](https://weblate.org).

### 📂 Daftar Berkas

| Nama Berkas | Keterangan |
| :--- | :--- |
| `gramps-project-web-id.json` | Berkas terjemahan Bahasa Indonesia standar hasil ekspor resmi Weblate. |
| `en.json` | Salinan berkas terjemahan yang dinamai `en.json` untuk metode *Docker Volume Injection* (menimpa bahasa bawaan secara langsung sebelum rilis resmi Docker berikutnya). |

### 🚀 Cara Pemasangan Manual (Inject via Docker / CasaOS)
Jika *image* Docker Gramps Web yang Anda gunakan belum menampilkan pilihan Bahasa Indonesia di menu **User Settings**, ikuti langkah berikut:

1. Unduh berkas **`en.json`** dari repositori ini dan simpan ke direktori data host server Anda, misalnya:
   ```text
   /DATA/AppData/grampsweb/en.json
   ```
2. Cek lokasi berkas `en.json` bawaan di dalam kontainer Gramps Web melalui terminal kontainer:
   ```bash
   find / -name "en.json" 2>/dev/null
   ```
3. Tambahkan pemetaan **Volume** pada pengaturan kontainer Docker / CasaOS Anda:
   - **Host Path:** `/DATA/AppData/grampsweb/en.json`
   - **Container Path:** *(sesuaikan dengan jalur hasil perintah langkah ke-2)*
4. Simpan konfigurasi dan *restart* kontainer, lalu tekan **`Ctrl + Shift + R`** (*Hard Refresh*) pada browser Anda.

---

## 🇬🇧 English

This repository provides the complete **Indonesian (`id`) localization files (100% / 560 strings)** for the user interface of [Gramps Web](https://grampsweb.org), an open-source genealogy web application.

This localization has been officially contributed upstream via [Gramps Hosted Weblate](https://weblate.org).

### 📂 Files Included

| File Name | Description |
| :--- | :--- |
| `gramps-project-web-id.json` | Standard Indonesian localization file exported directly from Weblate. |
| `en.json` | Duplicate of the Indonesian translation renamed to `en.json` for instant Docker volume override while awaiting the next upstream Docker release. |

### 🚀 Manual Deployment (Docker / CasaOS Volume Injection)
If your current Gramps Web Docker image does not yet list Indonesian under **User Settings**, you can override the default `en.json` file directly:

1. Download **`en.json`** from this repository and save it to your host directory, e.g.:
   ```text
   /DATA/AppData/grampsweb/en.json
   ```
2. Find the built-in `en.json` path inside your running Gramps Web container:
   ```bash
   find / -name "en.json" 2>/dev/null
   ```
3. Mount the file in your Docker Compose / CasaOS volume settings:
   - **Host Path:** `/DATA/AppData/grampsweb/en.json`
   - **Container Path:** *(use the exact path returned in step 2)*
4. Save, restart the container, and perform a hard refresh (`Ctrl + Shift + R`) in your browser.

---

### 🤝 Contributor / Kontributor
- **[@IT-Santri](https://github.com/IT-Santri)** — Completed 100% Indonesian localization (560 strings) for the *Gramps Web* component on Weblate.
