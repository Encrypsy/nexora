# NEXORA — Backend Technical Specification

**Dokumen:** Backend Technical Specification  
**Versi:** 1.0  
**Status:** Draft implementasi MVP  
**Audiens:** Backend Developer, Backend Reviewer, QA  
**Stack:** Django, Django REST Framework, PostgreSQL, SimpleJWT, drf-spectacular

> Dokumen ini adalah panduan teknis untuk mengimplementasikan kebutuhan produk yang dijelaskan di `NEXORA_PRD.md`. Jika ada perubahan perilaku produk, PRD harus diperbarui dan spesifikasi backend diselaraskan.

---

## 1. Tanggung Jawab Backend

Backend bertanggung jawab untuk:
1. Menyediakan REST API untuk aplikasi frontend.
2. Mengelola akun, role, autentikasi JWT, dan authorization.
3. Menyimpan dan mengelola kategori, produk, stok, alamat, cart, order, dan payment.
4. Menjalankan validasi business rules di sisi server.
5. Menjamin konsistensi transaksi checkout dan perubahan stok.
6. Menyediakan dokumentasi OpenAPI melalui Swagger UI dan ReDoc.
7. Menyediakan automated tests untuk endpoint, permission, dan business logic.

## 2. Teknologi dan Dependencies

| Kebutuhan | Package |
|---|---|
| Framework | `Django` |
| REST API | `djangorestframework` |
| PostgreSQL driver | `psycopg` |
| JWT | `djangorestframework-simplejwt` |
| OpenAPI / Swagger / ReDoc | `drf-spectacular` |
| Filtering | `django-filter` |
| CORS | `django-cors-headers` |
| Environment variables | `python-dotenv` |
| Image upload | `Pillow` |

Install dependency:

```bash
pip install -r requirements.txt
```

## 3. Struktur Aplikasi Django

Struktur yang disarankan:

```text
nexora/
├── config/
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
├── apps/
│   ├── accounts/
│   │   ├── models.py
│   │   ├── serializers.py
│   │   ├── views.py
│   │   ├── permissions.py
│   │   ├── urls.py
│   │   └── tests/
│   ├── categories/
│   ├── products/
│   ├── addresses/
│   ├── carts/
│   ├── orders/
│   └── payments/
├── media/
├── .env
├── .env.example
├── .gitignore
├── manage.py
└── requirements.txt
```

Pemisahan app dapat disesuaikan, tetapi tanggung jawab setiap domain harus tetap jelas. Untuk proyek yang berkembang, business logic checkout dan perubahan status sebaiknya tidak ditumpuk di view.

## 4. Database Design

Database menggunakan PostgreSQL. Gunakan custom user model sebelum migration pertama.

### 4.1 Daftar Tabel

| No. | Tabel | Fungsi |
|---:|---|---|
| 1 | `users` | Akun customer dan admin |
| 2 | `categories` | Kategori produk |
| 3 | `products` | Data produk dan stok |
| 4 | `addresses` | Alamat milik customer |
| 5 | `carts` | Keranjang aktif customer |
| 6 | `cart_items` | Produk dan kuantitas pada cart |
| 7 | `orders` | Header transaksi |
| 8 | `order_items` | Snapshot produk pada transaksi |
| 9 | `payments` | Percobaan dan verifikasi pembayaran |

### 4.2 Konvensi Umum

- Primary key: gunakan `BigAutoField` kecuali ada keputusan berbeda.
- Timestamp: gunakan `DateTimeField(auto_now_add=True)` dan `DateTimeField(auto_now=True)` sesuai kebutuhan.
- Nilai uang: `DecimalField`, jangan `FloatField`.
- Foreign key: tentukan `on_delete` berdasarkan kebutuhan retensi data.
- Tambahkan index pada kolom yang sering dipakai untuk filter, misalnya status, slug, dan foreign key.
- Validasi penting harus ditegakkan di business logic dan, bila memungkinkan, constraint database.
- Hindari hard delete untuk produk dan kategori yang sudah terkait transaksi; gunakan `is_active=False`.

