# DOKUMENTASI SISTEM PERPUSTAKAAN SEKOLAH
## Versi Final dengan Fitur Lengkap

---

## 📋 DAFTAR ISI

1. [Pendahuluan](#pendahuluan)
2. [Analisis Kebutuhan](#analisis-kebutuhan)
3. [Bisnis Proses](#bisnis-proses)
4. [Rancangan Database](#rancangan-database)
5. [Flowchart Sistem](#flowchart-sistem)
6. [Fitur-Fitur Utama](#fitur-fitur-utama)
7. [Arsitektur Sistem](#arsitektur-sistem)
8. [API Endpoints](#api-endpoints)
9. [Security & Authorization](#security-authorization)
10. [Timeline Pengembangan](#timeline-pengembangan)

---

## 1. PENDAHULUAN

### 1.1 Tujuan Sistem
Sistem Perpustakaan Sekolah dirancang untuk mengelola aktivitas perpustakaan secara digital, mencakup:
- Pencatatan kunjungan siswa (buku tamu)
- Manajemen koleksi buku
- Peminjaman dan pengembalian buku
- Sistem denda otomatis
- Notifikasi multi-channel
- Analytics dan prediksi

### 1.2 Pengguna Sistem
- **Admin/Petugas Perpustakaan**: Akses penuh untuk manajemen
- **Siswa (Kelas X, XI, XII)**: Akses terbatas untuk layanan perpustakaan

### 1.3 Teknologi Stack
- **Backend**: PHP (Laravel 10) dengan blade Tailwind
- **Database**: MySQL 8.0+ / PostgreSQL

- **Libraries**: 
  - Chart.js (Visualisasi data)
  - JsQR / Quagga.js (Scanner)
  - PHPMailer / Twilio (Notifikasi)

---

## 2. ANALISIS KEBUTUHAN

### 2.1 Kebutuhan Functional

#### A. Buku Tamu
- ✅ Siswa dapat check-in dengan memilih tujuan kunjungan
- ✅ Sistem mencatat waktu masuk dan keluar
- ✅ Admin dapat melihat laporan kunjungan bulanan
- ✅ Ranking siswa paling aktif

#### B. Manajemen Buku
- ✅ CRUD buku dengan kategori (Kelas X/XI/XII/Umum)
- ✅ Generate Barcode & QR Code otomatis
- ✅ Tracking stok real-time
- ✅ Upload foto cover buku
- ✅ Rating & review buku

#### C. Peminjaman Buku
- ✅ Siswa dapat meminjam maksimal 3 buku
- ✅ Durasi pinjam configurable (default: 7 hari)
- ✅ Scan barcode/QR untuk peminjaman cepat
- ✅ Notifikasi H-1 sebelum jatuh tempo
- ✅ Validasi ketersediaan stok

#### D. Pengembalian Buku
- ✅ Admin proses pengembalian
- ✅ Kalkulasi denda otomatis untuk keterlambatan
- ✅ Generate kwitansi denda
- ✅ Update stok otomatis
- ✅ Scan barcode/QR untuk pengembalian cepat

#### E. Notifikasi Multi-Channel
- ✅ Notifikasi Email (SMTP)
- ✅ Notifikasi SMS (Twilio/Nexmo)
- ✅ Notifikasi In-App (Real-time)
- ✅ Setting preferensi notifikasi per user

#### F. Wishlist & Request Buku
- ✅ Siswa dapat wishlist buku yang sedang dipinjam
- ✅ Siswa dapat request buku baru yang belum ada
- ✅ Notifikasi otomatis saat buku tersedia
- ✅ Admin dapat approve/reject request

#### G. Rating & Review
- ✅ Siswa dapat review buku yang pernah dipinjam
- ✅ Rating 1-5 bintang
- ✅ Like system untuk review helpful
- ✅ Moderasi review oleh admin

#### H. Analytics & Reporting
- ✅ Dashboard interaktif dengan grafik
- ✅ Prediksi tren peminjaman
- ✅ Rekomendasi pembelian buku
- ✅ Laporan keuangan (denda)
- ✅ Activity logs lengkap

### 2.2 Kebutuhan Non-Functional

#### A. Performance
- Response time < 2 detik untuk query normal
- Mendukung 100+ concurrent users
- Optimasi query database dengan indexing

#### B. Security
- Password hashing (bcrypt/argon2)
- SQL injection prevention (prepared statements)
- XSS protection
- CSRF protection
- Role-based access control (RBAC)

#### C. Usability
- Interface responsif (mobile-friendly)
- UI/UX intuitif dan mudah dipelajari
- Accessibility standards (WCAG 2.1)

#### D. Reliability
- Daily automatic backup
- Error logging dan monitoring
- Graceful error handling

---

## 3. BISNIS PROSES

### 3.1 Proses Kunjungan Perpustakaan (Buku Tamu)

```
START
  ↓
Siswa datang ke perpustakaan
  ↓
Siswa login ke sistem (username/NIS + password)
  ↓
Siswa mengakses menu "Buku Tamu"
  ↓
Sistem cek: Sudah check-in hari ini?
  ↓ YA → Tampilkan "Anda sudah check-in hari ini"
  ↓ TIDAK
Siswa pilih tujuan:
  • Baca Buku (di tempat)
  • Pinjam Buku
  • Moving Class
  ↓
Klik "Check In"
  ↓
Sistem catat:
  - user_id
  - tanggal_kunjungan (today)
  - waktu_masuk (current time)
  - tujuan
  ↓
Tampilkan "Check-in berhasil!"
  ↓
Siswa lakukan aktivitas di perpustakaan
  ↓
[OPTIONAL] Siswa check-out
  ↓
Sistem update waktu_keluar
  ↓
END
```

**Business Rules:**
- Satu siswa hanya bisa check-in 1x per hari
- Check-out bersifat optional
- Data kunjungan digunakan untuk laporan bulanan

---

### 3.2 Proses Peminjaman Buku (Manual)

```
START
  ↓
Siswa login ke sistem
  ↓
Siswa akses menu "Daftar Buku"
  ↓
Siswa browse/search buku
  ↓
Siswa klik buku yang ingin dipinjam
  ↓
Sistem tampilkan detail buku:
  - Info lengkap buku
  - Jumlah tersedia
  - Rating & review
  ↓
Siswa klik "Pinjam Buku"
  ↓
VALIDASI 1: Cek stok buku
  ↓ Stok = 0? → YA → Tampilkan "Buku tidak tersedia"
                       [Opsi: + Wishlist]
  ↓ TIDAK
VALIDASI 2: Cek jumlah peminjaman aktif siswa
  ↓ Aktif ≥ 3? → YA → Tampilkan "Maksimal 3 buku"
  ↓ TIDAK
VALIDASI 3: Cek denda belum lunas
  ↓ Ada denda? → YA → Tampilkan "Selesaikan denda terlebih dahulu"
  ↓ TIDAK
VALIDASI 4: Cek apakah buku yang sama sedang dipinjam
  ↓ Sudah pinjam? → YA → Tampilkan "Anda sedang meminjam buku ini"
  ↓ TIDAK
Sistem proses peminjaman:
  1. Generate kode_peminjaman (PJM-YYYYMMDD-XXX)
  2. Simpan data peminjaman:
     - user_id
     - buku_id
     - tanggal_pinjam (today)
     - tanggal_jatuh_tempo (today + 7 hari)
     - status = "Dipinjam"
     - metode_pinjam = "Manual"
  3. Update buku:
     - jumlah_tersedia -= 1
     - total_dipinjam += 1
  4. Log aktivitas
  ↓
Tampilkan konfirmasi peminjaman:
  - Kode peminjaman
  - Tanggal jatuh tempo
  - Info denda jika terlambat
  ↓
[OPTIONAL] Catat buku tamu (tujuan: Pinjam Buku)
  ↓
END
```

**Business Rules:**
- Maksimal 3 buku per siswa
- Durasi pinjam default: 7 hari (configurable)
- Siswa dengan denda belum lunas tidak bisa pinjam
- Denda: Rp 1.000 per hari per buku (configurable)

---

### 3.3 Proses Peminjaman Buku (Scan Barcode/QR)

```
START
  ↓
Siswa login ke sistem
  ↓
Siswa klik "Scan Buku" di dashboard
  ↓
Sistem minta akses kamera
  ↓ Ditolak? → YA → Tampilkan error & fallback ke manual
  ↓ TIDAK
Kamera aktif, tampilkan viewfinder
  ↓
Siswa arahkan kamera ke barcode/QR buku
  ↓
Sistem detect dan decode:
  - Barcode: Extract kode buku
  - QR Code: Parse JSON data
  ↓ Gagal decode? → YA → Tampilkan "Scan ulang"
  ↓ TIDAK
Sistem cari buku di database berdasarkan:
  - barcode ATAU
  - qr_code ATAU
  - kode_buku dari QR
  ↓ Buku tidak ditemukan? → YA → Tampilkan "Buku tidak terdaftar"
  ↓ TIDAK
Sistem tampilkan detail buku
  ↓
Siswa konfirmasi "Pinjam Buku Ini"
  ↓
[Lanjut ke VALIDASI seperti proses manual]
  ↓
Simpan dengan metode_pinjam = "Scan Barcode/QR"
  ↓
END
```

**Business Rules:**
- Scan lebih cepat dari input manual
- Mengurangi human error
- Tetap ada validasi yang sama

---

### 3.4 Proses Pengembalian Buku

```
START
  ↓
Admin login ke sistem
  ↓
Admin akses menu "Pengembalian Buku"
  ↓
Admin pilih metode pencarian:
  - Scan barcode/QR buku
  - Input kode peminjaman
  - Cari by nama/NIS siswa
  ↓
[Jika scan] Sistem cari peminjaman aktif untuk buku tersebut
[Jika manual] Sistem tampilkan list peminjaman aktif
  ↓
Peminjaman tidak ditemukan? → YA → Tampilkan "Data tidak ditemukan"
  ↓ TIDAK
Sistem tampilkan detail peminjaman:
  - Nama siswa & foto
  - Judul buku & foto cover
  - Tanggal pinjam
  - Tanggal jatuh tempo
  - Hari ini (tanggal pengembalian)
  ↓
Sistem hitung keterlambatan:
  keterlambatan = tanggal_hari_ini - tanggal_jatuh_tempo
  
  IF keterlambatan > 0:
    denda = keterlambatan × denda_per_hari
    Tampilkan notifikasi "TERLAMBAT"
    Tampilkan kwitansi denda
  ELSE:
    denda = 0
    Tampilkan "Pengembalian tepat waktu"
  ↓
Admin input kondisi buku:
  - Baik
  - Rusak Ringan
  - Rusak Berat
  - Hilang
  ↓
Admin input keterangan (optional)
  ↓
Admin klik "Proses Pengembalian"
  ↓
Sistem proses pengembalian:
  1. Update peminjaman:
     - tanggal_kembali = today
     - status = "Dikembalikan"
     - admin_kembali_id = admin.id
  
  2. Insert pengembalian:
     - peminjaman_id
     - tanggal_pengembalian = today
     - waktu_pengembalian = current_time
     - kondisi_buku
     - keterlambatan_hari
     - denda
     - status_denda = (denda > 0 ? "Belum Lunas" : "Tidak Ada")
     - admin_id
  
  3. Update buku:
     - jumlah_tersedia += 1
  
  4. Log aktivitas
  
  5. IF denda > 0:
       Generate kwitansi PDF
       Kirim notifikasi denda ke siswa
  
  6. Cek wishlist untuk buku ini:
       IF ada siswa yang wishlist:
         Kirim notifikasi "Buku tersedia"
  ↓
Tampilkan konfirmasi pengembalian
  ↓
[Jika ada denda] Tampilkan & print kwitansi
  ↓
END
```

**Business Rules:**
- Denda dihitung otomatis
- Admin bisa catat kondisi buku
- Buku rusak/hilang bisa dikenakan denda tambahan
- Notifikasi denda langsung terkirim

---

### 3.5 Proses Notifikasi H-1 Jatuh Tempo

```
START (Cron Job: Daily 18:00)
  ↓
Sistem query database:
  SELECT peminjaman
  WHERE tanggal_jatuh_tempo = TOMORROW
  AND status = "Dipinjam"
  AND reminder_sent = FALSE
  ↓
Ada data? → TIDAK → END
  ↓ YA
LOOP setiap peminjaman:
  ↓
  Ambil data user & buku
  ↓
  Cek setting notifikasi user:
    - notifikasi_email = TRUE?
    - notifikasi_sms = TRUE?
    - notifikasi_app = TRUE?
  ↓
  Semua FALSE? → YA → Skip user ini, lanjut loop
  ↓ TIDAK
  Create notification record:
    - type = "reminder_jatuh_tempo"
    - title = "Pengingat Jatuh Tempo Buku"
    - message = "Buku '[judul]' jatuh tempo besok..."
    - channel = "all"
    - status = "pending"
  ↓
  IF notifikasi_email = TRUE:
    ↓
    Kirim email via SMTP:
      - To: user.email
      - Subject: "Pengingat: Buku ... Jatuh Tempo Besok"
      - Body: HTML template dengan detail
    ↓
    Log hasil (success/failed)
  ↓
  IF notifikasi_sms = TRUE AND hp_verified = TRUE:
    ↓
    Kirim SMS via API (Twilio):
      - To: user.no_hp
      - Message: "PERPUS: Buku ... jatuh tempo besok..."
    ↓
    Log hasil (success/failed)
  ↓
  In-app notification otomatis tersimpan
  ↓
  Update peminjaman:
    - reminder_sent = TRUE
    - reminder_sent_at = NOW()
  ↓
END LOOP
  ↓
Log summary: "Sent X reminders"
  ↓
END
```

**Business Rules:**
- Notifikasi dikirim H-1 jam 18:00
- Respect user preferences
- Multi-channel (email + SMS + in-app)
- Log semua hasil pengiriman

---

### 3.6 Proses Wishlist & Request Buku

```
START
  ↓
Siswa login ke sistem
  ↓
CASE 1: Wishlist Buku yang Sudah Ada
  ↓
  Siswa browse buku
  ↓
  Siswa klik icon "❤️ Wishlist" pada buku
  ↓
  Sistem cek: Sudah wishlist? → YA → Remove wishlist
  ↓ TIDAK
  Sistem cek: Buku tersedia? 
    ↓ YA → Tampilkan "Buku tersedia, langsung pinjam saja"
    ↓ TIDAK
  Insert wishlist:
    - user_id
    - buku_id
    - status = "pending"
  ↓
  Update buku.total_wishlist += 1
  ↓
  Tampilkan "Ditambahkan ke wishlist"
  ↓
  END

CASE 2: Request Buku Baru
  ↓
  Siswa klik "Request Buku Baru"
  ↓
  Form input:
    - Judul Buku *
    - Penulis
    - Penerbit
    - Alasan request
  ↓
  Submit form
  ↓
  Insert wishlist:
    - user_id
    - buku_id = NULL
    - judul_request
    - penulis_request
    - penerbit_request
    - alasan
    - status = "pending"
    - prioritas = 1
  ↓
  Cek: Apakah buku yang sama sudah direquest user lain?
    ↓ YA → Update prioritas += 1
  ↓
  Kirim notifikasi ke admin
  ↓
  Tampilkan "Request berhasil dikirim"
  ↓
  END

PROSES ADMIN (Review Request):
  ↓
  Admin login
  ↓
  Admin buka "Wishlist Management"
  ↓
  Admin lihat list request (sorted by prioritas DESC)
  ↓
  Admin pilih request
  ↓
  Admin pilih action:
    
    A. APPROVE:
       ↓
       Update status = "approved"
       ↓
       Input admin_note (optional)
       ↓
       Kirim notifikasi ke semua requester
       ↓
       END
    
    B. REJECT:
       ↓
       Update status = "rejected"
       ↓
       Input admin_note (alasan reject) *required
       ↓
       Kirim notifikasi ke semua requester
       ↓
       END
    
    C. MARK AS AVAILABLE:
       ↓
       [Admin sudah input buku ke sistem]
       ↓
       Update wishlist:
         - buku_id = [id buku baru]
         - status = "available"
       ↓
       Kirim notifikasi ke semua requester:
         "Buku yang kamu request sudah tersedia!"
       ↓
       END
```

**Business Rules:**
- Siswa bisa wishlist buku yang sedang dipinjam
- Request buku baru masuk queue admin
- Prioritas ditentukan dari jumlah requester
- Notifikasi otomatis saat buku available

---

### 3.7 Proses Rating & Review Buku

```
START
  ↓
Siswa login ke sistem
  ↓
Siswa buka "Riwayat Peminjaman"
  ↓
Sistem filter peminjaman:
  - Status = "Dikembalikan"
  - Belum direview (NOT EXISTS in reviews)
  ↓
Tampilkan list dengan tombol "Tulis Review"
  ↓
Siswa klik "Tulis Review" pada salah satu buku
  ↓
Sistem tampilkan modal/page review:
  - Foto cover buku
  - Judul buku
  - Star rating (1-5) *required
  - Textarea review (optional, max 500 char)
  ↓
Siswa input rating & review
  ↓
Siswa klik "Submit Review"
  ↓
VALIDASI:
  - Rating 1-5? → TIDAK → Error "Rating harus 1-5"
  - Review length ≤ 500? → TIDAK → Error "Review terlalu panjang"
  - Sudah pernah review peminjaman ini? → YA → Error "Sudah direview"
  ↓ VALID
Sistem insert review:
  - user_id
  - buku_id
  - peminjaman_id
  - rating
  - review
  - is_approved = TRUE (auto approve, atau FALSE jika butuh moderasi)
  ↓
Update buku:
  - Recalculate rating_avg (AVG dari semua review)
  - Update total_rating (COUNT)
  ↓
Log aktivitas
  ↓
Tampilkan "Review berhasil disimpan!"
  ↓
Redirect ke halaman detail buku
  ↓
END

PROSES LIKE REVIEW:
  ↓
  Siswa buka detail buku
  ↓
  Siswa lihat review dari siswa lain
  ↓
  Siswa klik "👍 Like" pada review yang helpful
  ↓
  Sistem cek: Sudah like? 
    ↓ YA → Unlike (delete from review_likes)
    ↓ TIDAK → Like (insert to review_likes)
  ↓
  Update review.likes counter
  ↓
  Update UI real-time
  ↓
  END
```

**Business Rules:**
- Hanya bisa review buku yang sudah pernah dipinjam
- Satu peminjaman hanya bisa direview 1x
- Rating wajib, review text optional
- Review langsung approved (kecuali butuh moderasi)
- Like system untuk helpful reviews

---

### 3.8 Proses Generate Analytics Harian (Cron Job)

```
START (Cron Job: Daily 23:59)
  ↓
Ambil tanggal: YESTERDAY
  ↓
QUERY DATA:
  
  1. Total Kunjungan:
     COUNT buku_tamu WHERE tanggal_kunjungan = YESTERDAY
  
  2. Total Peminjaman:
     COUNT peminjaman WHERE tanggal_pinjam = YESTERDAY
  
  3. Total Pengembalian:
     COUNT pengembalian WHERE tanggal_pengembalian = YESTERDAY
  
  4. Total Keterlambatan:
     COUNT pengembalian 
     WHERE tanggal_pengembalian = YESTERDAY 
     AND keterlambatan_hari > 0
  
  5. Total Denda:
     SUM(denda) FROM pengembalian 
     WHERE tanggal_pengembalian = YESTERDAY
  
  6. Siswa Aktif:
     COUNT DISTINCT user_id FROM buku_tamu 
     WHERE tanggal_kunjungan = YESTERDAY
  
  7. Buku Terpopuler:
     SELECT buku_id, COUNT(*) as total
     FROM peminjaman
     WHERE tanggal_pinjam = YESTERDAY
     GROUP BY buku_id
     ORDER BY total DESC
     LIMIT 1
  ↓
INSERT/UPDATE analytics_daily:
  - tanggal = YESTERDAY
  - total_kunjungan
  - total_peminjaman
  - total_pengembalian
  - total_keterlambatan
  - total_denda
  - siswa_aktif
  - buku_terpopuler_id
  ↓
Log: "Daily analytics generated for YESTERDAY"
  ↓
END
```

---

## 4. RANCANGAN DATABASE

### 4.1 Entity Relationship Diagram (ERD)

```
┌──────────────┐         ┌──────────────┐         ┌──────────────┐
│    users     │         │     buku     │         │  buku_tamu   │
├──────────────┤         ├──────────────┤         ├──────────────┤
│ id (PK)      │────┐    │ id (PK)      │    ┌────│ id (PK)      │
│ username     │    │    │ kode_buku    │    │    │ user_id (FK) │
│ password     │    │    │ barcode      │    │    │ tujuan       │
│ nama_lengkap │    │    │ qr_code      │    │    │ tanggal_kunj │
│ role         │    │    │ judul        │    │    │ waktu_masuk  │
│ kelas        │    │    │ penulis      │    │    │ waktu_keluar │
│ nis          │    │    │ penerbit     │    │    └──────────────┘
│ email        │    │    │ tahun_terbit │    │
│ no_hp        │    │    │ kategori     │    │
│ notif_email  │    │    │ jumlah_total │    │
│ notif_sms    │    │    │ juml_tersedia│    │
│ notif_app    │    │    │ rating_avg   │    │
└──────────────┘    │    │ total_rating │    │
                    │    │ total_dipinjam    │
                    │    │ total_wishlist    │
                    │    └──────────────┘    │
                    │                        │
                    │    ┌──────────────┐    │
                    │    │  peminjaman  │    │
                    │    ├──────────────┤    │
                    ├────│ id (PK)      │    │
                    │    │ kode_pinjam  │    │
                    ├────│ user_id (FK) │    │
                    │    │ buku_id (FK) │────┤
                    │    │ tgl_pinjam   │    │
                    │    │ tgl_jt_tempo │    │
                    │    │ tgl_kembali  │    │
                    │    │ status       │    │
                    │    │ metode_pinjam│    │
                    │    │ reminder_sent│    │
                    │    └──────────────┘    │
                    │            │            │
                    │            │ 1:1        │
                    │            │            │
                    │    ┌──────────────┐    │
                    │    │ pengembalian │    │
                    │    ├──────────────┤    │
                    │    │ id (PK)      │    │
                    │    │ peminj_id(FK)│    │
                    │    │ tgl_kembali  │    │
                    │    │ kondisi_buku │    │
                    │    │ keterlambatan│    │
                    │    │ denda        │    │
                    │    │ status_denda │    │
                    │    └──────────────┘    │
                    │                        │
                    │    ┌──────────────┐    │
                    │    │ notifications│    │
                    │    ├──────────────┤    │
                    │    │ id (PK)      │    │
                    ├────│ user_id (FK) │    │
                    │    │ type         │    │
                    │    │ title        │    │
                    │    │ message      │    │
                    │    │ is_read      │    │
                    │    │ channel      │    │
                    │    └──────────────┘    │
                    │                        │
                    │    ┌──────────────┐    │
                    │    │   wishlist   │    │
                    │    ├──────────────┤    │
                    │    │ id (PK)      │    │
                    ├────│ user_id (FK) │    │
                    │    │ buku_id (FK) │────┤
                    │    │ judul_request│    
                    │    │ status       │    
                    │    │ prioritas    │    
                    │    └──────────────┘    
                    │                        
                    │    ┌──────────────┐    
                    │    │   reviews    │    
                    │    ├──────────────┤    
                    │    │ id (PK)      │    
                    ├────│ user_id (FK) │    
                    │    │ buku_id (FK) │────┘
                    │    │ peminj_id(FK)│
                    │    │ rating       │
                    │    │ review       │
                    │    │ likes        │
                    │    │ is_approved  │
                    │    └──────────────┘
                    │
                    │    ┌──────────────┐
                    │    │review_likes  │
                    │    ├──────────────┤
                    │    │ id (PK)      │
                    ├────│ user_id (FK) │
                         │ review_id(FK)│
                         └──────────────┘
```

### 4.2 Struktur Tabel Detail

#### Tabel: `users`
```sql
CREATE TABLE users (
    id INT PRIMARY KEY AUTO_INCREMENT,
    username VARCHAR(50) UNIQUE NOT NULL,
    password VARCHAR(255) NOT NULL,
    nama_lengkap VARCHAR(100) NOT NULL,
    role ENUM('admin', 'siswa') NOT NULL,
    kelas VARCHAR(20) NULL,
    nis VARCHAR(20) UNIQUE NULL,
    email VARCHAR(100) NOT NULL,
    no_hp VARCHAR(20) NULL,
    email_verified BOOLEAN DEFAULT FALSE,
    hp_verified BOOLEAN DEFAULT FALSE,
    foto_profil VARCHAR(255) NULL,
    notifikasi_email BOOLEAN DEFAULT TRUE,
    notifikasi_sms BOOLEAN DEFAULT FALSE,
    notifikasi_app BOOLEAN DEFAULT TRUE,
    last_login TIMESTAMP NULL,
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    INDEX idx_username (username),
    INDEX idx_nis (nis),
    INDEX idx_role (role)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

#### Tabel: `buku`
```sql
CREATE TABLE buku (
    id INT PRIMARY KEY AUTO_INCREMENT,
    kode_buku VARCHAR(50) UNIQUE NOT NULL,
    barcode VARCHAR(100) UNIQUE NULL,
    qr_code VARCHAR(255) UNIQUE NULL,
    judul VARCHAR(200) NOT NULL,
    penulis VARCHAR(100) NOT NULL,
    penerbit VARCHAR(100) NOT NULL,
    tahun_terbit YEAR NOT NULL,
    kategori ENUM('Kelas X', 'Kelas XI', 'Kelas XII', 'Umum') NOT NULL,
    jumlah_total INT NOT NULL DEFAULT 1,
    jumlah_tersedia INT NOT NULL DEFAULT 1,
    isbn VARCHAR(20) NULL,
    foto_cover VARCHAR(255) NULL,
    deskripsi TEXT NULL,
    rak_lokasi VARCHAR(50) NULL,
    halaman INT NULL,
    bahasa VARCHAR(50) DEFAULT 'Indonesia',
    rating_avg DECIMAL(3,2) DEFAULT 0.00,
    total_rating INT DEFAULT 0,
    total_dipinjam INT DEFAULT 0,
    total_wishlist INT DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    INDEX idx_kode_buku (kode_buku),
    INDEX idx_barcode (barcode),
    INDEX idx_qr_code (qr_code),
    INDEX idx_kategori (kategori),
    INDEX idx_judul (judul),
    INDEX idx_rating (rating_avg DESC),
    INDEX idx_tersedia (jumlah_tersedia)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

#### Tabel: `buku_tamu`
```sql
CREATE TABLE buku_tamu (
    id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT NOT NULL,
    tujuan ENUM('Baca Buku', 'Pinjam Buku', 'Moving Class') NOT NULL,
    tanggal_kunjungan DATE NOT NULL,
    waktu_masuk TIME NOT NULL,
    waktu_keluar TIME NULL,
    keterangan TEXT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    INDEX idx_user_tanggal (user_id, tanggal_kunjungan),
    INDEX idx_tanggal (tanggal_kunjungan),
    INDEX idx_tujuan (tujuan)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

#### Tabel: `peminjaman`
```sql
CREATE TABLE peminjaman (
    id INT PRIMARY KEY AUTO_INCREMENT,
    kode_peminjaman VARCHAR(50) UNIQUE NOT NULL,
    user_id INT NOT NULL,
    buku_id INT NOT NULL,
    tanggal_pinjam DATE NOT NULL,
    tanggal_jatuh_tempo DATE NOT NULL,
    tanggal_kembali DATE NULL,
    status ENUM('Dipinjam', 'Dikembalikan', 'Terlambat', 'Hilang') NOT NULL DEFAULT 'Dipinjam',
    metode_pinjam ENUM('Manual', 'Scan Barcode', 'Scan QR') NOT NULL DEFAULT 'Manual',
    admin_pinjam_id INT NULL,
    admin_kembali_id INT NULL,
    reminder_sent BOOLEAN DEFAULT FALSE,
    reminder_sent_at TIMESTAMP NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    FOREIGN KEY (buku_id) REFERENCES buku(id) ON DELETE CASCADE,
    FOREIGN KEY (admin_pinjam_id) REFERENCES users(id) ON DELETE SET NULL,
    FOREIGN KEY (admin_kembali_id) REFERENCES users(id) ON DELETE SET NULL,
    
    INDEX idx_user_status (user_id, status),
    INDEX idx_buku_status (buku_id, status),
    INDEX idx_jatuh_tempo (tanggal_jatuh_tempo, status),
    INDEX idx_kode (kode_peminjaman),
    INDEX idx_reminder (status, reminder_sent, tanggal_jatuh_tempo)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

#### Tabel: `pengembalian`
```sql
CREATE TABLE pengembalian (
    id INT PRIMARY KEY AUTO_INCREMENT,
    peminjaman_id INT UNIQUE NOT NULL,
    tanggal_pengembalian DATE NOT NULL,
    waktu_pengembalian TIME NOT NULL,
    kondisi_buku ENUM('Baik', 'Rusak Ringan', 'Rusak Berat', 'Hilang') NOT NULL DEFAULT 'Baik',
    keterlambatan_hari INT DEFAULT 0,
    denda DECIMAL(10,2) DEFAULT 0.00,
    status_denda ENUM('Lunas', 'Belum Lunas', 'Tidak Ada') NOT NULL DEFAULT 'Tidak Ada',
    metode_kembali ENUM('Manual', 'Scan Barcode', 'Scan QR') NOT NULL DEFAULT 'Manual',
    keterangan TEXT NULL,
    admin_id INT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    FOREIGN KEY (peminjaman_id) REFERENCES peminjaman(id) ON DELETE CASCADE,
    FOREIGN KEY (admin_id) REFERENCES users(id) ON DELETE CASCADE,
    
    INDEX idx_peminjaman (peminjaman_id),
    INDEX idx_tanggal (tanggal_pengembalian),
    INDEX idx_status_denda (status_denda)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

#### Tabel: `notifications`
```sql
CREATE TABLE notifications (
    id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT NOT NULL,
    type ENUM('reminder_jatuh_tempo', 'terlambat', 'denda', 'wishlist_available', 'info_umum') NOT NULL,
    title VARCHAR(200) NOT NULL,
    message TEXT NOT NULL,
    related_table VARCHAR(50) NULL,
    related_id INT NULL,
    is_read BOOLEAN DEFAULT FALSE,
    channel ENUM('app', 'email', 'sms', 'all') NOT NULL DEFAULT 'app',
    status ENUM('pending', 'sent', 'failed') NOT NULL DEFAULT 'pending',
    sent_at TIMESTAMP NULL,
    read_at TIMESTAMP NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    
    INDEX idx_user_read (user_id, is_read, created_at DESC),
    INDEX idx_status (status, created_at),
    INDEX idx_type (type)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

#### Tabel: `notification_logs`
```sql
CREATE TABLE notification_logs (
    id INT PRIMARY KEY AUTO_INCREMENT,
    notification_id INT NOT NULL,
    channel ENUM('email', 'sms', 'app') NOT NULL,
    recipient VARCHAR(100) NOT NULL,
    status ENUM('success', 'failed') NOT NULL,
    response TEXT NULL,
    error_message TEXT NULL,
    sent_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    FOREIGN KEY (notification_id) REFERENCES notifications(id) ON DELETE CASCADE,
    
    INDEX idx_notification (notification_id),
    INDEX idx_status_sent (status, sent_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

#### Tabel: `wishlist`
```sql
CREATE TABLE wishlist (
    id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT NOT NULL,
    buku_id INT NULL,
    judul_request VARCHAR(200) NULL,
    penulis_request VARCHAR(100) NULL,
    penerbit_request VARCHAR(100) NULL,
    alasan TEXT NULL,
    status ENUM('pending', 'approved', 'rejected', 'available') NOT NULL DEFAULT 'pending',
    prioritas INT DEFAULT 0,
    admin_note TEXT NULL,
    notified BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    FOREIGN KEY (buku_id) REFERENCES buku(id) ON DELETE CASCADE,
    
    INDEX idx_user_status (user_id, status),
    INDEX idx_buku_status (buku_id, status),
    INDEX idx_status_prioritas (status, prioritas DESC),
    UNIQUE KEY unique_user_buku (user_id, buku_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

#### Tabel: `reviews`
```sql
CREATE TABLE reviews (
    id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT NOT NULL,
    buku_id INT NOT NULL,
    peminjaman_id INT NOT NULL,
    rating INT NOT NULL CHECK (rating BETWEEN 1 AND 5),
    review TEXT NULL,
    is_approved BOOLEAN DEFAULT TRUE,
    likes INT DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    FOREIGN KEY (buku_id) REFERENCES buku(id) ON DELETE CASCADE,
    FOREIGN KEY (peminjaman_id) REFERENCES peminjaman(id) ON DELETE CASCADE,
    
    INDEX idx_buku_approved (buku_id, is_approved, rating DESC),
    INDEX idx_user_buku (user_id, buku_id),
    INDEX idx_likes (likes DESC),
    UNIQUE KEY unique_user_peminjaman (user_id, peminjaman_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

#### Tabel: `review_likes`
```sql
CREATE TABLE review_likes (
    id INT PRIMARY KEY AUTO_INCREMENT,
    review_id INT NOT NULL,
    user_id INT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    FOREIGN KEY (review_id) REFERENCES reviews(id) ON DELETE CASCADE,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    
    INDEX idx_review (review_id),
    UNIQUE KEY unique_review_user (review_id, user_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

#### Tabel: `activity_logs`
```sql
CREATE TABLE activity_logs (
    id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT NOT NULL,
    action VARCHAR(100) NOT NULL,
    table_name VARCHAR(50) NULL,
    record_id INT NULL,
    description TEXT NOT NULL,
    ip_address VARCHAR(45) NOT NULL,
    user_agent TEXT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    
    INDEX idx_user_created (user_id, created_at DESC),
    INDEX idx_action_created (action, created_at DESC)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

#### Tabel: `analytics_daily`
```sql
CREATE TABLE analytics_daily (
    id INT PRIMARY KEY AUTO_INCREMENT,
    tanggal DATE UNIQUE NOT NULL,
    total_kunjungan INT DEFAULT 0,
    total_peminjaman INT DEFAULT 0,
    total_pengembalian INT DEFAULT 0,
    total_keterlambatan INT DEFAULT 0,
    total_denda DECIMAL(10,2) DEFAULT 0.00,
    siswa_aktif INT DEFAULT 0,
    buku_terpopuler_id INT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    FOREIGN KEY (buku_terpopuler_id) REFERENCES buku(id) ON DELETE SET NULL,
    
    INDEX idx_tanggal (tanggal DESC)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

#### Tabel: `analytics_monthly`
```sql
CREATE TABLE analytics_monthly (
    id INT PRIMARY KEY AUTO_INCREMENT,
    tahun INT NOT NULL,
    bulan INT NOT NULL CHECK (bulan BETWEEN 1 AND 12),
    total_kunjungan INT DEFAULT 0,
    total_peminjaman INT DEFAULT 0,
    total_pengembalian INT DEFAULT 0,
    total_keterlambatan INT DEFAULT 0,
    total_denda DECIMAL(10,2) DEFAULT 0.00,
    siswa_teraktif_id INT NULL,
    buku_terpopuler_id INT NULL,
    rata_peminjaman_per_hari DECIMAL(5,2) DEFAULT 0.00,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    FOREIGN KEY (siswa_teraktif_id) REFERENCES users(id) ON DELETE SET NULL,
    FOREIGN KEY (buku_terpopuler_id) REFERENCES buku(id) ON DELETE SET NULL,
    
    UNIQUE KEY unique_tahun_bulan (tahun, bulan),
    INDEX idx_tahun_bulan (tahun DESC, bulan DESC)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

#### Tabel: `settings`
```sql
CREATE TABLE settings (
    id INT PRIMARY KEY AUTO_INCREMENT,
    setting_key VARCHAR(100) UNIQUE NOT NULL,
    setting_value TEXT NOT NULL,
    setting_type ENUM('string', 'integer', 'boolean', 'json') NOT NULL DEFAULT 'string',
    deskripsi TEXT NULL,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    INDEX idx_key (setting_key)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- Default Settings
INSERT INTO settings (setting_key, setting_value, setting_type, deskripsi) VALUES
('durasi_pinjam', '7', 'integer', 'Durasi peminjaman buku dalam hari'),
('denda_per_hari', '1000', 'integer', 'Denda keterlambatan per hari (Rupiah)'),
('max_pinjam', '3', 'integer', 'Maksimal buku yang dapat dipinjam per siswa'),
('reminder_h_minus', '1', 'integer', 'Kirim reminder H-minus berapa hari'),
('email_enabled', 'true', 'boolean', 'Enable notifikasi email'),
('sms_enabled', 'false', 'boolean', 'Enable notifikasi SMS'),
('app_notif_enabled', 'true', 'boolean', 'Enable notifikasi in-app'),
('barcode_enabled', 'true', 'boolean', 'Enable barcode scanning'),
('qr_enabled', 'true', 'boolean', 'Enable QR code scanning'),
('auto_analytics', 'true', 'boolean', 'Generate analytics otomatis'),
('prediction_enabled', 'true', 'boolean', 'Enable prediksi ML');
```

### 4.3 Database Triggers

#### Trigger: Update Rating Buku
```sql
DELIMITER $

CREATE TRIGGER after_review_insert
AFTER INSERT ON reviews
FOR EACH ROW
BEGIN
    UPDATE buku 
    SET 
        rating_avg = (
            SELECT AVG(rating) 
            FROM reviews 
            WHERE buku_id = NEW.buku_id 
            AND is_approved = TRUE
        ),
        total_rating = (
            SELECT COUNT(*) 
            FROM reviews 
            WHERE buku_id = NEW.buku_id 
            AND is_approved = TRUE
        )
    WHERE id = NEW.buku_id;
END$

CREATE TRIGGER after_review_update
AFTER UPDATE ON reviews
FOR EACH ROW
BEGIN
    UPDATE buku 
    SET 
        rating_avg = (
            SELECT AVG(rating) 
            FROM reviews 
            WHERE buku_id = NEW.buku_id 
            AND is_approved = TRUE
        ),
        total_rating = (
            SELECT COUNT(*) 
            FROM reviews 
            WHERE buku_id = NEW.buku_id 
            AND is_approved = TRUE
        )
    WHERE id = NEW.buku_id;
END$

DELIMITER ;
```

#### Trigger: Update Counter Likes
```sql
DELIMITER $

CREATE TRIGGER after_review_like_insert
AFTER INSERT ON review_likes
FOR EACH ROW
BEGIN
    UPDATE reviews 
    SET likes = likes + 1 
    WHERE id = NEW.review_id;
END$

CREATE TRIGGER after_review_like_delete
AFTER DELETE ON review_likes
FOR EACH ROW
BEGIN
    UPDATE reviews 
    SET likes = likes - 1 
    WHERE id = OLD.review_id;
END$

DELIMITER ;
```

---

## 5. FLOWCHART SISTEM

### 5.1 Flowchart Login & Authentication

```
                    START
                      |
                      v
            [Buka Halaman Login]
                      |
                      v
          Input Username & Password
                      |
                      v
             Klik "Login"
                      |
                      v
        +-------------+-------------+
        |                           |
        v                           v
  [Validasi Form]            [Validasi Database]
   - Username kosong?          - User exists?
   - Password kosong?          - Password match?
        |                           |
        +-------------+-------------+
                      |
                      v
                     END
```

---

## 6. FITUR-FITUR UTAMA

### 6.1 Fitur Buku Tamu

**Untuk Siswa:**
- ✅ Check-in dengan pilihan tujuan (Baca Buku/Pinjam Buku/Moving Class)
- ✅ Check-out otomatis atau manual
- ✅ View history kunjungan pribadi
- ✅ Statistik kunjungan (harian/bulanan/tahunan)

**Untuk Admin:**
- ✅ Monitor kunjungan real-time
- ✅ Laporan kunjungan bulanan
- ✅ Export laporan (PDF/Excel)
- ✅ Ranking siswa paling aktif
- ✅ Analisis per tujuan kunjungan

### 6.2 Fitur Manajemen Buku

**CRUD Buku:**
- ✅ Tambah buku baru dengan auto-generate barcode & QR
- ✅ Edit informasi buku
- ✅ Hapus buku (soft delete jika pernah dipinjam)
- ✅ Upload foto cover buku
- ✅ Kategori per tingkat kelas (X/XI/XII/Umum)

**Advanced Features:**
- ✅ Bulk import via Excel
- ✅ Print label barcode/QR untuk buku
- ✅ Tracking lokasi rak
- ✅ Filter & search multi-kriteria
- ✅ View rating & review per buku

### 6.3 Fitur Peminjaman

**Untuk Siswa:**
- ✅ Browse & search buku dengan filter
- ✅ Pinjam via manual atau scan barcode/QR
- ✅ View detail buku (cover, rating, review, stok)
- ✅ View peminjaman aktif & history
- ✅ Notifikasi H-1 sebelum jatuh tempo
- ✅ Info denda jika terlambat

**Untuk Admin:**
- ✅ Proses peminjaman manual untuk siswa
- ✅ View all peminjaman (filter by status/siswa/buku)
- ✅ Export laporan peminjaman
- ✅ Alert buku yang harus dikembalikan hari ini

**Business Rules:**
- Maksimal 3 buku per siswa
- Durasi pinjam: 7 hari (configurable)
- Siswa dengan denda belum lunas tidak bisa pinjam
- Stok real-time tracking

### 6.4 Fitur Pengembalian & Denda

**Proses Pengembalian:**
- ✅ Scan barcode/QR atau input manual
- ✅ Kalkulasi denda otomatis
- ✅ Input kondisi buku (Baik/Rusak/Hilang)
- ✅ Generate kwitansi denda (PDF)
- ✅ Notifikasi otomatis ke siswa

**Manajemen Denda:**
- ✅ Track status denda (Lunas/Belum Lunas)
- ✅ Laporan denda per periode
- ✅ Reminder denda belum lunas
- ✅ History pembayaran denda

**Kwitansi Denda:**
```
┌─────────────────────────────────────────────┐
│         PERPUSTAKAAN SEKOLAH XYZ            │
│           KWITANSI DENDA                    │
├─────────────────────────────────────────────┤
│ No. Kwitansi: KWT-20250119-001              │
│ Tanggal: 19 November 2025                   │
│                                             │
│ Nama Siswa: Ahmad Fauzi                     │
│ NIS: 12345                                  │
│ Kelas: XI IPA 1                             │
│                                             │
│ Detail Keterlambatan:                       │
│ Judul Buku: Laskar Pelangi                  │
│ Kode Peminjaman: PJM-20251105-023           │
│ Tanggal Pinjam: 05 Nov 2025                 │
│ Tanggal Jatuh Tempo: 12 Nov 2025            │
│ Tanggal Kembali: 19 Nov 2025                │
│                                             │
│ Keterlambatan: 7 hari                       │
│ Denda per Hari: Rp 1.000                    │
│ Total Denda: Rp 7.000                       │
│                                             │
│ Status: BELUM LUNAS                         │
│                                             │
│ Petugas: Admin Perpustakaan                 │
│ Tanda Tangan: _______________               │
└─────────────────────────────────────────────┘
```

### 6.5 Fitur Notifikasi Multi-Channel

**A. Notifikasi Email**
- Template HTML responsive
- Support attachment (kwitansi PDF)
- SMTP configuration via settings

**Jenis Email:**
1. **Reminder H-1 Jatuh Tempo**
   - Subject: "Pengingat: Buku [Judul] Jatuh Tempo Besok"
   - Content: Detail peminjaman, link perpanjang (optional)

2. **Notifikasi Keterlambatan**
   - Subject: "Pemberitahuan: Keterlambatan Pengembalian Buku"
   - Content: Hari keterlambatan, denda, instruksi pengembalian

3. **Notifikasi Denda**
   - Subject: "Kwitansi Denda Keterlambatan"
   - Content: Detail denda, attachment kwitansi PDF

4. **Wishlist Available**
   - Subject: "Buku yang Kamu Request Sudah Tersedia!"
   - Content: Detail buku, link untuk pinjam

**B. Notifikasi SMS**
- Format singkat (max 160 karakter)
- Support provider: Twilio, Nexmo, Zenziva
- Configurable via settings

**C. Notifikasi In-App**
- Real-time notification badge
- Dropdown notification list
- Mark as read functionality
- Auto-refresh every 30 seconds

**Setting Preferensi:**
```javascript
// User Settings
{
  "notifikasi_email": true,
  "notifikasi_sms": false,
  "notifikasi_app": true
}
```

### 6.6 Fitur Barcode & QR Code

**Generate Barcode/QR:**
- Auto-generate saat input buku baru
- Format Barcode: BK00000123 (Code128)
- Format QR: JSON data buku
- Save as image (PNG/SVG)

**QR Code Data Structure:**
```json
{
  "type": "buku",
  "id": 123,
  "kode_buku": "BK-2025-001",
  "judul": "Laskar Pelangi",
  "timestamp": 1700380800
}
```

**Scanner Implementation:**
- HTML5 Camera API (getUserMedia)
- Support barcode: Code128, EAN-13
- Support QR Code
- Fallback to manual input jika camera tidak tersedia

**Use Cases:**
1. **Peminjaman**: Scan buku → Auto detect → Confirm pinjam
2. **Pengembalian**: Scan buku → Find active loan → Process return
3. **Inventory**: Scan buku → View detail & stock

### 6.7 Fitur Wishlist & Request Buku

**Wishlist Buku Existing:**
- Add/remove buku ke wishlist
- Notifikasi otomatis saat buku tersedia
- View all wishlist items

**Request Buku Baru:**
- Form request dengan alasan
- Prioritas berdasarkan jumlah requester
- Admin approval workflow
- Notifikasi status (approved/rejected/available)

**Admin Panel - Wishlist Management:**
```
┌──────────────────────────────────────────────────┐
│ WISHLIST MANAGEMENT                              │
├──────────────────────────────────────────────────┤
│ Filter: [All] [Pending] [Approved] [Available]  │
│ Sort: [Prioritas ▼] [Terbaru] [A-Z]            │
├──────────────────────────────────────────────────┤
│                                                  │
│ ⭐⭐⭐⭐⭐ Harry Potter and the...                 │
│ 12 siswa request | Status: Pending               │
│ [View Details] [Approve] [Reject]                │
│                                                  │
│ ⭐⭐⭐⭐ Atomic Habits                             │
│ 8 siswa request | Status: Pending                │
│ [View Details] [Approve] [Reject]                │
│                                                  │
│ ⭐⭐⭐ Rich Dad Poor Dad                          │
│ 3 siswa request | Status: Approved               │
│ [Mark as Available]                              │
│                                                  │
└──────────────────────────────────────────────────┘
```

### 6.8 Fitur Rating & Review

**Review System:**
- Star rating: 1-5 (required)
- Text review: max 500 karakter (optional)
- Hanya bisa review buku yang pernah dipinjam
- One review per peminjaman

**Like System:**
- Siswa lain bisa like review yang helpful
- Sort review by likes
- Toggle like/unlike

**Display:**
- Aggregate rating per buku (average)
- Total review count
- Filter review by rating (5★, 4★, dll)
- Sort: Terbaru, Rating Tertinggi, Paling Banyak Like

**Moderasi Admin:**
- Admin bisa delete review tidak pantas
- Auto-approve atau manual approve (configurable)

### 6.9 Fitur Analytics & Reporting

**A. Dashboard Admin - Overview**

**KPI Cards:**
- 📚 Total Buku
- 👥 Kunjungan Hari Ini
- 📖 Peminjaman Aktif
- ⚠️ Keterlambatan
- 💰 Total Denda Bulan Ini

**Charts:**
1. **Line Chart**: Tren Kunjungan & Peminjaman (30 hari)
2. **Pie Chart**: Distribusi Kategori Buku
3. **Bar Chart**: Peak Hours (jam tersibuk)
4. **Bar Chart**: Top 5 Buku Populer
5. **Table**: Top 5 Siswa Aktif

**B. Analytics Lanjutan**

**1. Tren & Prediksi**
- Grafik tren peminjaman 6 bulan terakhir
- Prediksi 30 hari ke depan (Linear Regression)
- Confidence level (R-squared)
- Rekomendasi aksi

**2. Analisis Perilaku**
- Rata-rata durasi pinjam per kategori
- Tingkat keterlambatan per kelas
- Pola peminjaman (repeat borrower)
- Wishlist trends

**3. Laporan Keuangan**
- Total denda terkumpul per periode
- Status denda (Lunas/Belum Lunas)
- Grafik denda per bulan
- List denda belum lunas

**C. Laporan Export**
- Format: PDF, Excel, CSV
- Laporan tersedia:
  - Laporan Kunjungan Bulanan
  - Laporan Peminjaman per Periode
  - Laporan Denda
  - Laporan Buku Populer
  - Laporan Aktivitas Siswa

**D. Machine Learning - Prediksi**

**Simple Linear Regression:**
```
y = mx + b

Where:
y = Predicted borrowing
m = Slope (trend)
x = Day number
b = Intercept
```

**Output:**
- Prediksi jumlah peminjaman per hari (30 hari ke depan)
- Trend: Increasing/Decreasing
- Confidence: R² value

**Rekomendasi Otomatis:**
1. Buku yang perlu ditambah copy-nya (high demand)
2. Buku baru yang perlu dibeli (based on wishlist)
3. Waktu terbaik untuk maintenance (low traffic)

---

## 7. ARSITEKTUR SISTEM

### 7.1 Arsitektur 3-Tier

```
┌─────────────────────────────────────────────────┐
│           PRESENTATION LAYER (Frontend)         │
├─────────────────────────────────────────────────┤
│                                                 │
│  ┌─────────────┐      ┌──────────────┐        │
│  │   Web UI    │      │  Mobile Web  │        │
│  │  (Desktop)  │      │  (Responsive)│        │
│  └─────────────┘      └──────────────┘        │
│                                                 │
│  Technologies:                                  │
│  - HTML5, CSS3 (Tailwind CSS)                  │
│  - JavaScript (Vanilla / Vue.js)               │
│  - Chart.js, JsQR, Quagga                     │
│                                                 │
└─────────────────────────────────────────────────┘
                    ↕ HTTP/HTTPS
┌─────────────────────────────────────────────────┐
│          APPLICATION LAYER (Backend)            │
├─────────────────────────────────────────────────┤
│                                                 │
│  ┌──────────────────────────────────────────┐  │
│  │        Laravel / Node.js                 │  │
│  ├──────────────────────────────────────────┤  │
│  │                                          │  │
│  │  • Controllers                           │  │
│  │  • Services (Business Logic)            │  │
│  │  • Middleware (Auth, CORS)              │  │
│  │  • API Routes                            │  │
│  │  • Jobs & Queue (Notifications)         │  │
│  │  • Cron Jobs (Scheduler)                │  │
│  │                                          │  │
│  └──────────────────────────────────────────┘  │
│                                                 │
│  ┌──────────────────────────────────────────┐  │
│  │       External Services                  │  │
│  ├──────────────────────────────────────────┤  │
│  │  • SMTP (Email)                          │  │
│  │  • Twilio (SMS)                          │  │
│  │  • Cloud Storage (S3/Local)             │  │
│  └──────────────────────────────────────────┘  │
│                                                 │
└─────────────────────────────────────────────────┘
                    ↕ SQL Queries
┌─────────────────────────────────────────────────┐
│            DATA LAYER (Database)                │
├─────────────────────────────────────────────────┤
│                                                 │
│  ┌──────────────────────────────────────────┐  │
│  │          MySQL / PostgreSQL              │  │
│  ├──────────────────────────────────────────┤  │
│  │                                          │  │
│  │  Tables:                                 │  │
│  │  • users, buku, peminjaman               │  │
│  │  • pengembalian, notifications           │  │
│  │  • wishlist, reviews, analytics          │  │
│  │  • activity_logs, settings               │  │
│  │                                          │  │
│  └──────────────────────────────────────────┘  │
│                                                 │
│  ┌──────────────────────────────────────────┐  │
│  │          File Storage                    │  │
│  ├──────────────────────────────────────────┤  │
│  │  • Foto Cover Buku                       │  │
│  │  • Foto Profil User                      │  │
│  │  • QR Code Images                        │  │
│  │  • Barcode Images                        │  │
│  │  • PDF Kwitansi                          │  │
│  └──────────────────────────────────────────┘  │
│                                                 │
└─────────────────────────────────────────────────┘
```

### 7.2 Request Flow

**Example: Siswa Pinjam Buku**

```
1. USER ACTION
   Siswa → Click "Pinjam Buku"
   
2. FRONTEND
   JavaScript → Send POST /api/peminjaman
   Body: { buku_id: 123 }
   Header: Authorization: Bearer <token>
   
3. BACKEND - Middleware
   • AuthMiddleware: Verify token
   • RoleMiddleware: Check role = 'siswa'
   
4. BACKEND - Controller
   PeminjamanController@store()
   
5. BACKEND - Service Layer
   PeminjamanService@createPeminjaman()
   • Validasi stok buku
   • Validasi max pinjam siswa
   • Validasi denda belum lunas
   
6. DATABASE - Transactions
   BEGIN TRANSACTION
   • INSERT peminjaman
   • UPDATE buku (stok -1)
   • INSERT activity_log
   COMMIT
   
7. BACKEND - Response
   Return JSON:
   {
     "success": true,
     "data": { peminjaman details },
     "message": "Berhasil meminjam buku"
   }
   
8. FRONTEND
   Update UI:
   • Refresh peminjaman aktif
   • Show success notification
   • Update badge counter
```

### 7.3 Folder Structure (Laravel)

```
library-system/
├── app/
│   ├── Console/
│   │   └── Kernel.php (Cron jobs)
│   ├── Http/
│   │   ├── Controllers/
│   │   │   ├── Auth/
│   │   │   │   └── LoginController.php
│   │   │   ├── Admin/
│   │   │   │   ├── BukuController.php
│   │   │   │   ├── PengembalianController.php
│   │   │   │   ├── LaporanController.php
│   │   │   │   └── AnalyticsController.php
│   │   │   └── Siswa/
│   │   │       ├── DashboardController.php
│   │   │       ├── BukuTamuController.php
│   │   │       ├── PeminjamanController.php
│   │   │       ├── WishlistController.php
│   │   │       └── ReviewController.php
│   │   ├── Middleware/
│   │   │   ├── Authenticate.php
│   │   │   ├── RoleMiddleware.php
│   │   │   └── CheckDenda.php
│   │   └── Requests/
│   │       ├── PeminjamanRequest.php
│   │       └── ReviewRequest.php
│   ├── Models/
│   │   ├── User.php
│   │   ├── Buku.php
│   │   ├── Peminjaman.php
│   │   ├── Pengembalian.php
│   │   ├── Notification.php
│   │   ├── Wishlist.php
│   │   ├── Review.php
│   │   └── AnalyticsDaily.php
│   ├── Services/
│   │   ├── PeminjamanService.php
│   │   ├── PengembalianService.php
│   │   ├── NotificationService.php
│   │   ├── BarcodeService.php
│   │   ├── AnalyticsService.php
│   │   └── PredictionService.php
│   └── Jobs/
│       ├── SendEmailNotification.php
│       └── SendSMSNotification.php
├── database/
│   ├── migrations/
│   │   ├── 2025_01_01_create_users_table.php
│   │   ├── 2025_01_02_create_buku_table.php
│   │   ├── 2025_01_03_create_peminjaman_table.php
│   │   └── ...
│   ├── seeders/
│   │   ├── UserSeeder.php
│   │   ├── BukuSeeder.php
│   │   └── SettingSeeder.php
│   └── factories/
├── public/
│   ├── css/
│   ├── js/
│   ├── images/
│   ├── uploads/
│   │   ├── covers/
│   │   ├── profiles/
│   │   ├── qrcodes/
│   │   └── barcodes/
│   └── index.php
├── resources/
│   ├── views/
│   │   ├── layouts/
│   │   │   ├── app.blade.php
│   │   │   ├── admin.blade.php
│   │   │   └── siswa.blade.php
│   │   ├── auth/
│   │   │   └── login.blade.php
│   │   ├── admin/
│   │   │   ├── dashboard.blade.php
│   │   │   ├── buku/
│   │   │   ├── pengembalian/
│   │   │   └── laporan/
│   │   └── siswa/
│   │       ├── dashboard.blade.php
│   │       ├── buku-tamu.blade.php
│   │       ├── daftar-buku.blade.php
│   │       └── riwayat.blade.php
│   └── js/
│       ├── scanner.js
│       ├── notifications.js
│       └── charts.js
├── routes/
│   ├── web.php
│   └── api.php
├── storage/
│   ├── app/
│   ├── logs/
│   └── framework/
├── tests/
│   ├── Feature/
│   └── Unit/
├── .env
├── composer.json
└── artisan
```

---

## 8. API ENDPOINTS

### 8.1 Authentication

```
POST   /api/auth/login
POST   /api/auth/logout
POST   /api/auth/register (optional)
GET    /api/auth/me
POST   /api/auth/refresh-token
```

### 8.2 Buku Tamu

```
POST   /api/buku-tamu/check-in
POST   /api/buku-tamu/check-out
GET    /api/buku-tamu/my-history
GET    /api/buku-tamu/today (Admin)
GET    /api/buku-tamu/report (Admin)
```

### 8.3 Buku

```
GET    /api/buku (list all, with filters)
GET    /api/buku/{id} (detail)
POST   /api/buku (Admin - create)
PUT    /api/buku/{id} (Admin - update)
DELETE /api/buku/{id} (Admin - delete)
POST   /api/buku/scan (scan barcode/QR)
GET    /api/buku/generate-qr/{id} (Admin)
POST   /api/buku/import (Admin - bulk import)
```

### 8.4 Peminjaman

```
GET    /api/peminjaman (list, filter by status/user)
GET    /api/peminjaman/{id} (detail)
POST   /api/peminjaman (create - pinjam buku)
GET    /api/peminjaman/my-loans (siswa)
GET    /api/peminjaman/active (siswa - aktif saja)
GET    /api/peminjaman/history (siswa - history)
```

### 8.5 Pengembalian

```
POST   /api/pengembalian (Admin - proses pengembalian)
GET    /api/pengembalian/{peminjaman_id} (cek data pengembalian)
GET    /api/pengembalian/calculate-denda/{peminjaman_id}
GET    /api/pengembalian/kwitansi/{id} (download PDF)
```

### 8.6 Notifications

```
GET    /api/notifications (list)
GET    /api/notifications/unread (count + list)
PUT    /api/notifications/{id}/read (mark as read)
PUT    /api/notifications/read-all
DELETE /api/notifications/{id}
```

### 8.7 Wishlist

```
GET    /api/wishlist (my wishlist)
POST   /api/wishlist (add to wishlist)
DELETE /api/wishlist/{id} (remove)
POST   /api/wishlist/request (request buku baru)
GET    /api/wishlist/management (Admin - all requests)
PUT    /api/wishlist/{id}/approve (Admin)
PUT    /api/wishlist/{id}/reject (Admin)
PUT    /api/wishlist/{id}/mark-available (Admin)
```

### 8.8 Reviews

```
GET    /api/reviews/buku/{buku_id} (all reviews for buku)
POST   /api/reviews (create review)
PUT    /api/reviews/{id} (update review)
DELETE /api/reviews/{id} (delete - user/admin)
POST   /api/reviews/{id}/like (toggle like)
GET    /api/reviews/management (Admin - moderasi)
```

### 8.9 Analytics

```
GET    /api/analytics/dashboard (Admin - overview)
GET    /api/analytics/prediction (prediksi tren)
GET    /api/analytics/behavior (analisis perilaku)
GET    /api/analytics/financial (laporan denda)
GET    /api/analytics/books-recommendation (rekomendasi)
```

### 8.10 Reports

```
GET    /api/reports/kunjungan?month=11&year=2025
GET    /api/reports/peminjaman?start=2025-11-01&end=2025-11-30
GET    /api/reports/denda?month=11&year=2025
POST   /api/reports/export (export to PDF/Excel)
```

### 8.11 Settings

```
GET    /api/settings (all settings)
GET    /api/settings/{key} (single setting)
PUT    /api/settings/{key} (Admin - update)
```

---

## 9. SECURITY & AUTHORIZATION

### 9.1 Authentication

**Method**: JWT (JSON Web Token)

**Login Flow:**
```
1. User submit username + password
2. Backend verify credentials
3. Generate JWT token (expire: 24 hours)
4. Return token to frontend
5. Frontend store token (localStorage/sessionStorage)
6. Include token in every request header:
   Authorization: Bearer <token>
```

**Token Payload:**
```json
{
  "user_id": 123,
  "username": "ahmad",
  "role": "siswa",
  "iat": 1700380800,
  "exp": 1700467200
}
```

### 9.2 Authorization (RBAC)

**Roles:**
- `admin`: Full access
- `siswa`: Limited access

**Permission Matrix:**

| Feature | Admin | Siswa |
|---------|-------|-------|
| Login/Logout | ✅ | ✅ |
| View Dashboard | ✅ | ✅ |
| Buku Tamu Check-in | ✅ | ✅ |
| View Daftar Buku | ✅ | ✅ |
| Pinjam Buku | ✅ | ✅ |
| View My Loans | ✅ | ✅ |
| Wishlist | ✅ | ✅ |
| Review Buku | ✅ | ✅ |
| **CRUD Buku** | ✅ | ❌ |
| **Proses Pengembalian** | ✅ | ❌ |
| **View All Loans** | ✅ | ❌ |
| **Laporan** | ✅ | ❌ |
| **Analytics** | ✅ | ❌ |
| **Wishlist Management** | ✅ | ❌ |
| **Settings** | ✅ | ❌ |

### 9.3 Security Best Practices

**1. Password Security:**
- Hash menggunakan bcrypt (cost: 12)
- Min length: 8 karakter
- Kombinasi huruf, angka, simbol (optional)

**2. SQL Injection Prevention:**
- Gunakan Prepared Statements
- ORM (Eloquent/Sequelize)
- Never concat user input ke SQL

**3. XSS Prevention:**
- Escape output (htmlspecialchars)
- Content Security Policy (CSP) header
- Validate & sanitize input

**4. CSRF Protection:**
- CSRF token untuk form POST/PUT/DELETE
- Verify token di backend
- Laravel: @csrf blade directive

**5. Rate Limiting:**
- API rate limit: 60 requests/minute per user
- Login attempts: 5 failed → lock 15 menit

**6. File Upload Security:**
- Validate file type (whitelist)
- Max file size: 2MB untuk cover, 5MB untuk QR
- Rename file (UUID)
- Store di luar web root (jika mungkin)

**7. HTTPS:**
- Force HTTPS di production
- Secure cookies (httpOnly, secure, sameSite)

**8. Input Validation:**
- Server-side validation (NEVER trust frontend)
- Whitelist approach
- Sanitize before saving

---

## 10. TIMELINE PENGEMBANGAN

### Fase 1: Setup & Foundation (Week 1-2)

**Week 1: Project Setup**
- ✅ Setup environment (Laravel/Node.js)
- ✅ Setup database (MySQL)
- ✅ Install dependencies
- ✅ Create database migrations
- ✅ Setup version control (Git)
- ✅ Configure .env

**Week 2: Authentication & Authorization**
- ✅ Implement login/logout
- ✅ JWT token generation
- ✅ Middleware (auth, role)
- ✅ User registration (admin)
                 Valid? -----> TIDAK -----> Tampilkan Error
                      |                          |
                      YA                         v
                      |                    Kembali ke Form
                      v
              Generate Session
                      |
                      v
              Log Activity:
              "User login"
                      |
                      v
              Update last_login
                      |
                      v
        +-------------+-------------+
        |                           |
    role = 'admin'            role = 'siswa'
        |                           |
        v                           v
  Redirect ke                 Redirect ke
  Dashboard Admin             Dashboard Siswa
        |                           |
        +-------------+-------------+
                      |
                      v
                     END
```

### 5.2 Flowchart Peminjaman Buku (Lengkap)

```
                    START
                      |
                      v
              Siswa Login
                      |
                      v
        +-------------+-------------+
        |                           |
   Pilih Metode                     |
        |                           |
        v                           v
  [Scan Buku]              [Manual Browse]
        |                           |
        v                           v
  Buka Kamera                Browse Daftar
  Scan Barcode/QR              Apply Filter
        |                      Search Buku
        v                           |
  Detect & Decode                   v
        |                    Klik Buku
        v                           |
  Cari Buku by                      |
  barcode/qr_code                   |
        |                           |
        +-------------+-------------+
                      |
                      v
          Buku Ditemukan? -----> TIDAK -----> Error Message
                      |                              |
                      YA                             v
                      |                            END
                      v
          Tampilkan Detail Buku:
          - Cover, Judul, Penulis
          - Rating & Review
          - Stok Tersedia
                      |
                      v
          Siswa Klik "Pinjam"
                      |
                      v
    +-----------------+-----------------+
    |                                   |
    v                                   v
VALIDASI 1:                       VALIDASI 2:
Stok > 0?                         Peminjaman Aktif < 3?
    |                                   |
   TIDAK                               TIDAK
    |                                   |
    v                                   v
"Buku habis"                      "Maksimal 3 buku"
[+ Wishlist]                            |
    |                                   v
    v                                  END
   END
    |
   YA
    |
    v
VALIDASI 3:
Ada Denda Belum Lunas?
    |
   YA
    |
    v
"Selesaikan denda dulu"
    |
    v
   END
    |
   TIDAK
    |
    v
VALIDASI 4:
Sedang pinjam buku yang sama?
    |
   YA
    |
    v
"Anda sedang pinjam buku ini"
    |
    v
   END
    |
   TIDAK
    |
    v
PROSES PEMINJAMAN:
1. Generate kode_peminjaman
2. Insert record peminjaman
3. Update stok buku (-1)
4. Update total_dipinjam (+1)
5. Log aktivitas
    |
    v
Tampilkan Konfirmasi:
- Kode Peminjaman
- Tanggal Jatuh Tempo
- Info Denda
    |
    v
   END
```

### 5.3 Flowchart Pengembalian & Denda

```
                    START
                      |
                      v
              Admin Login
                      |
                      v
        Menu "Pengembalian Buku"
                      |
                      v
        +-------------+-------------+
        |             |             |
        v             v             v
  [Scan Buku]   [Input Kode]  [Cari Siswa]
        |             |             |
        v             v             v
  Scan QR/      Input Kode    Cari by NIS/
  Barcode       Peminjaman    Nama Siswa
        |             |             |
        +-------------+-------------+
                      |
                      v
          Cari Peminjaman Aktif
                      |
                      v
          Data Ditemukan? -----> TIDAK -----> Error
                      |                          |
                      YA                         v
                      |                         END
                      v
          Tampilkan Detail:
          - Info Siswa & Foto
          - Info Buku & Cover
          - Tgl Pinjam
          - Tgl Jatuh Tempo
          - Hari Ini
                      |
                      v
          HITUNG KETERLAMBATAN:
          keterlambatan = TODAY - jatuh_tempo
                      |
                      v
          keterlambatan > 0?
                      |
        +-------------+-------------+
        |                           |
       YA                          TIDAK
        |                           |
        v                           v
  HITUNG DENDA:                   denda = 0
  denda = keterlambatan          status = "Tepat Waktu"
          × denda_per_hari              |
        |                               |
        v                               |
  Tampilkan:                            |
  "⚠️ TERLAMBAT"                        |
  "Denda: Rp XXX"                       |
  [Generate Kwitansi]                   |
        |                               |
        +-------------+-----------------+
                      |
                      v
          Admin Input Kondisi Buku:
          ○ Baik
          ○ Rusak Ringan
          ○ Rusak Berat
          ○ Hilang
                      |
                      v
          Admin Input Keterangan
          (Optional)
                      |
                      v
          Admin Klik
          "Proses Pengembalian"
                      |
                      v
          PROSES PENGEMBALIAN:
          1. Update peminjaman:
             - tgl_kembali = TODAY
             - status = "Dikembalikan"
          2. Insert pengembalian
          3. Update stok (+1)
          4. Log aktivitas
                      |
                      v
          denda > 0?
                      |
        +-------------+-------------+
        |                           |
       YA                          TIDAK
        |                           |
        v                           v
  1. Generate Kwitansi PDF      Tampilkan
  2. Kirim Notifikasi Denda     "Pengembalian
  3. Set status_denda =         Berhasil"
     "Belum Lunas"                   |
        |                            |
        v                            |
  [Print/Download Kwitansi]         |
        |                            |
        +-------------+--------------+
                      |
                      v
          CEK WISHLIST:
          Ada siswa wishlist buku ini?
                      |
        +-------------+-------------+
        |                           |
       YA                          TIDAK
        |                           |
        v                           |
  KIRIM NOTIFIKASI:                 |
  "Buku [judul] tersedia!"          |
  ke semua siswa di wishlist        |
        |                           |
        +-------------+-------------+
                      |
                      v
                     END
```

### 5.4 Flowchart Notifikasi Cron Job

```
            CRON JOB (Daily 18:00)
                      |
                      v
              START PROCESS
                      |
                      v
          QUERY Peminjaman:
          - jatuh_tempo = TOMORROW
          - status = "Dipinjam"
          - reminder_sent = FALSE
                      |
                      v
          Ada Data? -----> TIDAK -----> Log: "No reminders"
                      |                        |
                      YA                       v
                      |                       END
                      v
        ┌─────────────────────────┐
        │  LOOP Each Peminjaman   │
        └─────────────────────────┘
                      |
                      v
          Get User & Buku Data
                      |
                      v
          CEK Setting Notifikasi User
                      |
          +-----------|----------+
          |           |          |
          v           v          v
    notif_email  notif_sms  notif_app
          |           |          |
          +-----------|----------+
                      |
                      v
          Semua FALSE? -----> YA -----> Skip, Next Loop
                      |
                     TIDAK
                      |
                      v
          CREATE Notification Record:
          - type = "reminder_jatuh_tempo"
          - message = "[detail]"
          - status = "pending"
                      |
                      v
    +-----------------+-----------------+
    |                 |                 |
    v                 v                 v
notif_email?     notif_sms?       notif_app?
    |                 |                 |
   YA                YA                YA
    |                 |                 |
    v                 v                 v
SEND EMAIL       SEND SMS          SAVE IN DB
via SMTP         via Twilio        (Auto saved)
    |                 |                 |
    v                 v                 v
Log Result       Log Result        Mark as sent
 (success/        (success/
  failed)          failed)
    |                 |                 |
    +-----------------+-----------------+
                      |
                      v
          UPDATE Peminjaman:
          - reminder_sent = TRUE
          - reminder_sent_at = NOW()
                      |
                      v
          ┌───────────────────┐
          │   NEXT ITERATION  │
          └───────────────────┘
                      |
                      v
              END LOOP
                      |
                      v
          Log Summary:
          "Sent X reminders to Y users"
                      |
                      v
                     END
```

### 5.5 Flowchart Wishlist & Request

```
                    START
                      |
                      v
              Siswa Login
                      |
                      v
        +-------------+-------------+
        |                           |
        v                           v
  [Wishlist Existing]        [Request New]
        |                           |
        v                           v
  Browse Buku                 Klik "Request
  yang Tidak Tersedia         Buku Baru"
        |                           |
        v                           v
  Klik "❤️ Wishlist"          Form Input:
        |                      - Judul*
        v                      - Penulis
  Already Wishlist?            - Penerbit
        |                      - Alasan
   +----+----+                      |
   |         |                      v
  YA       TIDAK                Submit Form
   |         |                      |
   v         v                      v
 REMOVE    INSERT              Validasi Form
 wishlist  wishlist                 |
   |         |                      v
   |         v                  Valid? --> TIDAK --> Error
   |    Update buku                 |
   |    total_wishlist++           YA
   |         |                      |
   +----+----+                      v
        |                       INSERT wishlist:
        v                       - buku_id = NULL
  Show Success                  - judul_request
        |                       - status = "pending"
        v                           |
       END                          v
                               Cek: Buku sama
                               sudah direquest?
                                    |
                        +-----------+-----------+
                        |                       |
                       YA                      TIDAK
                        |                       |
                        v                       v
                  Update prioritas          prioritas = 1
                  (count++) di record
                  yang sudah ada
                        |                       |
                        +-----------+-----------+
                                    |
                                    v
                            Kirim Notif ke Admin
                                    |
                                    v
                            Show "Request Sent"
                                    |
                                    v
                                   END

--- ADMIN REVIEW PROCESS ---

                    START
                      |
                      v
              Admin Login
                      |
                      v
        Menu "Wishlist Management"
                      |
                      v
          Tampilkan List Request
          (Sorted by prioritas DESC)
                      |
                      v
          Admin Pilih Request
                      |
                      v
          Tampilkan Detail:
          - Judul yang direquest
          - List semua requester
          - Alasan masing-masing
          - Prioritas (jumlah requester)
                      |
                      v
          Admin Pilih Action
                      |
        +-------------+-------------+-------------+
        |             |             |             |
        v             v             v             v
   [APPROVE]     [REJECT]    [MARK AVAILABLE] [IGNORE]
        |             |             |             |
        v             v             v             v
  Update status  Update status  Link dengan     END
  = "approved"   = "rejected"   buku_id baru
        |             |             |
        v             v             v
  Input note    Input alasan  Update status
  (optional)    (required)    = "available"
        |             |             |
        v             v             v
  Kirim notif   Kirim notif   Kirim notif
  ke requester  ke requester  ke requester
  "Approved"    "Rejected:    "Buku tersedia!"
                 [alasan]"
        |             |             |
        +-------------+-------------+
                      |
                      v