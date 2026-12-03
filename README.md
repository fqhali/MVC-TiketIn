# Laporan Implementasi & Pengujian Aplikasi TIKETIN

**Nama Produk:** TIKETIN – Online Ticket Booking & Management System  
**Framework & Stack:** CodeIgniter 4.7.6, PHP 8.2, MySQL 8 / MariaDB, Bootstrap 5, Chart.js, DataTables, `html5-qrcode`  
**Acuan Spesifikasi:** `PRD_Aplikasi_TIKETIN_CodeIgniter4.pdf`

---

## 1. Ringkasan Eksekutif

Aplikasi **TIKETIN** telah selesai dibangun secara menyeluruh menggunakan pola **MVC + Service Layer** pada CodeIgniter 4. Seluruh kebutuhan fungsional dan non-fungsional pada PRD telah diimplementasikan.

---

## 2. Dokumentasi Tampilan Antarmuka (Screenshots)

### 2.1 Landing Page — Hero Section, Pencarian & Kategori (`GET /`)

Halaman utama menampilkan *hero section* bergradasi navy–biru sesuai Design System PRD (`#123B72`, `#2563EB`, `#F59E0B`, `#F1F5F9`), bilah pencarian acara dengan filter kategori, ringkasan 4 keunggulan utama platform, serta tombol filter cepat kategori acara.

![Landing Page TIKETIN - Hero Section dan Kategori](image/screenshots/01_landing_hero.png)

### 2.2 Landing Page — Acara Populer, Acara Terbaru & Footer (`GET /`)

Bagian lanjutan halaman utama menampilkan **Acara Populer** (3 kartu seimbang lengkap dengan harga mulai dan indikator sisa kuota tersedia), **Acara Terbaru** (grid 2×2 dengan badge tanggal dan informasi venue), serta *footer* responsif.

![Landing Page TIKETIN - Acara Populer, Acara Terbaru, dan Footer](image/screenshots/02_landing_events.png)

### 2.3 Katalog & Filter Jelajahi Acara (`GET /events`)

Pelanggan dapat mencari acara berdasarkan kata kunci, kategori, tanggal mulai, serta mengurutkan berdasarkan terbaru, terpopuler, tanggal terdekat, atau harga terendah. Setiap kartu acara memiliki tautan dan tombol **Pesan Tiket** yang terisolasi rapi di dalam masing-masing kartu.

![Halaman Jelajahi Acara TIKETIN](image/screenshots/03_events_catalog.png)

### 2.4 Detail Acara & Pemesanan Tiket (`GET /events/{slug}`)

Menampilkan detail jadwal, venue, penyelenggara, deskripsi lengkap, serta panel pemesanan interaktif yang menampilkan sisa kuota live (`Available = Quota - Reserved - Sold`), batas pembelian per transaksi, formulir pemesan/peserta dinamis, dan kalkulator total real-time (`Total = Subtotal + Biaya Admin - Diskon`).

![Halaman Detail Acara dan Pilihan Kategori Tiket](image/screenshots/04_event_detail.png)

### 2.5 E-Ticket Resmi & QR Code (`GET /customer/tickets/{code}`)

Begitu pembayaran terverifikasi (`Paid`), sistem secara otomatis menerbitkan e-ticket dengan nomor tiket unik, token QR kriptografis unik, QR Code SVG siap pindai, serta tombol unduh **E-Ticket PDF** (QR vektor), kirim email, dan cetak.

![Halaman E-Ticket Resmi dan QR Code](image/screenshots/05_customer_eticket.png)

### 2.6 Management Portal — Dashboard Super Admin (`GET /admin/dashboard`)

Portal pengelola menampilkan navigasi sidebar sesuai peran (Admin / Organizer / Officer), identitas akun aktif di pojok kanan atas, 4 kartu statistik KPI, grafik penjualan 14 hari terakhir (Chart.js dual-axis pendapatan & jumlah tiket), progres kuota acara populer, dan tabel transaksi terbaru.

![Dashboard Super Admin TIKETIN](image/screenshots/06_admin_dashboard.png)

### 2.7 Validasi QR Code & Check-in (`GET /admin/checkin`)