### 4.3 Tabel `users`

Gunakan custom user model berbasis `AbstractUser` atau `AbstractBaseUser`. Untuk MVP, `AbstractUser` dengan email sebagai identifier login dapat menjadi pilihan yang lebih sederhana.

| Kolom | Django field | Aturan |
|---|---|---|
| `id` | `BigAutoField` | Primary key |
| `email` | `EmailField` | Unique, required |
| `password` | dikelola Django | Selalu hashed |
| `first_name` | `CharField(150)` | Opsional |
| `last_name` | `CharField(150)` | Opsional |
| `role` | `CharField(20)` | `customer` / `admin` |
| `is_active` | `BooleanField` | Status akun |
| `is_staff` | `BooleanField` | Akses Django Admin |
| `date_joined` | `DateTimeField` | Waktu bergabung |

Relasi:
- User 1:N Address.
- User 1:1 Cart aktif.
- User 1:N Order.
- User dapat menjadi admin yang memverifikasi banyak Payment.

Aturan:
- Set `AUTH_USER_MODEL = "accounts.User"` sebelum migration pertama.
- Jangan menerima `role=admin` dari payload registrasi publik.
- Registrasi publik selalu membuat role `customer`.
- `is_staff` dan role bisnis adalah dua hal berbeda.

### 4.4 Tabel `categories`

| Kolom | Django field | Aturan |
|---|---|---|
| `id` | `BigAutoField` | PK |
| `name` | `CharField(100)` | Required |
| `slug` | `SlugField(unique=True)` | Unique |
| `description` | `TextField(blank=True)` | Opsional |
| `is_active` | `BooleanField(default=True)` | Status |
| `created_at` | `DateTimeField(auto_now_add=True)` | Waktu dibuat |
| `updated_at` | `DateTimeField(auto_now=True)` | Waktu diubah |

Relasi: Category 1:N Product.

### 4.5 Tabel `products`

| Kolom | Django field | Aturan |
|---|---|---|
| `id` | `BigAutoField` | PK |
| `category` | `ForeignKey(Category)` | `PROTECT` |
| `name` | `CharField(200)` | Required |
| `slug` | `SlugField(unique=True)` | Unique |
| `sku` | `CharField(80, unique=True)` | Unique |
| `description` | `TextField(blank=True)` | Opsional |
| `price` | `DecimalField(12,2)` | Tidak negatif |
| `stock` | `PositiveIntegerField` | Default 0 |
| `image` | `ImageField(blank=True, null=True)` | Foto utama |
| `is_active` | `BooleanField(default=True)` | Status |
| `created_at` | `DateTimeField(auto_now_add=True)` | Waktu dibuat |
| `updated_at` | `DateTimeField(auto_now=True)` | Waktu diubah |

Relasi:
- Product N:1 Category.
- Product 1:N CartItem.
- Product 1:N OrderItem (referensi nullable untuk menjaga histori).

### 4.6 Tabel `addresses`

| Kolom | Django field | Aturan |
|---|---|---|
| `id` | `BigAutoField` | PK |
| `user` | `ForeignKey(User)` | Pemilik |
| `recipient_name` | `CharField(150)` | Required |
| `phone_number` | `CharField(25)` | Required |
| `province` | `CharField(100)` | Required |
| `city` | `CharField(100)` | Required |
| `district` | `CharField(100)` | Required |
| `postal_code` | `CharField(10)` | Required |
| `address_detail` | `TextField` | Required |
| `is_default` | `BooleanField(default=False)` | Default False |
| `created_at` | `DateTimeField(auto_now_add=True)` | Waktu dibuat |
| `updated_at` | `DateTimeField(auto_now=True)` | Waktu diubah |

Relasi: User 1:N Address.

Authorization: customer hanya boleh membaca/mengubah/menghapus alamat miliknya sendiri.

### 4.7 Tabel `carts`

| Kolom | Django field | Aturan |
|---|---|---|
| `id` | `BigAutoField` | PK |
| `user` | `OneToOneField(User)` | Satu cart aktif per user |
| `created_at` | `DateTimeField(auto_now_add=True)` | Waktu dibuat |
| `updated_at` | `DateTimeField(auto_now=True)` | Waktu diubah |

