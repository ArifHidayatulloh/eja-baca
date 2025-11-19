# Eja-Baca — Sistem Perpustakaan Sekolah

Eja-Baca adalah aplikasi manajemen perpustakaan sekolah yang dibangun dengan Laravel 10. Sistem ini dirancang untuk mengelola kunjungan, koleksi buku, proses peminjaman & pengembalian, denda, notifikasi, dan laporan/analytics sesuai rancangan proyek.

## Fitur Utama
- Pencatatan buku tamu (check-in / check-out)
- CRUD koleksi buku (kategori, foto cover, stok)
- Peminjaman & pengembalian buku (manual atau scan barcode/QR)
- Pembatasan maksimal peminjaman dan durasi pinjam (configurable)
- Perhitungan dan manajemen denda otomatis
- Wishlist / request buku, notifikasi saat tersedia
- Rating & review buku dengan moderasi admin
- Notifikasi multi-channel (Email, SMS via Twilio, In-App)
- Dashboard analytics dan laporan peminjaman/denda

## Arsitektur & Teknologi
- Backend: Laravel 10 (PHP)
- Frontend: Blade + Vite + Tailwind CSS
- Database: MySQL / PostgreSQL (konfigurasi di `.env`)
- Libraries: Chart.js (grafik), JsQR/Quagga (scan), PHPMailer/Twilio (notifikasi)

## Setup Pengembangan (singkat)
1. Salin file environment dan konfigurasi database:

```powershell
cd "d:\Arif\FREELANCE\PERPUS\eja-baca"
cp .env.example .env
# edit .env sesuai konfigurasi database dan mail
```

2. Install dependensi PHP dan node:

```powershell
composer install
npm install
```

3. Jalankan migrasi dan seeder (opsional):

```powershell
php artisan key:generate
php artisan migrate
php artisan db:seed
```

4. Jalankan dev servers:

```powershell
# PHP dev server
php artisan serve

# Vite dev server (assets + Tailwind watch)
npm run dev
```

5. Akses aplikasi di `http://localhost:8000` (atau URL yang ditunjukkan `php artisan serve`).

## Tailwind CSS
- Tailwind sudah dikonfigurasi (lihat `tailwind.config.js` & `postcss.config.js`).
- Entry CSS: `resources/css/app.css` (mengandung `@tailwind base; @tailwind components; @tailwind utilities;`).
- Vite mengimpor `resources/js/app.js` yang akan mem-bundle CSS dan JS.

## Pengujian & Quality
- PHPUnit tersedia untuk pengujian backend (`vendor/bin/phpunit` atau `php artisan test`).
- Gunakan `npm run build` untuk membuat aset produksi.

## Catatan Operasional & Pengembangan
- Business rules penting (dari `rancangan.md`):
	- Maks. 3 buku dipinjam per siswa
	- Durasi pinjam default 7 hari (configurable)
	- Denda per hari configurable (default Rp 1.000)
	- Satu siswa hanya boleh check-in 1x per hari
- Integrasi notifikasi, scanner, dan PDF kwitansi tersedia di modul terpisah (lihat folder `app/Http/Controllers` dan layanan terkait).

## Kontribusi & Versioning
- Proyek ini belum diinit sebagai git repo pada lingkungan saat ini — jika Anda ingin saya inisialisasi repo lokal dan melakukan commit, saya bisa bantu.

## Kontak
- Untuk informasi lebih lanjut tentang fitur atau kebutuhan kustom, lihat `rancangan.md` di repository ini.

---
Dokumentasi ini dirangkum berdasarkan `rancangan.md` dan setup awal proyek. Jika Anda ingin saya menambahkan instruksi deployment (Docker, CI/CD, atau Azure), beri tahu saya langkah yang diinginkan.