Halaman operasional untuk Ticket Officer, Event Organizer, dan Super Admin dilengkapi pemilih acara, progres kehadiran real-time, pemindai kamera QR (`html5-qrcode`), input manual/barcode scanner USB, serta riwayat check-in yang mencatat validasi sukses maupun penolakan tiket ganda.

![Halaman Validasi QR Code dan Check-in](image/screenshots/07_admin_checkin.png)

---

## 3. Arsitektur & Cakupan Implementasi PRD

### 3.1 Alur End-to-End Sistem

```mermaid
flowchart LR
    A["Organizer / Admin buat Acara & Kategori Tiket"] --> B["Customer cari Acara & pilih Tiket"]
    B --> C["BookingService: Lock & Reservasi Stok Atomik"]
    C --> D["Customer buat Pembayaran (VA/QRIS/E-Wallet/Manual)"]
    D --> E{"Payment Callback / Verifikasi"}
    E -->|Valid & Paid| F["Pindah Stok Reserved -> Sold & Terbitkan E-Ticket + QR"]
    E -->|Melewati Batas 15 Menit| G["Status Expired & Lepas Stok Reservasi"]
    F --> H["Customer Unduh E-Ticket PDF / QR"]
    H --> I["Ticket Officer Scan QR -> Status Used (1x Check-in)"]
    I --> J["Admin / Organizer Unduh Laporan PDF & Excel"]
```

### 3.2 Modul yang Diimplementasikan

| Modul | Komponen Utama | Fitur Tercakup |
| :--- | :--- | :--- |
| **Database & Migrasi** | `CreateTiketinSchema`, `TiketinSeeder`, `database/tiketin_schema.sql` | 13 tabel PRD (`roles`, `users`, `event_categories`, `events`, `ticket_categories`, `bookings`, `booking_items`, `payments`, `e_tickets`, `check_ins`, `payment_logs`, `activity_logs`, `event_officers`) + `app_settings` |
| **Auth & RBAC** | `AuthController`, `UserController`, `AuthFilter`, `RoleFilter` | Register, login, logout, lupa & reset password, CRUD user, aktif/nonaktif akun, RBAC 4 role (`admin`, `organizer`, `officer`, `customer`), proteksi CSRF & `secureheaders` |
| **Event & Ticket** | `HomeController`, `EventController`, `EventCategoryController`, `TicketController` | CRUD kategori & acara, upload poster aman (nama acak + validasi MIME + `.htaccess` anti-eksekusi), penugasan officer per acara, CRUD kategori tiket & periode penjualan |
| **Booking & Stok** | `BookingController`, `BookingService`, `ExpireBookings` CLI | Reservasi stok atomik (`FOR UPDATE`), anti-overselling, snapshot harga, batas waktu pembayaran configurable (default 15 menit), rilis stok kedaluwarsa otomatis |
| **Payment & Webhook** | `PaymentController`, `PaymentService` | VA, QRIS, E-Wallet, Transfer Bank, Konfirmasi Manual (upload bukti), endpoint `POST /webhooks/payment` dengan HMAC-SHA256 + idempotency `gateway_event_id`, audit `payment_logs`, refund, bukti transaksi PDF |
| **E-Ticket & Check-in** | `ETicketController`, `ValidationController`, `TicketService`, `QRCodeService` | Penerbitan otomatis e-ticket unik, QR Code ISO/IEC 18004 pure-PHP (SVG & PDF vektor), kamera QR scanner + manual input, check-in atomik anti-scan ganda, pembatasan otorisasi acara |
| **Reporting & Audit** | `ReportController`, `SettingController`, `ReportService`, `ActivityLogService` | Dashboard Chart.js per role, 7 laporan PRD (FR-061 s/d FR-067) dalam format **PDF** & **Excel (`.xlsx`)**, konfigurasi aplikasi, serta audit trail aktivitas |

---

## 4. Hasil Pengujian & Perbaikan

### 4.1 Pengujian Otomatis (CLI & HTTP)