Relasi: User 1:1 Cart; Cart 1:N CartItem.

### 4.8 Tabel `cart_items`

| Kolom | Django field | Aturan |
|---|---|---|
| `id` | `BigAutoField` | PK |
| `cart` | `ForeignKey(Cart)` | `related_name="items"` |
| `product` | `ForeignKey(Product)` | `PROTECT` |
| `quantity` | `PositiveIntegerField` | Minimal 1 |
| `created_at` | `DateTimeField(auto_now_add=True)` | Waktu dibuat |
| `updated_at` | `DateTimeField(auto_now=True)` | Waktu diubah |

Constraint:
- `UniqueConstraint(fields=["cart", "product"])`.
- Quantity minimal 1.
- Subtotal dihitung dari harga produk terkini × quantity; jangan jadikan subtotal cart sebagai nilai transaksi final.

### 4.9 Tabel `orders`

| Kolom | Django field | Aturan |
|---|---|---|
| `id` | `BigAutoField` | PK |
| `order_number` | `CharField(40, unique=True)` | Nomor unik |
| `user` | `ForeignKey(User)` | Pemilik order |
| `status` | `CharField(30, choices=...)` | Status order |
| `subtotal` | `DecimalField(12,2)` | Dihitung backend |
| `shipping_cost` | `DecimalField(12,2)` | Default 0 pada MVP |
| `total_amount` | `DecimalField(12,2)` | Dihitung backend |
| `recipient_name` | `CharField(150)` | Snapshot |
| `phone_number` | `CharField(25)` | Snapshot |
| `shipping_address` | `TextField` | Snapshot alamat |
| `notes` | `TextField(blank=True)` | Catatan opsional |
| `created_at` | `DateTimeField(auto_now_add=True)` | Waktu dibuat |
| `updated_at` | `DateTimeField(auto_now=True)` | Waktu diubah |

Status order:
- `pending_payment`
- `paid`
- `processing`
- `shipped`
- `completed`
- `cancelled`

Relasi:
- User 1:N Order.
- Order 1:N OrderItem.
- Order 1:N Payment.

Alamat disimpan sebagai snapshot pada order. `address_id` opsional; jika ditambahkan sebagai referensi, jangan jadikan satu-satunya sumber alamat historis.

### 4.10 Tabel `order_items`

| Kolom | Django field | Aturan |
|---|---|---|
| `id` | `BigAutoField` | PK |
| `order` | `ForeignKey(Order)` | `related_name="items"` |
| `product` | `ForeignKey(Product, null=True, blank=True)` | `SET_NULL` |
| `product_name` | `CharField(200)` | Snapshot |
| `sku` | `CharField(80)` | Snapshot |
| `unit_price` | `DecimalField(12,2)` | Snapshot harga saat checkout |
| `quantity` | `PositiveIntegerField` | Minimal 1 |
| `line_total` | `DecimalField(12,2)` | unit_price × quantity |
| `created_at` | `DateTimeField(auto_now_add=True)` | Waktu dibuat |

Snapshot diperlukan agar perubahan nama, SKU, atau harga produk tidak mengubah histori transaksi.

### 4.11 Tabel `payments`

| Kolom | Django field | Aturan |
|---|---|---|
| `id` | `BigAutoField` | PK |
| `order` | `ForeignKey(Order)` | `related_name="payments"` |
| `payment_method` | `CharField(30)` | Contoh `bank_transfer` |
| `amount` | `DecimalField(12,2)` | Nominal pembayaran |
| `proof_image` | `ImageField(blank=True, null=True)` | Bukti transfer |
| `status` | `CharField(20, choices=...)` | pending/verified/rejected |
| `reference_number` | `CharField(100, blank=True)` | Referensi opsional |
| `verified_by` | `ForeignKey(User, null=True, blank=True)` | Admin pemeriksa |
| `verified_at` | `DateTimeField(null=True, blank=True)` | Waktu verifikasi |
| `rejection_reason` | `TextField(blank=True)` | Alasan penolakan |
| `created_at` | `DateTimeField(auto_now_add=True)` | Waktu dikirim |
| `updated_at` | `DateTimeField(auto_now=True)` | Waktu diubah |

