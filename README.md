# My Workspace

Minimalist creator studio web app (**Progressive Web App / PWA**) untuk mengelola catatan produksi konten, jurnal/esai, jadwal kalender, to-do list, dan analitik performa dalam satu tampilan statis yang ringan dan ramah perangkat mobile.

🔗 **Live Demo:** https://katamiyasser.github.io/my-workspace/

---

## Fitur Utama

- **Home Dashboard:** Sapaan dinamis (nama dapat diubah), strip kalender mingguan dengan *preview* jadwal otomatis sesuai tipe konten (**Carousel**, **Video**, **Artikel**), serta pintasan **Create New Note** & **Create New Task** yang bisa dikustomisasi warna atau foto *overlay*-nya.
- **Grafik Analitik Ganda (SVG):** Perbandingan performa bulan lalu vs bulan ini dalam grafik garis interaktif (*touch scrubber*) lengkap dengan 3 kartu *counter* utama.
- **Catatan & Mode Editorial Tenang:**
  - *Full-screen article mode* dengan warna solid matte (mode terang & mode gelap) agar nyaman dibaca dan ditulis lama.
  - Upload gambar *cover* dan gambar *inline* yang dikompres otomatis.
  - Laci **Link Afiliasi / Referensi**, filter *tags*, *pinned notes*, grid **Catatan Terbaru** (2×2 tanpa duplikasi sematan), dan tampilan **Pipeline Kanban**.
  - **Aksi Tekan-Tahan (*Long-Press*):** Kunci catatan dengan password (SHA-256 hash + opsi sembunyikan judul), sematkan, ganti warna kartu instan, atau geser untuk mengurutkan (*drag-and-drop reorder*).
- **Journal (Esai / Substack):** Ruang penulisan artikel panjang dengan kartu editorial dan dukungan upload gambar.
- **Kalender Interaktif:** Linimasa jadwal berbentuk *speech-bubble* pastel yang membuka *bottom sheet* setengah layar dengan warna serasi.
- **To-Do & Checklist Produksi:** Daftar tugas harian mandiri dengan indikator progres dan pembersihan tugas selesai.
- **Backup & Migrasi Aman:** Export/Import JSON (mode *Smart Merge* / *Overwrite*), snapshot otomatis, dukungan **GitHub Gist Sync**, serta *Schema Versioning & Auto-Migration*.
- **PWA Ready:** Dapat dipasang ke layar utama (*Add to Home Screen*) dengan ikon khusus dan tetap berjalan secara *offline* lewat *Service Worker*.

---

## Privasi Data

Aplikasi ini berjalan **100% di sisi klien (*client-side*)** tanpa server backend. Semua catatan, jadwal, foto, dan pengaturan yang kamu buat di halaman demo **hanya tersimpan di `localStorage` browser perangkatmu sendiri** dan tidak dapat dilihat oleh pembuat kode maupun pengunjung lain.

---

## Cara Menggunakan / Mengunduh

### 1. Pakai Langsung & Pasang sebagai Aplikasi (PWA)
Buka tautan **Live Demo** di Chrome/Safari pada ponselmu, lalu pilih **Install app / Tambahkan ke layar utama** agar tampil sebagai aplikasi mandiri.

### 2. Download & Jalankan Sendiri
- **Tanpa Git:** Klik tombol **`Code` → `Download ZIP`**, ekstrak file, lalu buka `index.html` di browser (atau unggah ke hosting statis seperti GitHub Pages / Cloudflare Pages / Netlify agar fitur PWA aktif).
- **Via Git:**
  ```bash
  git clone [https://github.com/katamiyasser/my-workspace.git](https://github.com/katamiyasser/my-workspace.git)
  ```

---

## Struktur File

```text
├── index.html      # Kode utama UI, logika, dan penyimpanan lokal
├── manifest.json   # Konfigurasi Progressive Web App (PWA)
├── sw.js           # Service Worker untuk cache & pembaruan offline
├── icon-192.png    # Ikon aplikasi (192x192)
└── icon-512.png    # Ikon aplikasi (512x512)
```

---

## Tech Stack

- HTML5 & Vanilla JavaScript
- Tailwind CSS (CDN)
- Inline SVG & Lucide Icons
- Progressive Web App (`manifest.json` + Service Worker)
- LocalStorage API + Schema Auto-Migration

---

## Lisensi & Kredit

© 2026 Yasser Khatami. Dibuat sebagai proyek portofolio aplikasi web statis.  
Silakan coba demo, pelajari, atau unduh kodenya sebagai referensi. Kode asli pada repository ini tidak dapat diubah secara langsung oleh pihak lain.
