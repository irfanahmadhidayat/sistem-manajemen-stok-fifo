# 📦 Aplikasi Manajemen Stok (FIFO)

Aplikasi **Manajemen Stok Barang berbasis Laravel 11** dengan penerapan **algoritma FIFO (First In First Out)**.  
Tujuan aplikasi ini adalah membantu mengelola stok barang agar tidak terjadi kehabisan stok dan menghindari penumpukan barang kadaluarsa.


![alt text](https://github.com/irfanahmadhidayat/sistem-manajemen-stok-fifo/blob/main/web-image/dashboard.jpeg?raw=true)

---

## 🚀 Fitur Utama
- 🔑 **Login Multi User**  
  - **Admin** → akses penuh (data master, transaksi, laporan).  
  - **Karyawan** → hanya akses transaksi & laporan.  

- 📊 **Dashboard** → ringkasan stok & transaksi.  
- 🛠️ **CRUD Master Barang** → tambah, ubah, hapus data barang & satuan.
- 🔔 **Notifikasi** → notifikasi jika stok barang menipis, habis, mendekati kadaluarsa dan kadaluarsa
- 📥 **Transaksi Barang Masuk** → catat barang baru yang masuk.  
- 📤 **Transaksi Barang Keluar** → catat barang keluar dengan sistem FIFO.  
- 🧾 **Cetak Laporan**  
  - Laporan stok barang  
  - Laporan penjualan  
  - Laporan barang masuk  
  - Laporan barang keluar  

---

## 🛠️ Tech Stack
- **Framework**: Laravel 11
- **Database**: MySQL
- **Authentication**: Laravel Breeze  
- **PDF Export**: barryvdh/laravel-dompdf  
- **Frontend**: Blade, Bootstrap/JS  

---

## ⚙️ Requirements
- PHP ^8.2
- Composer
- Node.js & NPM
- MySQL

---

## 📌 Instalasi & Menjalankan
1. Clone repo:
   ```sh
   git clone https://github.com/[YourGitHub]/[YourRepository].git
   ```
2. Masuk ke folder project:
   ```sh
   cd [YourRepository]
   ```
3. Install dependency PHP:
   ```sh
   composer install
   ```
4. Salin file environment:
   ```sh
   cp .env.example .env
   ```
5. Konfigurasi file `.env`, terutama koneksi database. Contoh untuk MySQL:

   Buat database terlebih dahulu (misalnya `sistem_manajemen_stok_fifo`), lalu sesuaikan bagian berikut di `.env`:
   ```env
   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=sistem_manajemen_stok_fifo
   DB_USERNAME=root
   DB_PASSWORD=
   ```
   > Sesuaikan `DB_DATABASE`, `DB_USERNAME`, dan `DB_PASSWORD` dengan pengaturan MySQL di lokal Anda.

6. Generate application key:
   ```sh
   php artisan key:generate
   ```
7. Buat symbolic link storage (agar gambar barang yang di-upload bisa diakses):
   ```sh
   php artisan storage:link
   ```
8. Jalankan migrasi dan seeder database:
   ```sh
   php artisan migrate --seed
   ```
9. Jalankan aplikasi:
   ```sh
   php artisan serve
   ```

   Aplikasi bisa diakses di `http://localhost:8000`.

---

## 🧑‍💻 Akun Default (Seeder)

Admin
```sh
Email: admin@gmail.com
Password: Admin#1234
```
Karyawan
```sh
Email: karyawan@gmail.com
Password: Karyawan#1234
```
---

![alt text](https://github.com/irfanahmadhidayat/sistem-manajemen-stok-fifo/blob/main/web-image/barang-masuk.jpeg?raw=true)

![alt text](https://github.com/irfanahmadhidayat/sistem-manajemen-stok-fifo/blob/main/web-image/barang-keluar.jpeg?raw=true)

![alt text](https://github.com/irfanahmadhidayat/sistem-manajemen-stok-fifo/blob/main/web-image/fifo.jpeg?raw=true)

![alt text](https://github.com/irfanahmadhidayat/sistem-manajemen-stok-fifo/blob/main/web-image/notifikasi.jpeg?raw=true)