Relasi:
- Order 1:N Payment.
- Admin/User 1:N Payment melalui `verified_by`.

Aturan:
- Customer hanya dapat mengirim pembayaran untuk order miliknya.
- Hanya admin yang dapat memverifikasi atau menolak pembayaran.
- Pembayaran yang ditolak dapat diikuti percobaan pembayaran baru sesuai kebijakan.
- Verifikasi pembayaran dan perubahan status order harus konsisten dalam satu transaksi database.

## 5. ERD

```mermaid
erDiagram
    USERS ||--o{ ADDRESSES : has
    USERS ||--o| CARTS : owns
    USERS ||--o{ ORDERS : places
    USERS o|--o{ PAYMENTS : verifies
    CATEGORIES ||--o{ PRODUCTS : contains
    CARTS ||--o{ CART_ITEMS : contains
    PRODUCTS ||--o{ CART_ITEMS : selected_in
    ORDERS ||--|{ ORDER_ITEMS : contains
    PRODUCTS o|--o{ ORDER_ITEMS : referenced_by
    ORDERS ||--o{ PAYMENTS : has
```

## 6. Authentication dan Authorization

### 6.1 JWT Authentication

Gunakan `djangorestframework-simplejwt`.

Alur:
1. User mengirim email dan password ke endpoint login.
2. Backend memvalidasi kredensial.
3. Backend mengembalikan access token dan refresh token.
4. Frontend mengirim access token pada header `Authorization: Bearer <access_token>`.
5. Saat access token kedaluwarsa, frontend menggunakan refresh token untuk meminta access token baru.

Rekomendasi awal:
- Access token berumur pendek (misalnya 15 menit).
- Refresh token berumur lebih panjang (misalnya 1 hari), disesuaikan kebijakan tim.
- Aktifkan refresh rotation dan blacklist bila dibutuhkan oleh strategi logout.
- Jangan menyimpan token atau secret di repository.
- Gunakan HTTPS di environment production.

### 6.2 Authorization

Authentication menjawab “siapa pengguna ini?”, sedangkan authorization menjawab “apa yang boleh dilakukan pengguna ini?”.

Matriks akses:

| Aksi | Guest | Customer | Admin |
|---|---:|---:|---:|
| Lihat katalog/detail produk aktif | Ya | Ya | Ya |
| Registrasi | Ya | Tidak | Tidak |
| Login | Ya | Ya | Ya |
| Kelola cart sendiri | Tidak | Ya | Tidak |
| Kelola alamat sendiri | Tidak | Ya | Tidak |
| Checkout | Tidak | Ya | Tidak |
| Lihat order sendiri | Tidak | Ya | Ya, untuk operasional |
| Kirim pembayaran order sendiri | Tidak | Ya | Tidak |
| Verifikasi pembayaran | Tidak | Tidak | Ya |
| Kelola kategori/produk | Tidak | Tidak | Ya |
| Ubah status pesanan | Tidak | Tidak | Ya |

Implementasi:
- Default permission API sebaiknya `IsAuthenticated`.
- Endpoint katalog publik secara eksplisit menggunakan `AllowAny`.
- Buat permission class seperti `IsAdminRole` dan object-level permission untuk kepemilikan data.
- Jangan hanya menyembunyikan tombol di frontend; backend wajib memeriksa akses.
- Jangan percaya `user_id`, `role`, `price`, `total_amount`, atau status sensitif dari request body.

## 7. API Design

Base path: `/api/v1/`

Gunakan JSON untuk request/response, kecuali endpoint upload bukti pembayaran yang dapat memakai `multipart/form-data`.

### 7.1 Authentication

