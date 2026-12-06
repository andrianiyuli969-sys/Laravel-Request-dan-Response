# Praktikum 9 - CRUD Kategori dan Produk (Laravel)

Aplikasi sederhana untuk mengelola data **kategori** dan **produk** menggunakan Laravel 13, sebagai tugas praktikum mata kuliah Pemrograman Full Stack (PFS).

## Identitas
- **Nama:** Yuli Andriani
- **NIM:** 2511501042
- **Mata Kuliah:** PFS
- **Semester:** 3

## Fitur
- CRUD kategori (tambah, lihat, ubah, hapus)
- CRUD produk beserta kategorinya
- Relasi one-to-many antara kategori dan produk
- Eager loading untuk menghindari masalah N+1 query
- Tampilan berbasis Blade dan Bootstrap

## Teknologi
- Laravel 13
- PHP 8.3 atau lebih baru
- MySQL (Laragon)
- Bootstrap 5

## Cara Menjalankan
1. Clone repository
   ```bash
   git clone https://github.com/username/nama-repo.git
   cd nama-repo
   ```
2. Install dependency
   ```bash
   composer install
   ```
3. Salin file environment dan generate key
   ```bash
   cp .env.example .env
   php artisan key:generate
   ```
4. Atur koneksi database di file `.env`
   ```env
   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=ecommerce
   DB_USERNAME=root
   DB_PASSWORD=
   ```
5. Jalankan migrasi
   ```bash
   php artisan migrate
   ```
6. Jalankan server
   ```bash
   php artisan serve
   ```
7. Buka di browser:
   - `http://127.0.0.1:8000/categories` untuk daftar kategori
   - `http://127.0.0.1:8000/products` untuk daftar produk

## Struktur Utama
| Bagian | Lokasi |
|---|---|
| Model | `app/Models/Category.php`, `app/Models/Product.php` |
| Migration | `database/migrations/` |
| Controller | `app/Http/Controllers/` |
| Route | `routes/web.php` |
| View | `resources/views/categories/`, `resources/views/products/` |
