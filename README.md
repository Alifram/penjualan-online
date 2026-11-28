# Penjualan Online

Aplikasi web penjualan online berbasis Laravel yang menyediakan fitur pengelolaan produk, kategori, persediaan, keranjang belanja, checkout, transaksi, dan administrasi pesanan.

Proyek ini dikembangkan sebagai tugas praktikum Laravel dengan penerapan autentikasi, otorisasi berbasis role, REST API, automated testing, dan deployment.

## Informasi Proyek

| Informasi | Keterangan |
|---|---|
| Nama Proyek | Penjualan Online |
| Framework | Laravel 13 |
| Bahasa Pemrograman | PHP |
| Database Lokal | MariaDB / MySQL |
| Database Production | Railway MySQL |
| Deployment | Vercel |
| API Authentication | Laravel Sanctum |
| API Format | JSON |
| Repository | https://github.com/Alifram/penjualan-online |

## Production

- **Aplikasi:** https://penjualan-online-nine.vercel.app
- **API Base URL:** https://penjualan-online-nine.vercel.app/api/v1

## Fitur Aplikasi

### 1. Autentikasi dan Hak Akses
- Registrasi dan login pengguna.
- Logout.
- Pengelolaan akses berdasarkan role Admin dan Customer.
- Middleware untuk membatasi halaman administrator.

### 2. Master Data
- Pengelolaan kategori produk.
- Pengelolaan produk.
- Pengelolaan informasi harga, SKU, gambar, dan status produk.

### 3. Inventory dan Pengiriman
- Pengelolaan stok produk.
- Pencatatan pergerakan stok.
- Pengelolaan layanan pengiriman.

### 4. Storefront
- Menampilkan katalog produk.
- Pencarian dan filter produk.
- Menampilkan informasi produk.

### 5. Keranjang dan Checkout
- Menambahkan produk ke keranjang.
- Memperbarui jumlah produk.
- Proses checkout.
- Pembuatan pesanan.

### 6. Administrasi Pesanan
- Melihat daftar pesanan.
- Melihat detail pesanan.
- Pengelolaan status pesanan.

### 7. REST API
- API katalog produk.
- API autentikasi.
- API checkout dan pesanan.
- API khusus Admin untuk melihat stok produk.

## Teknologi yang Digunakan

- Laravel 13
- PHP 8.5
- MySQL / MariaDB
- Laravel Sanctum
- Blade
- PHPUnit
- Postman
- Git dan GitHub
- Vercel
- Railway MySQL

## Instalasi Lokal

### Persyaratan
- PHP yang kompatibel dengan Laravel 13.
- Composer.
- MySQL atau MariaDB.
- Git.
- Node.js dan NPM.

### Langkah Instalasi

1. Clone repository:

```bash
git clone https://github.com/Alifram/penjualan-online.git
```

2. Masuk ke direktori proyek:

```bash
cd penjualan-online
```

3. Instal dependensi PHP:

```bash
composer install
```

4. Salin file konfigurasi lingkungan:

```bash
cp .env.example .env
```

Pada Windows PowerShell, perintah alternatif:

```powershell
Copy-Item .env.example .env
```

5. Buat application key:

```bash
php artisan key:generate
```

6. Konfigurasikan koneksi database pada file `.env` sesuai database lokal.

7. Jalankan migrasi:

```bash
php artisan migrate
```

8. Jika diperlukan, jalankan seeder:

```bash
php artisan db:seed
```

9. Buat symbolic link storage:

```bash
php artisan storage:link
```

10. Jalankan aplikasi:

```bash
php artisan serve
```

Buka aplikasi melalui:

`http://127.0.0.1:8000`

## Pengujian

Pengujian otomatis menggunakan PHPUnit.

Jalankan seluruh pengujian:

```bash
php artisan test
```

Pengujian API evaluasi individu:

```bash
php artisan test --filter=ProductStockApiTest
```

Hasil pengujian endpoint evaluasi individu:

- Admin berhasil melihat stok produk: 200 OK.
- Customer ditolak mengakses stok produk: 403 Forbidden.
- Hasil: 2 tests passed (7 assertions).

## Dokumentasi REST API

Dokumentasi API evaluasi individu tersedia pada file:

[`API-EVALUASI.md`](API-EVALUASI.md)

### Admin Product Stock API

| Informasi | Keterangan |
|---|---|
| Method | GET |
| Endpoint | `/api/v1/admin/products/{product}/stock` |
| Authentication | Laravel Sanctum Bearer Token |
| Authorization | Admin only |
| Response sukses | 200 OK |
| Customer | 403 Forbidden |

Contoh Production:

```http
GET https://penjualan-online-nine.vercel.app/api/v1/admin/products/1/stock
```

## Pengujian API dengan Postman

Pengujian API dilakukan menggunakan collection `Online Sales REST API`.

Skenario pengujian meliputi:

1. Login Admin.
2. Login Customer.
3. Admin melihat stok produk.
4. Customer mencoba mengakses endpoint stok produk dan mendapatkan respons 403 Forbidden.

## Git Milestones

Pengembangan proyek dilakukan menggunakan branch dan tag Git untuk memisahkan setiap tahapan pekerjaan.

| Milestone | Tag |
|---|---|
| Setup Proyek | `m0-setup` |
| Authentication dan Role | `m1-auth-role` |
| Master Kategori dan Produk | `m2-master-product` |
| Inventory dan Shipping | `m3-inventory-shipping` |
| Storefront | `m4-storefront` |
| Shopping Cart | `m5-cart` |
| Checkout | `m6-checkout` |
| Order Administration | `m7-order-admin` |
| Final QA | `m8-final` |
| REST API | `m9-rest-api` |
| API Testing | `m10-api-tested` |
| Vercel Deployment | `m11-vercel-live` |
| Individual Evaluation | `m12-individual-evaluation` |

## Repository

GitHub:

https://github.com/Alifram/penjualan-online

## Catatan Keamanan

- Jangan mengunggah file `.env` ke repository publik.
- Jangan membagikan API token, password, atau kredensial database.
- Gunakan konfigurasi environment yang sesuai untuk deployment Production.
