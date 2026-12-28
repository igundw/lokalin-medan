# LOKALIN — Direktori UMKM & Portal Merchant Medan

Aplikasi web direktori UMKM lokal Kota Medan yang menghubungkan pembeli dengan pelaku usaha kuliner, kopi, oleh-oleh, dan jasa lokal melalui katalog menu, kurasi wilayah/tema, ulasan pelanggan, voucher promo, dan pemesanan langsung via WhatsApp.

## Fitur Utama

### Pembeli & Pengunjung
- **Jelajahi & Pencarian Cerdas**: Filter berdasarkan kategori, kecamatan di Kota Medan, status buka/promo, dan urutan rating/popularitas.
- **Kurasi & Promo**: Menampilkan toko pilihan (*Resto Pilihan Lokalin*), kurasi tematik, dan daftar merchant yang sedang promo.
- **Detail Toko & Katalog**: Informasi jam operasional real-time, daftar menu, voucher diskon, serta checkout pesanan langsung ke WhatsApp merchant.
- **Ulasan & Riwayat**: Simpan toko favorit, tulis ulasan terverifikasi akun, dan pantau riwayat pesanan.

### Portal Mitra (Merchant)
- **Dasbor Performa**: Ringkasan tayangan profil, kunjungan katalog, klik WhatsApp, skor kelengkapan toko, serta grafik tren 7 hari dan jam ramai pembeli.
- **Manajemen Katalog & Jam Buka**: Kelola produk/menu beserta foto dan atur jadwal operasional harian.
- **Promosi & Paket Langganan**: Sistem tier (*Dasar*, *Usaha Naik Kelas*, *Eksklusif Sultan*) dengan manajemen cabang multi-toko, voucher promo, dan ekspor laporan.
- **QR Etalase Toko**: Generator QR code otomatis untuk ditempel di meja kasir.

## Tech Stack
- **Backend**: Node.js (`>=22.0.0`), built-in `node:http` & `node:sqlite` (zero external runtime dependencies)
- **Frontend**: Vanilla HTML, CSS, dan JavaScript (SPA hash routing)
- **Database**: SQLite (`data/lokalin.db` otomatis dibuat & di-seed saat server pertama kali dijalankan)

## Menjalankan Secara Lokal

1. Pastikan **Node.js v22+** sudah terpasang:
   ```bash
   node -v
   ```
2. Jalankan server:
   ```bash
   npm start
   ```
3. Buka browser dan akses:
   ```
   http://localhost:3000
   ```

> Database SQLite di folder `data/` akan dibuat dan diisi data awal secara otomatis saat pertama kali dijalankan.

## Struktur Proyek

```
├── db/
│   └── database.js        # Skema SQLite & seeding data awal
├── public/
│   ├── images/            # Aset gambar statis
│   ├── uploads/           # Gambar menu merchant
│   ├── app.js             # Logika SPA & state management
│   ├── index.html         # Shell HTML utama
│   └── styles.css         # Desain sistem & styling
├── services/              # Modul auth, kurasi, QR, status buka, & WhatsApp
└── server.js              # HTTP server & REST API endpoints
```
