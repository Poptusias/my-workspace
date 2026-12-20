<div align="center">

# My Workspace

### Minimalist Creator Studio — Notes, Pipeline, Analytics, Calendar & Substack Journal (PWA)

![Release](https://img.shields.io/badge/RELEASE-V3.3.0-0EA5E9?style=for-the-badge)
![Schema](https://img.shields.io/badge/SCHEMA-V5-22C55E?style=for-the-badge)
![Platform](https://img.shields.io/badge/PLATFORM-PWA_%7C_WEB-18181B?style=for-the-badge)
![Storage](https://img.shields.io/badge/STORAGE-LOCAL_%2B_GDRIVE_%2B_GIST-EAB308?style=for-the-badge)

![Built With](https://img.shields.io/badge/BUILT_WITH-HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![Styling](https://img.shields.io/badge/STYLING-TAILWIND_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Hosted On](https://img.shields.io/badge/HOSTED_ON-GITHUB_PAGES-18181B?style=for-the-badge&logo=github&logoColor=white)

<br />

[![Live Preview](https://img.shields.io/badge/LIVE_PREVIEW-MY_WORKSPACE-10B981?style=for-the-badge&logo=googlechrome&logoColor=white)](https://poptusias.github.io/my-workspace/)
[![Report Bug](https://img.shields.io/badge/REPORT_BUG-KHATAMIANS41%40GMAIL.COM-E11D48?style=for-the-badge&logo=gmail&logoColor=white)](mailto:khatamians41@gmail.com)
[![Buy Me A Coffee](https://img.shields.io/badge/BUY_ME_A_COFFEE-SAWERIA-F59E0B?style=for-the-badge&logo=buymeacoffee&logoColor=white)](https://saweria.co/)

</div>

---

> [!NOTE]
> **Privasi & Isolasi Data:** Aplikasi ini berjalan **100% di sisi browser (*client-side*)**. Setiap catatan, jurnal, jadwal, to-do, dan analitik yang kamu buat hanya tersimpan di perangkatmu sendiri (`localStorage`) dan **tidak pernah mengubah website utama atau terlihat oleh pengunjung lain.**

## Fitur Utama

* **Home Dashboard:** Sapaan dinamis, *weekly calendar strip* 7 hari, dan *preview* jadwal otomatis sesuai tipe konten (`Shorts`, `Carousel`, `Long Video`).
* **Analytics Card (Rollover Bulanan Otomatis):** Grafik garis ganda SVG interaktif (*Bulan Lalu* vs *Bulan Ini*) dengan arsip `history` otomatis saat pergantian bulan serta label sumbu X dinamis sesuai tanggal berjalan.
* **Catatan & Pipeline:** Editor artikel matte dengan warna solid yang mengikuti tema terang/gelap, upload gambar *cover* & *inline*, **input tanggal di metadata editor**, filter *tags*, *pinned notes*, kontrol urutan kartu (`↑ Geser Naik` / `↓ Geser Turun` & *drag-and-drop*), serta papan *Pipeline Kanban*.
* **Journal (Esai / Substack):** Ruang tulis esai panjang dengan *cover image*, *summary*, dan hitungan kata/waktu baca otomatis.
* **Kalender Interaktif:** Tampilan bulan penuh dengan *speech-bubble timeline* serasi warna kategori konten.
* **Backup & PWA Ready:** *Export/Import JSON* dengan **Enkripsi AES-256 Lokal**, **Google Drive Sync (`drive.file`)**, *Safety Snapshots*, **GitHub Gist Sync** (opsional), serta dukungan penuh *Add to Home Screen (A2HS)* dan *offline mode*.

## Yang Baru di v3.3.0 (Schema v5)

* **Rollover Statistik Bulanan Otomatis:** Data `currSeries` dan `postsThisMonth` otomatis diarsipkan ke `state.stats.history` saat bulan berganti, lalu dijadikan grafik perbandingan `prevSeries` bulan berikutnya.
* **Google Drive Auto-Sync (`drive.file`):** Hubungkan akun Google, *Upload ke Drive* (timpa file terbaru atau buat snapshot baru), dan *Ambil Terbaru* langsung dari modal Backup.
* **Enkripsi AES-256 Lokal (Web Crypto API):** Kunci file cadangan JSON menggunakan passphrase sebelum diunduh atau diunggah, lengkap dengan modal dekripsi khusus tanpa popup browser bawaan.
* **Input Tanggal & Kontrol Urutan Kartu:** Penyesuaian tanggal catatan/esai di metadata editor dengan pengurutan otomatis, serta tombol geser naik/turun pada modal hold/konteks.

## Panduan Penggunaan Pribadi & Backup Data

Bagi kamu yang ingin menggunakan **My Workspace** secara pribadi dengan data terpisah dan aman, tersedia **dua opsi** penyimpanan cadangan:

### Opsi 1 — Export Langsung via Lokal dengan Enkripsi (Tanpa Fork & Tanpa API)

Paling praktis untuk pemakaian pribadi tanpa mengatur Google Cloud Console:

1. Buka aplikasi live di browser (Chrome/Safari/Edge) melalui tombol [**Live Preview**](https://poptusias.github.io/my-workspace/) di atas.
2. Buka menu alat (`⋯`) di pojok kanan atas → klik ikon **Backup & PWA**.
3. Pada tab **Data & Backup**, aktifkan centang **Kunci dengan Passphrase (AES-256)**.
4. Masukkan passphrase pilihanmu *(jangan sampai lupa karena enkripsi berjalan 100% lokal dan tidak bisa di-reset)*.
5. Klik **Export JSON** untuk mengunduh file `.enc.json`, lalu simpan di perangkat pribadi atau unggah manual ke Google Drive / cloud pribadimu.
6. Untuk memulihkan di perangkat lain, klik **Import JSON**, pilih file `.enc.json`, lalu masukkan passphrase yang sama.

### Opsi 2 — Google Drive Sync Otomatis (Dengan Fork Repository)

Cocok jika kamu ingin sinkronisasi otomatis langsung dari aplikasi ke Google Drive milikmu sendiri:

1. **Fork repository ini** ke akun GitHub milikmu, lalu aktifkan **GitHub Pages** pada menu *Settings → Pages*.
2. Buka [Google Cloud Console](https://console.cloud.google.com/) dan buat **Project baru**.
3. Masuk ke **APIs & Services → Library**, cari dan aktifkan **Google Drive API**.
4. Masuk ke **APIs & Services → OAuth consent screen**:
   * Pilih tipe **External**, isi nama aplikasi & emailmu.
   * Tambahkan scope `https://www.googleapis.com/auth/drive.file`.
   * Selama status masih **Testing**, tambahkan email Google milikmu di bagian **Test users**.
5. Masuk ke **APIs & Services → Credentials → Create Credentials → OAuth client ID**:
   * Pilih tipe **Web application**.
   * Pada **Authorized JavaScript origins**, masukkan URL GitHub Pages milikmu (contoh: `https://username.github.io`).
   * Salin **Client ID** yang dihasilkan.
6. Buka aplikasi My Workspace di GitHub Pages milikmu → buka modal **Backup & PWA** → tempel Client ID tersebut ke kolom **Google OAuth Client ID** → klik **Hubungkan**.
7. *(Opsional)* Untuk mengganti Client ID default di kode sumber hasil fork-mu, ubah konstanta `DEFAULT_GDRIVE_CLIENT_ID` di dalam file HTML.

## Catatan Keamanan

* **Jangan pernah** menaruh *Client Secret* atau *GitHub Personal Access Token* milikmu di dalam file HTML publik.
* Karena aplikasi menggunakan scope `drive.file`, setiap akun Google yang login hanya dapat mengakses file yang dibuat oleh aplikasi di Drive miliknya sendiri.
* Semua riwayat statistik bulanan (`activeMonth`, `history`, `prevSeries`, `currSeries`) tersimpan di `state.stats` sehingga otomatis ikut ter-backup saat melakukan **Export JSON**, **Google Drive Sync**, maupun **GitHub Gist Sync**.

## Aset PWA (Offline Install)

Semua file aset pendukung (`manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`, dan `README.md`) dapat diunduh langsung dari tab **Install App (PWA)** di dalam modal **Backup & PWA**. Letakkan semua file tersebut dalam satu folder dengan file HTML utama.