| Method | Endpoint | Akses | Fungsi |
|---|---|---|---|
| POST | `/auth/register/` | Public | Registrasi customer |
| POST | `/auth/token/` | Public | Login dan memperoleh JWT |
| POST | `/auth/token/refresh/` | Public dengan refresh token | Memperbarui access token |
| GET | `/auth/me/` | Authenticated | Profil pengguna aktif |

### 7.2 Categories

| Method | Endpoint | Akses | Fungsi |
|---|---|---|---|
| GET | `/categories/` | Public | Daftar kategori aktif |
| GET | `/categories/{id}/` | Public | Detail kategori |
| POST | `/categories/` | Admin | Membuat kategori |
| PATCH | `/categories/{id}/` | Admin | Mengubah kategori |
| DELETE | `/categories/{id}/` | Admin | Nonaktifkan kategori (soft delete) |

### 7.3 Products

| Method | Endpoint | Akses | Fungsi |
|---|---|---|---|
| GET | `/products/` | Public | Daftar produk aktif |
| GET | `/products/{id}/` | Public | Detail produk |
| POST | `/products/` | Admin | Membuat produk |
| PATCH | `/products/{id}/` | Admin | Mengubah produk/stok |
| DELETE | `/products/{id}/` | Admin | Nonaktifkan produk |

Query parameter yang dapat disediakan:
- `search`: pencarian nama produk.
- `category`: filter berdasarkan kategori.
- `ordering`: urutkan harga atau waktu dibuat.
- `page`: nomor halaman.

### 7.4 Addresses

| Method | Endpoint | Akses | Fungsi |
|---|---|---|---|
| GET | `/addresses/` | Customer | Daftar alamat sendiri |
| POST | `/addresses/` | Customer | Tambah alamat |
| GET | `/addresses/{id}/` | Owner | Detail alamat sendiri |
| PATCH | `/addresses/{id}/` | Owner | Ubah alamat sendiri |
| DELETE | `/addresses/{id}/` | Owner | Hapus alamat sendiri |

### 7.5 Cart

| Method | Endpoint | Akses | Fungsi |
|---|---|---|---|
| GET | `/cart/` | Customer | Lihat cart sendiri |
| POST | `/cart/items/` | Customer | Tambah produk |
| PATCH | `/cart/items/{id}/` | Owner | Ubah quantity |
| DELETE | `/cart/items/{id}/` | Owner | Hapus item |

### 7.6 Orders

| Method | Endpoint | Akses | Fungsi |
|---|---|---|---|
| POST | `/orders/checkout/` | Customer | Membuat order dari cart |
| GET | `/orders/` | Customer | Riwayat order sendiri |
| GET | `/orders/{id}/` | Owner/Admin | Detail order |
| PATCH | `/admin/orders/{id}/status/` | Admin | Memperbarui status order |

### 7.7 Payments

| Method | Endpoint | Akses | Fungsi |
|---|---|---|---|
| POST | `/orders/{id}/payments/` | Owner | Mengirim pembayaran |
| GET | `/orders/{id}/payments/` | Owner/Admin | Riwayat pembayaran order |
| GET | `/admin/payments/` | Admin | Daftar pembayaran untuk diperiksa |
| POST | `/admin/payments/{id}/verify/` | Admin | Verifikasi pembayaran |
| POST | `/admin/payments/{id}/reject/` | Admin | Tolak pembayaran dengan alasan |

Endpoint dapat disesuaikan selama fungsi, akses, dan kontrak respons tetap terdokumentasi.

## 8. Business Logic Kritis

### 8.1 Checkout

Checkout adalah operasi paling kritis pada MVP.

Urutan yang diharapkan:
1. Pastikan user terautentikasi.
2. Ambil cart milik user dari token, bukan dari `user_id` request.
3. Pastikan cart memiliki item.
4. Validasi alamat benar-benar milik user.
5. Mulai `transaction.atomic()`.
6. Ambil produk terkait dan kunci baris stok yang diperlukan (`select_for_update()`).
7. Validasi produk aktif dan stok mencukupi.
8. Ambil harga terbaru dari database.
9. Hitung subtotal, biaya pengiriman, dan total di backend.
10. Buat Order dan OrderItem snapshot.
11. Kurangi stok sesuai kebijakan stok yang dipilih tim.
12. Kosongkan cart.
13. Commit transaksi dan kembalikan ringkasan order.

