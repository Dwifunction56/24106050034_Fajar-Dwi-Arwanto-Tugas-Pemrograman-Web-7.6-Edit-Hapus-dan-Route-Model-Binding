# SiBuku — Katalog Buku Perpustakaan

Studi kasus **Modul 7: Dasar Laravel** (mata kuliah Pemrograman Platform Web).
Aplikasi katalog buku sederhana berbasis Laravel 12 dan MySQL, dikerjakan bertahap sampai **Tahap 6: Edit, Hapus, dan Route Model Binding**.

Kode proyek Laravel ada di folder [`sibuku/`](sibuku).

**Nama:** Fajar Dwi Arwanto  
**NIM:** 24106050034

## Fitur

- **Dashboard**: jumlah judul buku, total eksemplar, dan judul dengan stok nol.
- **Data Buku**: daftar buku dari MySQL, urut judul, 5 buku per halaman.
- **Tambah Buku**: form dengan validasi Form Request (`SimpanBukuRequest`).
  - Kode dinormalisasi ke huruf kapital, hanya huruf, angka, dan tanda hubung, serta harus unik.
  - Kategori harus dari daftar, tahun 1900 sampai tahun depan, stok 0–99999.
  - Input lama tetap terisi saat validasi gagal (`old()`), dan semua form memakai `@csrf`.
- **Edit Buku**: memakai form yang sama, dan kode milik buku itu sendiri tidak dianggap duplikat.
- **Hapus Buku**: lewat method `DELETE` dengan konfirmasi.
- **Route Model Binding**: ID buku yang tidak ada otomatis menghasilkan 404.

## Teknologi

- PHP 8.4, Laravel 12
- MySQL / MariaDB (XAMPP)
- Blade, Eloquent ORM, Migration, Seeder

## Cara Menjalankan

1. Clone repositori, masuk ke folder proyek, lalu pasang dependensi:
   ```
   cd sibuku
   composer install
   ```
2. Buat database dan user MySQL (misalnya lewat phpMyAdmin):
   ```sql
   CREATE DATABASE db_sibuku CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
   CREATE USER 'sibuku_app'@'127.0.0.1' IDENTIFIED BY 'isi_password_anda';
   GRANT ALL PRIVILEGES ON db_sibuku.* TO 'sibuku_app'@'127.0.0.1';
   ```
3. Salin `.env.example` menjadi `.env`, isi `DB_PASSWORD`, lalu buat kunci aplikasi:
   ```
   copy .env.example .env
   php artisan key:generate
   ```
4. Buat tabel dan isi data awal:
   ```
   php artisan migrate
   php artisan db:seed --class=BukuSeeder
   ```
5. Jalankan server lalu buka `http://127.0.0.1:8000`:
   ```
   php artisan serve
   ```

## Peta Route

| Method | URI | Nama | Controller |
|---|---|---|---|
| GET | `/` | dashboard | `DashboardController` |
| GET | `/buku` | buku.index | `BukuController@index` |
| GET | `/buku/create` | buku.create | `BukuController@create` |
| POST | `/buku` | buku.store | `BukuController@store` |
| GET | `/buku/{buku}/edit` | buku.edit | `BukuController@edit` |
| PUT/PATCH | `/buku/{buku}` | buku.update | `BukuController@update` |
| DELETE | `/buku/{buku}` | buku.destroy | `BukuController@destroy` |

![Hasil php artisan route:list --path=buku](sibuku/docs/route-list.png)

## Struktur Berkas Utama

Semua path relatif terhadap folder `sibuku/`.

```
app/Http/Controllers/BukuController.php      CRUD buku
app/Http/Controllers/DashboardController.php ringkasan dashboard
app/Http/Requests/SimpanBukuRequest.php      aturan validasi tambah/edit
app/Models/Buku.php                          model Eloquent tabel buku
database/migrations/..._create_bukus_table.php
database/seeders/BukuSeeder.php              data awal BK001, BK002
resources/views/layouts/app.blade.php        layout, menu, pesan sukses/error
resources/views/buku/                        index, create, edit, _form
routes/web.php
```

## Catatan Keamanan

Dialog konfirmasi hapus hanya membantu pengguna agar tidak salah klik, dan bisa dilewati. Aplikasi ini belum memiliki login atau otorisasi server, jadi belum aman dipakai banyak pengguna atau dipasang di internet.
