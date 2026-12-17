<div align="center">

# My Workspace

### Minimalist Creator Studio — Notes, Pipeline, Analytics, Calendar & Substack Journal (PWA)

![Release](https://img.shields.io/badge/RELEASE-v3.1.0-0284C7?style=for-the-badge)
![Schema](https://img.shields.io/badge/SCHEMA-v5-16A34A?style=for-the-badge)
![Platform](https://img.shields.io/badge/PLATFORM-PWA%20%7C%20WEB-121212?style=for-the-badge)
![Storage](https://img.shields.io/badge/STORAGE-LOCAL%20%2B%20GIST-F5B425?style=for-the-badge&labelColor=18181B)

![HTML5](https://img.shields.io/badge/BUILT%20WITH-HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/STYLING-TAILWIND%20CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![GitHub Pages](https://img.shields.io/badge/HOSTED%20ON-GITHUB%20PAGES-222222?style=for-the-badge&logo=github&logoColor=white)

<br/>

[![Report Bug](https://img.shields.io/badge/REPORT%20BUG-khatamians41%40gmail.com-E11D48?style=for-the-badge&logo=gmail&logoColor=white)](mailto:khatamians41@gmail.com?subject=Bug%20Report%20-%20My%20Workspace)
[![Buy Me a Coffee](https://img.shields.io/badge/BUY%20ME%20A%20COFFEE-SAWERIA-F59E0B?style=for-the-badge&logo=buymeacoffee&logoColor=18181B)](https://saweria.co/popusias)

</div>

---

> [!NOTE]
> **Privasi & Isolasi Data:** Aplikasi ini berjalan **100% di sisi browser (*client-side*)**. Setiap catatan, jurnal, jadwal, to-do, dan analitik yang kamu buat hanya tersimpan di perangkatmu sendiri (`localStorage`) dan **tidak pernah mengubah website utama** atau terlihat oleh pengunjung lain.

## Fitur Utama

- **Home Dashboard:** Sapaan dinamis, *weekly calendar strip* 7 hari, dan *preview* jadwal otomatis sesuai tipe konten (`Carousel`, `Video`, `Artikel`).
- **Analytics Card:** Grafik garis ganda SVG interaktif (*Bulan Lalu* vs *Bulan Ini*) dengan dukungan scroll vertikal yang nyaman (`touch-pan-y`) dan *hold mode* (tekan & tahan) di perangkat sentuh.
- **Catatan & Pipeline:** Editor artikel matte dengan warna solid yang mengikuti tema terang/gelap, upload gambar *cover* & *inline*, laci link afiliasi, filter *tags*, *pinned notes*, kunci password (`SHA-256`), dan papan *Pipeline Kanban*.
- **Journal (Esai / Substack):** Ruang tulis esai panjang dengan *cover image*, *summary*, dan hitungan kata/waktu baca otomatis.
- **Kalender Interaktif:** Tampilan bulan penuh dengan *speech-bubble timeline* dan *bottom sheet* serasi warna tipe konten.
- **Backup & PWA Ready:** *Export/Import JSON*, *Safety Snapshots*, **GitHub Gist Sync (Push & Pull)**, serta dukungan penuh *Add to Home Screen (A2HS)* dan *offline mode*.

---

## Cara Pemakaian (Tanpa Ubah Kode & Tanpa Fork)

Siapa pun bisa langsung menggunakan **My Workspace** dengan data pribadi masing-masing tanpa harus melakukan *fork* atau mengedit kode sumber:

1. **Buka aplikasi live** di browser (Chrome/Safari/Edge) melalui halaman GitHub Pages ini.
2. *(Opsional)* Pasang ke layar utama (**Install App / Add to Home Screen**) agar bisa dibuka layaknya aplikasi native.
3. **Mulai gunakan langsung:** Semua catatan, jurnal, jadwal, dan analitik otomatis tersimpan di browser perangkatmu.

### Menghubungkan GitHub Gist Pribadi (Sinkronisasi Lintas Perangkat)

Jika ingin mencadangkan data atau membukanya di perangkat lain, gunakan **GitHub Gist** milik akun GitHub-mu sendiri:

1. **Buat Personal Access Token (PAT):**
   - Buka **GitHub** → **Settings** → **Developer settings** → **Personal access tokens** → **Tokens (classic)**.
   - Klik **Generate new token (classic)**.
   - Beri nama bebas (misal: `My Workspace Gist`), pilih masa berlaku, lalu centang **hanya scope `gist`**.
   - Klik **Generate token** dan salin token (`ghp_...`).
2. **Atur di dalam My Workspace:**
   - Buka menu **Backup & PWA** (ketuk tombol `•••` di header → ikon unduh) → tab **Data & Backup**.
   - Tempel token ke kolom **`Personal Access Token (gist scope)`**.
   - **Sinkronisasi Pertama (Push):** Biarkan kolom **`Gist ID`** kosong, lalu klik **`Sync ke Gist`**. Aplikasi akan membuat *Secret Gist* baru (`public: false`) berisi `my-workspace.json` dan mengisi kolom `Gist ID` secara otomatis.
   - **Sinkronisasi Berikutnya:** Cukup klik **`Sync ke Gist`** setiap selesai memperbarui catatan.
   - **Tarik Data di Perangkat Lain (Pull):** Masukkan **Token** dan **Gist ID** yang sama di perangkat lain, lalu klik **`Ambil dari Gist`**.

> [!WARNING]
> **Keamanan:** Token GitHub hanya disimpan di `localStorage` perangkatmu sendiri. Jangan pernah membagikan *Personal Access Token* kepada siapa pun, dan hindari menyimpan password atau data yang sangat rahasia di dalam catatan yang disinkronkan ke Gist.

---

## Changelog & Riwayat Versi

<details open>
<summary><b>🏷️ v3.1.0 — Current Release (<code>index.html</code>)</b></summary>

- Ditambahkan tombol **`Ambil dari Gist`** (Pull/Restore) berdampingan dengan **`Sync ke Gist`** (Push).
- Perbaikan grafik analitik di perangkat mobile: area grafik kini mendukung scroll vertikal (`touch-pan-y`) dan menampilkan tooltip hanya saat **tekan & tahan (*hold mode* 260ms)**.
- Perbaikan mode **Full Artikel**: warna latar layar editor kini tetap **solid** mengikuti tema terang/gelap; palet warna hanya memengaruhi kartu catatan di Home & Catatan/Pipeline.
- Perbaikan header mobile agar judul **My Workspace** tampil penuh tanpa terpotong dan tombol toggle fitur tertata rapi.
- Perbaikan *guard* event listener di `bindEvents()` agar seluruh interaksi modal backup dan Gist berjalan stabil.
- Dilengkapi banner *Add to Home Screen (A2HS)* saat pertama kali dibuka dan kit file PWA lengkap (`manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`).

</details>
<details open>
<summary><b>🏷️ v2.0— Minor Update (<code>index.html</code>)</b></summary>

- Perbaikan Tampilan Toggle yang kurang responsive
- Perganrian warna laman kerika mode full article tetap solid

</details>

<details>
<summary><b>🏷️ v1.0.0 — Legacy Archive (<code>ver1.html</code>)</b></summary>

- Versi rilis awal **My Workspace** yang tetap disimpan sebagai arsip di repository dengan nama file **`ver1.html`**.
- Kamu tetap dapat membuka atau membandingkan tampilan awal aplikasi melalui file tersebut tanpa mengganggu versi terbaru (`index.html`).

</details>

---

## Struktur File Repository

```text
├── index.html       # Aplikasi utama versi terbaru (v3.1.0)
├── ver1.html        # Arsip versi pertama (v1.0.0)
├── manifest.json    # Konfigurasi Web App Manifest (PWA)
├── sw.js            # Service Worker (offline cache)
├── icon-192.png     # Ikon aplikasi 192x192
├── icon-512.png     # Ikon aplikasi 512x512
└── README.md        # Dokumentasi & panduan penggunaan
```

---

<div align="center">

Menemukan bug atau punya ide fitur baru?

[![Report Bug](https://img.shields.io/badge/REPORT%20BUG-EMAIL%20ME-E11D48?style=for-the-badge&logo=gmail&logoColor=white)](mailto:khatamians41@gmail.com?subject=Bug%20Report%20-%20My%20Workspace)
&nbsp;&nbsp;
[![Buy Me a Coffee](https://img.shields.io/badge/SUPPORT-BUY%20ME%20A%20COFFEE-F59E0B?style=for-the-badge&logo=buymeacoffee&logoColor=18181B)](https://saweria.co/popusias)

</div>