Jika satu langkah gagal, transaksi harus rollback sehingga tidak ada order setengah jadi atau stok yang berubah sebagian.

### 8.2 Payment Verification

1. Pastikan pemanggil adalah admin.
2. Ambil payment dan order terkait.
3. Pastikan payment masih dapat diproses.
4. Validasi nominal dan status order.
5. Simpan status payment, admin pemeriksa, dan waktu verifikasi.
6. Perbarui status order menjadi `paid`.
7. Jalankan perubahan dalam transaksi database yang konsisten.

### 8.3 Status Transition

Batasi perubahan status agar tidak melompat sembarangan. Contoh alur normal:

`pending_payment → paid → processing → shipped → completed`

`cancelled` hanya boleh dilakukan pada kondisi yang ditetapkan tim. Transisi status harus divalidasi di backend, bukan hanya melalui pilihan dropdown frontend.

## 9. Format Respons dan Error

Gunakan format respons yang konsisten. Contoh sukses:

```json
{
  "message": "Product retrieved successfully.",
  "data": {
    "id": 12,
    "name": "Wireless Mouse",
    "price": "150000.00"
  }
}
```

Contoh validasi:

```json
{
  "message": "Validation failed.",
  "errors": {
    "quantity": ["Ensure this value is greater than or equal to 1."]
  }
}
```

Gunakan HTTP status code secara tepat:
- `200 OK`: request berhasil.
- `201 Created`: resource berhasil dibuat.
- `204 No Content`: berhasil tanpa response body.
- `400 Bad Request`: input tidak valid.
- `401 Unauthorized`: belum terautentikasi/token tidak valid.
- `403 Forbidden`: sudah login tetapi tidak punya izin.
- `404 Not Found`: resource tidak ditemukan atau tidak dapat diakses.
- `409 Conflict`: konflik state, misalnya stok berubah saat checkout.

Jangan membocorkan stack trace atau detail internal database kepada client.

## 10. Swagger / OpenAPI Documentation

Gunakan `drf-spectacular`.

Rute dokumentasi yang disarankan:
- `/api/schema/` — OpenAPI schema.
- `/api/docs/` — Swagger UI.
- `/api/redoc/` — ReDoc.

Dokumentasi minimal harus menjelaskan:
- Deskripsi endpoint dan tujuannya.
- Request body dan query parameters.
- Response sukses dan error.
- Authentication yang dibutuhkan.
- Role/permission yang dibutuhkan.
- Contoh payload untuk alur penting.

Tambahkan anotasi schema pada endpoint yang request/response-nya tidak dapat ditebak otomatis oleh drf-spectacular.

## 11. Testing Checklist

### Accounts & JWT
- [ ] Registrasi berhasil.
- [ ] Email duplikat ditolak.
- [ ] Password tidak valid ditolak.
- [ ] Login mengembalikan token.
- [ ] Endpoint privat menolak request tanpa token.
- [ ] Refresh token bekerja sesuai konfigurasi.
- [ ] User publik tidak dapat mendaftarkan dirinya sebagai admin.

### Catalog
- [ ] Guest dapat melihat produk aktif.
- [ ] Produk nonaktif tidak tampil di katalog publik.
- [ ] Admin dapat membuat dan mengubah produk.
- [ ] Customer tidak dapat mengelola produk.

### Cart & Address
- [ ] Customer hanya melihat cart sendiri.
- [ ] Quantity nol/negatif ditolak.
- [ ] Produk yang sama tidak menghasilkan baris cart duplikat.
- [ ] Customer tidak dapat mengakses alamat milik orang lain.

### Checkout & Order
- [ ] Cart kosong tidak dapat di-checkout.
- [ ] Stok tidak cukup menyebabkan checkout gagal.
- [ ] Produk nonaktif tidak dapat dibeli.
- [ ] Harga dikalkulasi dari database.
- [ ] Order item menyimpan snapshot harga/nama/SKU.
- [ ] Alamat transaksi tersimpan sebagai snapshot.
- [ ] Kegagalan checkout tidak meninggalkan perubahan parsial.
- [ ] Customer tidak dapat melihat order customer lain.

