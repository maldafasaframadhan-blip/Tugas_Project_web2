# 🛒 Aplikasi Kasir Minimarket

## 📌 Deskripsi Proyek

Aplikasi Kasir Minimarket merupakan aplikasi berbasis web yang dibuat untuk membantu proses pengelolaan barang dan transaksi penjualan pada minimarket. Aplikasi ini dikembangkan menggunakan PHP dan MySQL sebagai sistem pengelolaan data.

Dengan adanya aplikasi ini, proses pencatatan barang dan transaksi penjualan dapat dilakukan secara lebih mudah, praktis, dan terkomputerisasi.

## 🎯 Tujuan Aplikasi

- Mempermudah pengelolaan data barang.
- Membantu proses transaksi penjualan.
- Mempermudah pencatatan barang yang dijual.
- Mengurangi kesalahan pencatatan transaksi secara manual.
- Menerapkan sistem informasi berbasis web pada minimarket.

## ✨ Fitur Aplikasi

### 1. Halaman Utama
Halaman utama sebagai tampilan awal aplikasi kasir minimarket.

### 2. Koneksi Database
Menghubungkan aplikasi dengan database MySQL agar data dapat disimpan dan dikelola.

### 3. Tambah Barang
Digunakan untuk menambahkan data barang ke dalam sistem minimarket.

### 4. Transaksi Penjualan
Digunakan untuk melakukan proses transaksi penjualan barang.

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
kasir_minimarket/
│
├── index.php
├── koneksi.php
├── tambah_barang.php
├── transaksi.php
└── README.md
```

### Penjelasan File

| File | Fungsi |
|---|---|
| `index.php` | Halaman utama aplikasi |
| `koneksi.php` | Mengatur koneksi database |
| `tambah_barang.php` | Mengelola penambahan barang |
| `transaksi.php` | Mengelola transaksi penjualan |
| `README.md` | Dokumentasi aplikasi |

## ⚙️ Persyaratan Sistem

Sebelum menjalankan aplikasi, pastikan sudah tersedia:

- Windows.
- XAMPP.
- PHP.
- MySQL.
- Web Browser.
- Visual Studio Code (opsional).

## 🚀 Cara Instalasi dan Menjalankan

1. Clone repository GitHub atau download folder proyek.
2. Letakkan folder `kasir_minimarket` ke dalam direktori:

```text
C:\xampp\htdocs\
```

3. Buka XAMPP Control Panel.
4. Jalankan Apache dan MySQL.
5. Buka phpMyAdmin:

```text
http://localhost/phpmyadmin
```

6. Buat database sesuai nama database yang digunakan pada konfigurasi `koneksi.php`.
7. Import database SQL apabila file database sudah tersedia.
8. Pastikan konfigurasi koneksi database pada `koneksi.php` sudah sesuai.
9. Buka browser dan akses:

```text
http://localhost/kasir_minimarket/
```

10. Aplikasi Kasir Minimarket siap dijalankan.

## 👨‍💻 Pengembangan

Aplikasi ini dikembangkan sebagai proyek pembelajaran dalam bidang pengembangan sistem informasi berbasis web, khususnya pada pengelolaan barang dan transaksi penjualan minimarket.

## 📄 Lisensi

Proyek ini dibuat untuk tujuan pembelajaran, praktik pemrograman, dan pengembangan aplikasi berbasis web.