# 🏢 WEB SISTEM PENGGAJIAN KARYAWAN & KASIR MINIMARKET

## 📌 Deskripsi Proyek

Repository ini merupakan gabungan dari dua aplikasi berbasis web, yaitu **Sistem Informasi Penggajian Karyawan** dan **Sistem Kasir Minimarket**.

Kedua aplikasi dikembangkan menggunakan PHP dan MySQL untuk membantu pengelolaan administrasi perusahaan serta proses transaksi penjualan minimarket.

Penggabungan kedua proyek ke dalam satu repository bertujuan untuk mempermudah pengelolaan source code, dokumentasi, dan pengembangan aplikasi secara terstruktur menggunakan Git dan GitHub.

Repository ini memiliki dua sistem utama dengan fungsi dan kebutuhan yang berbeda.

---

## 📂 Daftar Aplikasi

### 1. 💼 Sistem Informasi Penggajian Karyawan

Sistem Informasi Penggajian Karyawan merupakan aplikasi berbasis web yang digunakan untuk membantu pengelolaan data karyawan dan proses penggajian.

**Fitur Utama:**

- Dashboard sistem penggajian.
- Menambahkan data karyawan.
- Menghapus data karyawan.
- Koneksi database MySQL.
- Proses penggajian karyawan.
- Pencegahan penggajian ganda berdasarkan periode bulan dan tahun yang sama.

**Keunggulan:**

Sistem memiliki validasi untuk mencegah seorang karyawan mendapatkan pencatatan penggajian lebih dari satu kali dalam periode bulan dan tahun yang sama. Fitur ini membantu menjaga konsistensi dan keakuratan data penggajian.

**Folder Aplikasi:** `Sistem_penggajian/`

### 2. 🛒 Sistem Kasir Minimarket

Sistem Kasir Minimarket merupakan aplikasi berbasis web yang digunakan untuk membantu pengelolaan barang dan proses transaksi penjualan pada minimarket.

**Fitur Utama:**

- Halaman utama aplikasi.
- Koneksi database MySQL.
- Menambahkan data barang.
- Melakukan transaksi penjualan.
- Pencatatan proses transaksi.

**Keunggulan:**

Aplikasi membantu mempermudah proses pengelolaan barang dan transaksi penjualan sehingga pencatatan kegiatan operasional minimarket dapat dilakukan secara terkomputerisasi.

**Folder Aplikasi:** `kasir_minimarket/`

---

## 🛠️ Teknologi yang Digunakan

| Teknologi | Kegunaan |
|---|---|
| PHP | Bahasa pemrograman backend |
| MySQL | Database |
| HTML | Struktur halaman web |
| CSS | Desain tampilan web |
| XAMPP | Server lokal |
| Visual Studio Code | Editor kode |
| Git | Version control |
| GitHub | Penyimpanan repository dan kolaborasi |

---

## 📁 Struktur Repository

```text
WEB-GABUNGAN/
│
├── Sistem_penggajian/
│   ├── database.sql
│   ├── hapus_karyawan.php
│   ├── index.php
│   ├── koneksi.php
│   ├── protes_gaji.php
│   ├── tambah_karyawan.php
│   └── README.md
│
├── kasir_minimarket/
│   ├── index.php
│   ├── koneksi.php
│   ├── tambah_barang.php
│   ├── transaksi.php
│   └── README.md
│
└── README.md
```

---

## ⚙️ Persyaratan Sistem

Untuk menjalankan aplikasi, diperlukan:

- Sistem operasi Windows.
- XAMPP.
- PHP.
- MySQL.
- Web Browser.
- Visual Studio Code (opsional).
- Git (untuk mengambil repository).

---

## 🚀 Cara Instalasi dan Menjalankan

### 1. Clone Repository

Jalankan perintah berikut melalui terminal:

```bash
git clone URL_REPOSITORY
```

Ganti `URL_REPOSITORY` dengan alamat repository GitHub.

### 2. Pindahkan Folder ke htdocs

Letakkan folder hasil clone ke dalam direktori:

```text
C:\xampp\htdocs\
```

### 3. Jalankan XAMPP

Buka XAMPP Control Panel, kemudian aktifkan:

- Apache
- MySQL

### 4. Konfigurasi Database

Buka phpMyAdmin melalui browser:

```text
http://localhost/phpmyadmin
```

Buat dan konfigurasi database untuk masing-masing aplikasi sesuai pengaturan pada file `koneksi.php`.

Pastikan struktur tabel database sudah tersedia sebelum menjalankan aplikasi.

### 5. Menjalankan Sistem Penggajian

Buka browser dan akses:

```text
http://localhost/Sistem_penggajian/
```

### 6. Menjalankan Kasir Minimarket

Buka browser dan akses:

```text
http://localhost/kasir_minimarket/
```

---

## 🎯 Tujuan Penggabungan Repository

Penggabungan dua aplikasi ke dalam satu repository memiliki beberapa tujuan:

1. Mengintegrasikan dua proyek aplikasi web dalam satu repository GitHub.
2. Mempermudah pengelolaan source code.
3. Memisahkan setiap aplikasi berdasarkan direktori masing-masing.
4. Menerapkan penggunaan Git dan GitHub dalam pengembangan proyek.
5. Mempermudah dokumentasi dan pemeliharaan aplikasi.
6. Mengembangkan kemampuan dalam pembuatan sistem informasi berbasis web.

---

## 📖 Dokumentasi Aplikasi

Setiap aplikasi memiliki dokumentasi README masing-masing yang menjelaskan fitur, struktur folder, dan cara menjalankan aplikasi.

- **Sistem Penggajian:** `Sistem_penggajian/README.md`
- **Kasir Minimarket:** `kasir_minimarket/README.md`

---

## 👨‍💻 Informasi Proyek

| Keterangan | Detail |
|---|---|
| Nama Proyek | Web Sistem Penggajian Karyawan & Kasir Minimarket |
| Jenis Proyek | Aplikasi Berbasis Web |
| Backend | PHP |
| Database | MySQL |
| Web Server | Apache (XAMPP) |
| Repository | GitHub |
| Tujuan | Pembelajaran dan praktik pengembangan aplikasi web |

---

## 📄 Lisensi

Repository ini dibuat untuk keperluan pembelajaran, praktik pemrograman, pengembangan aplikasi, dan dokumentasi proyek sistem informasi berbasis web.