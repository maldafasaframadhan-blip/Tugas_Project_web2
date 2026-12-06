# 💼 Sistem Informasi Penggajian Karyawan

## 📌 Deskripsi Proyek

Sistem Informasi Penggajian Karyawan merupakan aplikasi berbasis web yang dibuat untuk membantu proses pengelolaan data karyawan dan penggajian dalam suatu perusahaan.

Aplikasi ini dirancang untuk mempermudah administrator dalam mengelola informasi karyawan, melakukan proses penggajian, serta mencegah terjadinya kesalahan pencatatan pembayaran gaji.

Dengan sistem ini, pengelolaan penggajian dapat dilakukan secara lebih terstruktur, efektif, dan terkomputerisasi.

## 🎯 Tujuan Aplikasi

- Mempermudah pengelolaan data karyawan.
- Membantu proses penggajian karyawan.
- Mempermudah pencatatan pembayaran gaji.
- Mengurangi kesalahan dalam pengelolaan data penggajian.
- Mencegah terjadinya penggajian ganda.
- Meningkatkan efisiensi administrasi perusahaan.

## ✨ Fitur Aplikasi

### 1. Dashboard
Halaman utama yang digunakan sebagai tampilan awal sistem penggajian.

### 2. Koneksi Database
Menghubungkan aplikasi dengan database MySQL untuk menyimpan dan mengelola data karyawan serta penggajian.

### 3. Tambah Karyawan
Digunakan untuk menambahkan data karyawan baru ke dalam sistem.

### 4. Hapus Karyawan
Digunakan untuk menghapus data karyawan dari sistem.

### 5. Proses Penggajian
Digunakan untuk menjalankan proses penggajian karyawan berdasarkan data yang tersimpan dalam sistem.

### 6. Pencegahan Penggajian Ganda
Sistem dilengkapi dengan validasi untuk mencegah seorang karyawan menerima penggajian lebih dari satu kali pada periode bulan dan tahun yang sama.

Fitur ini bertujuan untuk:
- Menghindari duplikasi pembayaran gaji.
- Menjaga konsistensi data penggajian.
- Mengurangi kesalahan administrasi.
- Memastikan setiap periode penggajian tercatat dengan benar.

## 🛠️ Teknologi yang Digunakan

| Teknologi | Kegunaan |
|---|---|
| PHP | Bahasa pemrograman backend |
| MySQL | Database penyimpanan data |
| HTML | Membuat struktur halaman |
| CSS | Mengatur tampilan aplikasi |
| XAMPP | Server lokal |
| Visual Studio Code | Editor kode program |

## 📂 Struktur Folder

```text
Sistem_penggajian/
│
├── database.sql
├── hapus_karyawan.php
├── index.php
├── koneksi.php
├── protes_gaji.php
├── tambah_karyawan.php
└── README.md
```

## 📄 Penjelasan File

| File | Fungsi |
|---|---|
| `database.sql` | File database untuk kebutuhan aplikasi |
| `hapus_karyawan.php` | Menghapus data karyawan |
| `index.php` | Halaman utama sistem |
| `koneksi.php` | Mengatur koneksi database |
| `protes_gaji.php` | File proses penggajian |
| `tambah_karyawan.php` | Menambahkan data karyawan |
| `README.md` | Dokumentasi aplikasi |

## ⚙️ Persyaratan Sistem

Sebelum menjalankan aplikasi, pastikan perangkat sudah memiliki:

- Windows.
- XAMPP.
- PHP.
- MySQL.
- Web Browser.
- Visual Studio Code (opsional).

## 🚀 Cara Instalasi dan Menjalankan

1. Clone repository GitHub atau download proyek.
2. Letakkan folder `Sistem_penggajian` ke dalam direktori:

```text
C:\xampp\htdocs\
```

3. Buka XAMPP Control Panel.
4. Jalankan Apache dan MySQL.
5. Buka phpMyAdmin melalui browser:

```text
http://localhost/phpmyadmin
```

6. Buat database sesuai nama database yang digunakan dalam file `koneksi.php`.
7. Import file `database.sql` ke database yang telah dibuat.
8. Periksa konfigurasi koneksi database pada `koneksi.php`.
9. Buka browser dan akses:

```text
http://localhost/Sistem_penggajian/
```

10. Sistem Informasi Penggajian Karyawan siap digunakan.

## 🔒 Keunggulan Sistem

Salah satu keunggulan aplikasi ini adalah adanya fitur pencegahan penggajian ganda.

Melalui validasi periode penggajian, sistem dapat mencegah pencatatan pembayaran gaji berulang untuk karyawan yang sama pada bulan dan tahun yang sama. Dengan demikian, data penggajian menjadi lebih terkontrol dan terhindar dari duplikasi.

## 👨‍💻 Pengembangan

Aplikasi ini dikembangkan sebagai proyek pembelajaran dalam bidang pengembangan aplikasi berbasis web, khususnya dalam penerapan sistem informasi pengelolaan karyawan dan penggajian.

## 📄 Lisensi

Proyek ini dibuat untuk keperluan pembelajaran, praktik pemrograman, dan pengembangan sistem informasi berbasis web.