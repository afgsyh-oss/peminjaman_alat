# Pinjam Alat

Aplikasi peminjaman alat praktik berbasis **PHP Native + MySQL (XAMPP)**, bertema modern dan bergambar.
Tiga role (**admin**, **petugas**, **users**), login dua cara (**scan kartu lewat kamera** dan **manual**), serta struk peminjaman
untuk printer thermal 80 mm dengan model yang sama seperti proyek kasir.

## Fitur

| Role | Fitur |
|---|---|
| Semua | Login scan kartu (QR/barcode via webcam Windows) atau username + kata sandi, dashboard ringkasan |
| Admin | Kelola alat (foto, kode, barcode, stok, kondisi), kategori, pengguna, cetak kartu QR, cetak label barcode alat, laporan (filter, cetak, ekspor CSV), log aktivitas |
| Petugas | Setujui / tolak pengajuan, terima pengembalian (denda otomatis), riwayat dan cetak struk |
| Users | Katalog alat bergambar, ajukan peminjaman, batalkan pengajuan, pantau status, riwayat dan cetak struk |

Aturan bawaan: maksimal **3 peminjaman aktif** per pengguna, denda **Rp 2.000 per hari per unit**, stok berkurang saat disetujui dan bertambah saat dikembalikan.

## Kebutuhan

| Komponen | Versi yang dipakai |
|---|---|
| XAMPP (Apache + MySQL/MariaDB) | MariaDB 10.4, PHP 8.2 |
| Browser | Chrome atau Edge terbaru (untuk kamera) |
| Webcam | Bawaan laptop atau USB |
| Printer struk (opsional) | EPSON TM-T82X, kertas roll 80 mm |

## Cara instal

1. Salin folder proyek ke `C:\xampp\htdocs\peminjaman_alat`.
2. Jalankan **Apache** dan **MySQL** di XAMPP Control Panel.
3. Buka `http://localhost/phpmyadmin`, buat database kosong `db_peminjaman_alat` (collation `utf8mb4_general_ci`).
4. Pilih database itu, tab **Import**, impor **berurutan**:
   1. `database/db_peminjaman_alat.sql`
   2. `database/migrasi_01_kartu.sql` (kolom `kode_kartu` untuk login kartu)
   3. `database/migrasi_02_foto_alat.sql` (kolom `foto` untuk foto alat)
5. Jika nama folder bukan `peminjaman_alat`, ubah `BASE_URL` di `koneksi.php`.
   Jika `koneksi.php` belum ada, salin dari `koneksi.example.php`.
6. Buka `http://localhost/peminjaman_alat/`.

## Akun contoh

| Role | Username | Kata sandi | Kode kartu |
|---|---|---|---|
| Admin | `admin` | `admin123` | `KRT-0001` |
| Petugas | `petugas1` | `petugas123` | `KRT-0002` |
| Users | `siswa1` | `siswa123` | `KRT-0003` |
| Users | `siswa2` | `siswa123` | `KRT-0004` |

Ganti kata sandi akun contoh sebelum aplikasi dipakai sungguhan.

## Alur penggunaan

1. **Admin** menambah kategori, alat (dengan foto), dan pengguna, lalu mencetak kartu QR pengguna.
2. **Users** login (scan kartu atau manual), membuka **Katalog alat**, klik **Pinjam**, isi jumlah dan tanggal, kirim pengajuan.
3. **Petugas** membuka **Persetujuan**, klik **Setujui** (atau **Tolak** dengan alasan). Setelah disetujui, jendela struk terbuka untuk dicetak.
4. Saat alat kembali, petugas membuka **Pengembalian**, klik **Terima kembali**, pilih tanggal dan kondisi. Denda dihitung otomatis.
5. **Admin** memantau lewat dashboard, **Laporan** (cetak atau ekspor CSV), dan **Log aktivitas**.

## Login scan kartu

- Isi kartu adalah **QR code** (atau barcode Code 128 / Code 39 / EAN-13) berisi teks kode kartu, misalnya `KRT-0003`.
- Cetak kartu dari menu **Pengguna & kartu**: tombol **Kartu** untuk satu orang, **Cetak semua kartu** untuk semuanya (ukuran kartu 85,6 x 54 mm).
- Di halaman login, klik **Nyalakan kamera**, izinkan akses, lalu arahkan kartu. Kartu terbaca otomatis.
- Kamera hanya berfungsi lewat `http://localhost` atau `https`. Alamat IP jaringan (`http://192.168.x.x`) diblokir browser.
- Jika kamera tidak muncul di Windows: **Settings > Privacy & security > Camera**, aktifkan akses kamera untuk browser.
- Kartu yang hilang: ubah status akun jadi **Nonaktif** atau ganti kode kartunya di menu Pengguna.

## Struk peminjaman

- Halaman terpisah `struk.php`, dibuka di jendela baru dan langsung memunculkan dialog cetak (sama seperti struk kasir).
- Ukuran kertas roll **80 mm**, ringkas dan panjangnya menyesuaikan isi, memuat nomor, peminjam, petugas, alat, tanggal, status, denda (bila sudah kembali), dan barcode nomor peminjaman.
- Agar otomatis terpotong tanpa mengatur ukuran kertas: di pengaturan driver EPSON TM-T82X pilih ukuran kertas **80mm x Receipt** dan aktifkan **Cut paper at end of document**.
- Peminjam hanya bisa membuka struk miliknya sendiri.

## Pustaka QR / barcode (opsional, agar jalan tanpa internet)

