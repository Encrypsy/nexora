# NEXORA --- E-Commerce REST API

Backend REST API untuk **NEXORA**, aplikasi e-commerce yang dibangun
menggunakan Django dan Django REST Framework.

> **Status:** In development. Fitur yang tercantum di README ini
> merupakan ruang lingkup/rencana proyek dan belum tentu seluruhnya
> sudah diimplementasikan.

## Tech Stack

  Technology              Purpose
  ----------------------- --------------------------------
  Python                  Backend programming language
  Django                  Web framework
  Django REST Framework   REST API
  PostgreSQL              Relational database
  Simple JWT              JWT authentication
  drf-spectacular         OpenAPI, Swagger UI, dan ReDoc
  django-filter           Filtering data
  django-cors-headers     CORS untuk integrasi frontend
  Pillow                  Pemrosesan gambar produk

## Planned Features

-   **Accounts:** registrasi, login, refresh token, dan pengelolaan
    akun.
-   **Categories:** pengelolaan kategori produk.
-   **Products:** katalog, detail, dan pengelolaan produk.
-   **Addresses:** pengelolaan alamat pengguna.
-   **Carts:** keranjang dan item keranjang.
-   **Orders:** checkout, riwayat, dan status pesanan.
-   **Payments:** pencatatan pembayaran dan integrasi payment gateway.

## Project Structure

Contoh struktur modular yang direncanakan (sesuaikan dengan struktur
aktual repository):

``` text
nexora-ecommerce-api/
├── config/
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
├── apps/
│   ├── accounts/
│   ├── categories/
│   ├── products/
│   ├── addresses/
│   ├── carts/
│   ├── orders/
│   └── payments/
├── .env.example
├── .gitignore
├── manage.py
└── requirements.txt
```

## Requirements

-   Python (gunakan versi yang ditetapkan proyek).
-   PostgreSQL.
-   pip dan Git.

## Getting Started

### 1. Clone repository

``` bash
git clone <REPOSITORY_URL>
cd nexora-ecommerce-api
```

Ganti `<REPOSITORY_URL>` dengan URL repository.

### 2. Create virtual environment

Linux / macOS:

``` bash
python -m venv venv
source venv/bin/activate
```

Windows:

``` powershell
python -m venv venv
venv\Scripts\activate
```

### 3. Install dependencies

``` bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Buat file `.env` di root project:

``` env
SECRET_KEY=replace-with-your-django-secret-key
DEBUG=True
ALLOWED_HOSTS=127.0.0.1,localhost

DB_NAME=nexora_db
DB_USER=nexora_user
DB_PASSWORD=your_database_password
DB_HOST=localhost
DB_PORT=5432
```

Pastikan Django memuat file `.env` sebelum membaca environment variables
dan konfigurasi `DATABASES` menggunakan PostgreSQL.

**Jangan commit file `.env` atau secret asli.** Simpan `.env.example`
sebagai template tanpa password atau secret.

### 5. Prepare PostgreSQL database

Jika database dan user belum tersedia, buat melalui PostgreSQL:

``` sql
CREATE USER nexora_user WITH PASSWORD 'your_database_password';
CREATE DATABASE nexora_db OWNER nexora_user;
GRANT ALL PRIVILEGES ON DATABASE nexora_db TO nexora_user;
```

Jika user atau database sudah ada, jangan jalankan perintah `CREATE`
yang sama lagi.

### 6. Run migrations

``` bash
python manage.py migrate
```

Jika menggunakan custom user model, tetapkan `AUTH_USER_MODEL` dan model
user sebelum membuat serta menerapkan migration pertama.

### 7. Create admin account

``` bash
python manage.py createsuperuser
```

### 8. Run development server

``` bash
python manage.py runserver
```

Default development server: `http://127.0.0.1:8000/`.

## API Documentation

Dokumentasi API direncanakan menggunakan `drf-spectacular`. Jika route
standar sudah dikonfigurasi di `config/urls.py`, URL-nya biasanya:

  Resource         URL
  ---------------- ---------------------------
  OpenAPI schema   `/api/schema/`
  Swagger UI       `/api/schema/swagger-ui/`
  ReDoc            `/api/schema/redoc/`

Sesuaikan URL tersebut dengan konfigurasi route di proyek.

## Authentication

API dirancang menggunakan JWT melalui `djangorestframework-simplejwt`.

Alur umumnya: 1. Pengguna login melalui endpoint autentikasi. 2. Backend
mengembalikan access token dan refresh token. 3. Client mengirim access
token pada endpoint yang membutuhkan autentikasi. 4. Refresh token
digunakan untuk memperoleh access token baru.

Format header:

``` http
Authorization: Bearer <access_token>
```

Endpoint autentikasi mengikuti konfigurasi URL proyek.

## Roles & Authorization

-   **Guest:** mengakses fitur publik yang diizinkan, seperti katalog.
-   **Customer:** mengelola data miliknya, seperti alamat, keranjang,
    dan pesanan.
-   **Admin:** mengelola resource sesuai kewenangannya.

Backend wajib memvalidasi identitas, role, dan kepemilikan objek. Jangan
mempercayai `user_id`, harga, total pembayaran, atau role yang dikirim
langsung oleh client.

## Payment Integration

NEXORA direncanakan menggunakan **Midtrans** sebagai payment gateway.

Gambaran alur: 1. Backend membuat transaksi pembayaran ke Midtrans. 2.
Frontend menampilkan proses pembayaran. 3. Midtrans mengirim notifikasi
transaksi ke webhook backend. 4. Backend memverifikasi notifikasi
sebelum memperbarui status pembayaran dan pesanan.

Jangan menaruh Midtrans **Server Key** atau kredensial rahasia di
frontend maupun repository. Status pembayaran harus diverifikasi
backend, bukan hanya berdasarkan redirect browser.

> Bagian ini adalah rencana integrasi. Integrasi dianggap aktif setelah
> konfigurasi, endpoint, verifikasi webhook, dan pengujiannya selesai.

## Development Guidelines

-   Gunakan Django migrations untuk perubahan struktur database.
-   Pisahkan tanggung jawab aplikasi berdasarkan domain.
-   Validasi input dan terapkan permission pada endpoint yang memerlukan
    autentikasi.
-   Hitung harga dan total pesanan di backend.
-   Gunakan transaksi database pada proses checkout agar data tetap
    konsisten.
-   Simpan snapshot nama produk dan harga pada item pesanan agar riwayat
    tidak berubah ketika katalog diperbarui.
-   Jalankan test endpoint dan business logic sebelum merge.

## Security Notes

-   Jangan commit `.env`, password database, Django `SECRET_KEY`, atau
    Midtrans Server Key.
-   Gunakan `DEBUG=False` dan `ALLOWED_HOSTS` yang tepat di production.
-   Gunakan HTTPS saat deployment.
-   Gunakan kredensial Midtrans sesuai environment.
-   Verifikasi signature webhook dan tangani notifikasi secara
    idempotent.

## Contributing

1.  Buat branch untuk pekerjaan yang akan dilakukan.
2.  Gunakan nama branch yang deskriptif, misalnya `feature/product-api`
    atau `fix/cart-validation`.
3.  Periksa migration dan test yang berkaitan.
4.  Buat pull request dengan deskripsi perubahan.

## License

Lisensi proyek belum ditentukan. Tambahkan informasi lisensi setelah
keputusan dibuat.
