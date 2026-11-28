# Dokumentasi API Evaluasi Individu

## Admin Product Stock API

Endpoint ini digunakan untuk mengambil informasi stok produk. Endpoint hanya dapat diakses oleh pengguna dengan role `admin` yang telah terautentikasi menggunakan Laravel Sanctum.

### 1. Method dan URL

- **Method:** GET
- **Endpoint:** `/api/v1/admin/products/{product}/stock`

**URL Production:**

`https://penjualan-online-nine.vercel.app/api/v1/admin/products/{product}/stock`

Contoh:

`GET https://penjualan-online-nine.vercel.app/api/v1/admin/products/1/stock`

### 2. Authorization

Menggunakan Laravel Sanctum Bearer Token.

Header:

```http
Authorization: Bearer {admin_token}
Accept: application/json
```

Endpoint dilindungi oleh middleware `auth:sanctum` dan `role:admin`.

Hanya pengguna yang sudah login dan memiliki role `admin` yang diperbolehkan mengakses endpoint.

### 3. Request Body

Endpoint tidak memerlukan request body karena menggunakan HTTP method GET.

Parameter URL:

| Parameter | Keterangan |
|---|---|
| product | ID produk yang ingin diperiksa stoknya |

### 4. Response Sukses

**HTTP 200 OK**

```json
{
  "data": {
    "id": 1,
    "sku": "ELK-PROD-001",
    "name": "Mouse Wireless Production",
    "stock": 8
  },
  "message": "Stok produk berhasil diambil."
}
```

### 5. Response Error

#### HTTP 401 Unauthorized

Terjadi apabila token tidak tersedia atau tidak valid.

```json
{
  "message": "Unauthenticated."
}
```

#### HTTP 403 Forbidden

Terjadi apabila pengguna berhasil terautentikasi tetapi bukan admin.

```json
{
  "message": "Anda tidak memiliki hak akses untuk halaman ini."
}
```

#### HTTP 404 Not Found

Terjadi apabila produk dengan ID yang diminta tidak ditemukan.

Respons dapat berupa halaman atau respons 404 sesuai konfigurasi aplikasi.

### 6. Automated Testing

Pengujian otomatis dilakukan menggunakan PHPUnit melalui file:

`tests/Feature/Api/ProductStockApiTest.php`

Skenario pengujian:

- Admin berhasil melihat stok produk: HTTP 200 OK.
- Customer ditolak saat melihat stok produk: HTTP 403 Forbidden.

Hasil pengujian:

**2 tests passed (7 assertions).**

### 7. Postman Testing

Pengujian API Production dilakukan menggunakan Postman melalui collection `Online Sales REST API`.

| Skenario | Hasil yang Diharapkan | Hasil Aktual |
|---|---|---|
| Login Customer | 200 OK | 200 OK |
| Admin melihat stok produk | 200 OK | 200 OK |
| Customer mengakses stok produk | 403 Forbidden | 403 Forbidden |

Pesan penolakan akses Customer:

`Anda tidak memiliki hak akses untuk halaman ini.`

### 8. Deployment

Aplikasi telah di-deploy menggunakan Vercel dan menggunakan database Production Railway MySQL.

**Production URL:**

https://penjualan-online-nine.vercel.app

**Production API Base URL:**

https://penjualan-online-nine.vercel.app/api/v1