### Payment & Admin
- [ ] Customer tidak dapat mengirim pembayaran untuk order orang lain.
- [ ] Customer tidak dapat memverifikasi pembayaran sendiri.
- [ ] Admin dapat menerima/menolak pembayaran.
- [ ] Penolakan menyimpan alasan.
- [ ] Verifikasi payment memperbarui status order secara konsisten.
- [ ] Transisi status order yang tidak valid ditolak.

## 12. Roadmap Pengerjaan Backend

| Tahap | Pekerjaan | Output / Definition of Done |
|---|---|---|
| 1. Setup | Buat project, virtualenv, dependencies, env, koneksi PostgreSQL | Project berjalan dan database terkoneksi |
| 2. Accounts | Custom User, role, register, JWT, permission dasar | Register/login/token dan endpoint privat teruji |
| 3. Catalog | Category dan Product model, serializer, CRUD, filtering | Katalog publik dan CRUD admin berjalan |
| 4. Addresses | Model dan API alamat | Customer dapat mengelola alamat miliknya |
| 5. Cart | Cart dan CartItem, API tambah/ubah/hapus | Keranjang customer berfungsi |
| 6. Orders | Order, OrderItem, checkout transaction | Checkout membuat snapshot dan mengelola stok secara konsisten |
| 7. Payments | Payment upload, verifikasi, penolakan | Alur pembayaran manual selesai |
| 8. Documentation & QA | Swagger, test suite, permission audit, README | Endpoint terdokumentasi dan skenario MVP lulus |

## 13. Deliverables Backend

- [ ] Source code Django REST API.
- [ ] Custom User Model dan JWT authentication.
- [ ] Authorization berbasis role dan kepemilikan objek.
- [ ] Model dan migration untuk seluruh tabel MVP.
- [ ] Endpoint katalog, cart, alamat, checkout, order, dan payment.
- [ ] Swagger UI dan ReDoc.
- [ ] Automated tests untuk fitur dan permission kritis.
- [ ] `.env.example` tanpa secret.
- [ ] README berisi setup lokal, migration, cara menjalankan server, dan dokumentasi API.

## 14. Risiko Teknis yang Harus Diperhatikan

| Risiko | Mitigasi |
|---|---|
| User mengirim harga/total palsu | Hitung ulang seluruh nilai transaksi di backend |
| Customer mengakses data user lain | Queryset dibatasi berdasarkan user aktif dan object permission |
| Stok menjadi negatif / overselling | Atomic transaction, row locking, dan validasi stok |
| Histori berubah setelah harga produk diedit | Simpan snapshot di OrderItem |
| Alamat lama berubah setelah checkout | Simpan snapshot alamat di Order |
| User mendaftar sebagai admin | Role registrasi publik selalu customer |
| Upload file berbahaya/tidak sesuai | Validasi tipe, ukuran, dan penyimpanan file |
| Dokumentasi tidak sesuai implementasi | Update schema dan tests bersama perubahan endpoint |

## 15. Keputusan yang Perlu Dikunci Sebelum Implementasi

- [ ] Formula biaya pengiriman MVP (sementara dapat 0 jika belum ada aturan).
- [ ] Apakah stok dikurangi saat checkout atau setelah pembayaran diverifikasi.
- [ ] Batas waktu pembayaran dan kebijakan pembatalan.
- [ ] Kebijakan percobaan pembayaran ulang setelah ditolak.
- [ ] Batas ukuran dan format file bukti transfer.
- [ ] Apakah admin mengelola pesanan melalui endpoint terpisah atau dashboard yang sama dengan area admin lain.

**Catatan penting:** keputusan kapan stok dikurangi harus disepakati karena memengaruhi checkout, pembatalan, dan verifikasi pembayaran. Jangan mengimplementasikan asumsi berbeda di beberapa endpoint.