| Jenis Pengujian | Perintah / Tool | Hasil |
| :--- | :--- | :--- |
| **PHP Syntax Lint** | `php -l` seluruh file `app/` (139 file) + file test | **0 error** |
| **Unit, Integrasi, UAT & Security (PRD Bab 12)** | `php spark tiketin:verify` | **18 passed, 0 failed** |
| **Live HTTP End-to-End Smoke Test (4 Role, RBAC, PDF, Excel, Webhook)** | `php tests/HttpSmokeTest.php` | **35 passed, 0 failed** |

### 4.2 Pengujian Browser Langsung & Bug yang Diperbaiki

Pengujian langsung di browser mengungkap beberapa isu visual/layout dan seluruhnya telah diperbaiki serta diverifikasi ulang:

| No | Temuan Saat Pengujian Browser | Akar Masalah | Perbaikan & Hasil Verifikasi |
| :-: | :--- | :--- | :--- |
| 1 | **Offset & tumpang tindih tombol/link kartu acara** di `/` dan `/events` (klik kartu 1 mengarah ke kartu 3, tombol kategori terblokir) | `.tk-card` tidak memiliki `position: relative`, sehingga `a.stretched-link::after` meluas keluar kartu | Menambahkan `position: relative` pada `.tk-card` dan `position-relative` pada kartu acara, serta mengubah tombol **Pesan Tiket** menjadi `<a>` ber-`z-index: 2`. **Hasil:** 0 elemen occluded; semua tombol & filter akurat. |
| 2 | **Overflow horizontal** pada kartu *Acara Terbaru* (`/`) dan widget *E-Ticket Aktif Anda* (`/customer/dashboard`) | Class `min-w-0` bukan bawaan Bootstrap 5 sehingga `text-truncate` gagal memotong judul panjang | Menambahkan utility `.min-w-0 { min-width: 0 !important; }` di `tiketin.css`. **Hasil:** Elipsis rapi, ikon chevron dan tombol aksi berada penuh di dalam kartu. |
| 3 | **Panel booking `sticky-lg-top` menutupi navbar** saat scroll di `/events/{slug}` | `z-index` sejajar dengan navbar (`1020`) | Menaikkan `z-index: 1035` pada `.tk-navbar` dan mengatur `z-index: 10` pada kartu booking. **Hasil:** Navbar selalu di atas dan dapat diklik saat scroll. |
| 4 | **Label persentase progres kehadiran tidak berubah** (`(0%)`) setelah check-in di `/admin/checkin` | JS hanya memperbarui jumlah dan progress bar tanpa elemen persentase | Menambahkan `#attPercent` dan memperbarui nilainya saat AJAX check-in sukses; merapikan tabel riwayat menjadi 3 kolom agar badge tidak terpotong. **Hasil:** Progres ter-update live menjadi `2 / 4 (50%)`. |
| 5 | **Nama & role user tidak tampil di topbar Admin** | Typo utility class `d-none sm:d-block` (Tailwind) | Diperbaiki menjadi `d-none d-sm-block` dan sidebar dibuat sticky (`100vh` scrollable). **Hasil:** Nama **Super Admin TIKETIN** dan badge **ADMIN** tampil jelas. |
| 6 | **Panah ganda pada `<select>`, orphan card homepage, & alignment badge E-Ticket** | Native picker icon Chromium, 4 kartu dalam grid 3 kolom, dan `flex-wrap` header E-Ticket | Menambahkan `appearance: none`, `::picker-icon { display: none }`, `padding-right: 2.25rem`; menampilkan 3 kartu seimbang di *Acara Populer*; merapikan flex header E-Ticket. **Hasil:** Seluruh tampilan bersih dan simetris. |

---

## 5. Panduan Singkat Menjalankan & Akun Demo

```powershell
cd "c:\ff\mtr 5\pbkk\tiketin\codeigniter4-framework-d755dca"
php spark serve
```

Akses aplikasi pada `http://localhost:8080`. Seluruh akun demo hasil seeder menggunakan password **`Password123!`**:

| Role | Email |
| :--- | :--- |
| Super Admin | `admin@tiketin.id` |
| Event Organizer | `organizer@tiketin.id` |
| Ticket Officer | `officer@tiketin.id` |
| Customer | `customer@tiketin.id` |