Secara bawaan pustaka dimuat dari CDN bila file lokal tidak ada. Untuk offline, unduh lalu letakkan di `assets/js/vendor/`:

| File | Fungsi | Sumber |
|---|---|---|
| `html5-qrcode.min.js` (2.3.8) | Membaca kartu lewat kamera | npm `html5-qrcode` |
| `qrcode.min.js` (1.0.0) | Membuat QR di kartu | cdnjs `qrcodejs` |
| `JsBarcode.all.min.js` (3.11.6) | Membuat barcode di struk dan label | cdnjs `jsbarcode` |

## Struktur folder

```
peminjaman_alat/
├── index.php, login.php, logout.php, struk.php
├── koneksi.php                 Pengaturan database (tidak ikut Git)
├── koneksi.example.php         Contoh untuk di-commit
├── .gitignore
├── auth/                       proses_login.php, proses_login_kartu.php
├── includes/                   auth, helper, ikon, menu, layout_awal, layout_akhir
├── admin/                      dashboard, alat, alat_form, label_alat, kategori,
│                               pengguna, pengguna_form, kartu, laporan, log
├── petugas/                    dashboard, persetujuan, pengembalian, riwayat
├── users/                      dashboard, katalog, peminjaman, riwayat
├── assets/
│   ├── css/                    style.css, app.css, cetak.css, struk.css
│   ├── js/                     login.js, app.js, kode.js, vendor/
│   ├── img/                    hero-papan-alat.svg
│   └── uploads/alat/           Foto alat hasil unggahan
└── database/                   db_peminjaman_alat.sql, migrasi_01_kartu.sql, migrasi_02_foto_alat.sql
```

## Ringkasan untuk jobsheet

**Tujuan.** Membuat aplikasi web peminjaman alat dengan tiga hak akses, login kartu dan manual, serta struk peminjaman.

**Teknologi.** PHP 8.2 Native (mysqli), MariaDB 10.4, HTML/CSS/JavaScript, XAMPP. Pustaka: html5-qrcode, qrcodejs, JsBarcode.

**Database `db_peminjaman_alat`.**

| Objek | Isi |
|---|---|
| Tabel | `users`, `kategori`, `alat`, `peminjaman`, `pengembalian`, `log_aktivitas` |
| View | `v_inventaris_alat`, `v_laporan_peminjaman` |
| Prosedur | `sp_ajukan_peminjaman`, `sp_setujui_peminjaman`, `sp_tolak_peminjaman`, `sp_proses_pengembalian` |
| Fungsi | `fn_hitung_denda`, `fn_pinjam_aktif` |
| Tambahan migrasi | `users.kode_kartu`, `alat.foto` |

**Relasi.** `alat` n-1 `kategori`; `peminjaman` n-1 `users` (peminjam), n-1 `alat`, n-1 `users` (petugas); `pengembalian` 1-1 `peminjaman`.

**Alur status peminjaman.** `menunggu` -> `disetujui` -> `dikembalikan`, atau `menunggu` -> `ditolak`.

**Hak akses.**

| Halaman | Admin | Petugas | Users |
|---|---|---|---|
| Dashboard | ya | ya | ya |
| Kelola alat, kategori, pengguna, kartu | ya | - | - |
| Laporan, log aktivitas | ya | - | - |
| Persetujuan, pengembalian | - | ya | - |
| Katalog, ajukan, peminjaman saya | - | - | ya |
| Riwayat dan struk | - | semua | milik sendiri |

**Keamanan.** Prepared statement, token CSRF di semua formulir, ID sesi diganti saat login, kata sandi bcrypt (hash SHA-256 lama dinaikkan otomatis saat login), validasi unggah foto (tipe, ukuran), pembatasan halaman per role, `koneksi.php` masuk `.gitignore`.

## Status pengerjaan

- [x] Langkah 1: fondasi, login scan kartu + manual
- [x] Langkah 2: layout sidebar, dashboard tiap role
- [x] Langkah 3: admin (alat + foto + barcode, kategori, pengguna, cetak kartu)
- [x] Langkah 4: users (katalog bergambar, pengajuan, peminjaman saya)
- [x] Langkah 5: petugas (persetujuan, pengembalian)
- [x] Langkah 6: struk peminjaman (model kasir, 80 mm)
- [x] Langkah 7: laporan dan log aktivitas
- [x] Langkah 8: README dan perapian

## Masalah umum

| Gejala | Penyebab / solusi |
|---|---|
| "Koneksi database gagal" | MySQL belum Start, atau pengaturan di `koneksi.php` salah |
| Pesan kolom `kode_kartu` / `foto` belum ada | Impor `migrasi_01_kartu.sql` dan `migrasi_02_foto_alat.sql` |
| Halaman tanpa gaya atau gambar | `BASE_URL` di `koneksi.php` tidak sesuai nama folder |
| Kamera tidak menyala | Buka lewat `localhost`, izinkan kamera di browser dan di privasi Windows |
| "Kartu belum terdaftar" | Isi kartu tidak sama dengan `kode_kartu` milik pengguna |
| QR/barcode tidak muncul | Tidak ada internet dan pustaka lokal belum diletakkan di `assets/js/vendor/` |
| Foto tidak bisa diunggah | Maksimal 2 MB, format JPG/PNG/WebP, pastikan folder `assets/uploads/alat` bisa ditulis |
| Alat tidak bisa dihapus | Sudah punya riwayat peminjaman; ubah stok menjadi 0 saja |
