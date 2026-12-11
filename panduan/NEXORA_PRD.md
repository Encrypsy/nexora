# NEXORA — Product Requirements Document (PRD)

**Dokumen:** Product Requirement Document  
**Versi:** 1.0  
**Status:** Draft untuk MVP  
**Audiens:** Product Manager, UI/UX Designer, Frontend Developer, Backend Developer, QA  
**Produk:** Website e-commerce satu toko (single-store)

---

## 1. Ringkasan Produk

NEXORA adalah website e-commerce yang memungkinkan pelanggan melihat katalog produk, memasukkan produk ke keranjang, membuat pesanan, mengirim pembayaran manual, dan memantau status pesanan. Admin toko dapat mengelola katalog serta memproses pesanan dan verifikasi pembayaran.

Dokumen ini menjelaskan **apa yang harus dilakukan produk dan bagaimana perilaku aplikasi dari sudut pandang pengguna**. Detail implementasi database dan endpoint API berada di dokumen terpisah: `NEXORA_BACKEND_SPEC.md`.

## 2. Tujuan MVP

MVP (Minimum Viable Product) adalah versi paling sederhana yang sudah dapat menyelesaikan kebutuhan utama pengguna.

Target utama MVP NEXORA:
1. Pengunjung dapat menemukan dan melihat produk.
2. Pelanggan dapat membuat akun dan masuk ke aplikasi.
3. Pelanggan dapat mengelola keranjang belanja.
4. Pelanggan dapat checkout dan membuat pesanan.
5. Pelanggan dapat mengirim bukti/informasi pembayaran manual.
6. Admin dapat memverifikasi pembayaran dan memperbarui proses pesanan.
7. Pelanggan dapat melihat riwayat serta status pesanannya.

**Kriteria keberhasilan MVP:** satu alur belanja dari melihat produk sampai pesanan selesai dapat dilakukan tanpa proses manual di luar aplikasi, kecuali transfer dan pemeriksaan pembayaran.

## 3. Pengguna dan Hak Akses

| Pengguna | Deskripsi | Kebutuhan utama |
|---|---|---|
| Guest | Pengunjung yang belum masuk | Melihat katalog, kategori, dan detail produk; mendaftar atau login |
| Customer | Pelanggan yang sudah login | Mengelola keranjang, alamat, checkout, pembayaran, dan pesanan |
| Admin | Pengelola toko | Mengelola kategori/produk/stok, memeriksa pembayaran, dan memproses pesanan |

Aturan umum:
- Guest tidak dapat membuat pesanan.
- Customer hanya dapat mengakses keranjang, alamat, pembayaran, dan pesanan miliknya sendiri.
- Admin memiliki area pengelolaan toko yang tidak tersedia bagi customer.
- Admin tidak boleh mengakses fungsi customer dengan cara yang melewati aturan keamanan aplikasi.

## 4. Prioritas Fitur

### 4.1 Must Have — wajib untuk MVP

| ID | Fitur | Pengguna | Hasil yang diharapkan |
|---|---|---|---|
| F-01 | Registrasi | Guest | Akun customer berhasil dibuat |
| F-02 | Login dan logout | Customer, Admin | Pengguna dapat masuk dan mengakhiri sesi |
| F-03 | Katalog produk | Semua | Daftar produk aktif dapat dilihat |
| F-04 | Detail produk | Semua | Informasi produk, harga, foto, dan ketersediaan terlihat |
| F-05 | Kategori produk | Semua | Produk dapat ditelusuri berdasarkan kategori |
| F-06 | Keranjang | Customer | Produk dapat ditambahkan, diubah jumlahnya, dan dihapus |
| F-07 | Alamat pengiriman | Customer | Customer dapat menambah, mengubah, dan memilih alamat |
| F-08 | Checkout | Customer | Pesanan dibuat berdasarkan keranjang dan alamat pilihan |
| F-09 | Pembayaran manual | Customer | Customer dapat mengirim informasi/bukti transfer |
| F-10 | Verifikasi pembayaran | Admin | Admin dapat menerima atau menolak pembayaran |
| F-11 | Pengelolaan pesanan | Admin | Admin dapat memperbarui status proses pesanan |
| F-12 | Riwayat pesanan | Customer | Customer dapat melihat daftar dan detail pesanannya |
| F-13 | Pengelolaan produk | Admin | Admin dapat membuat, mengubah, mengaktifkan, dan menonaktifkan produk |
| F-14 | Pengelolaan kategori | Admin | Admin dapat membuat dan mengubah kategori |

### 4.2 Should Have — setelah alur utama stabil

- Pencarian produk.
- Filter dan pengurutan produk.
- Profil customer dan perubahan data dasar.
- Indikator stok yang lebih informatif.
- Notifikasi status pesanan melalui email.

### 4.3 Could Have — pengembangan lanjutan

- Wishlist.
- Review dan rating produk.
- Voucher dan kupon diskon.
- Integrasi payment gateway.
- Integrasi kurir dan pelacakan pengiriman.
- Notifikasi real-time.
- Dashboard analitik penjualan.

### 4.4 Won't Have — di luar cakupan MVP

- Multi-vendor / marketplace.
- Rekomendasi produk berbasis AI.
- Multi-gudang dan manajemen inventori kompleks.
- Refund dan retur otomatis yang kompleks.
- Program loyalty points.

Prioritas dapat berubah setelah evaluasi kebutuhan, tetapi fitur Must Have tidak boleh dikorbankan tanpa persetujuan tim.

## 5. Alur Dasar Aplikasi

### 5.1 Alur Guest

1. Guest membuka halaman utama.
2. Aplikasi menampilkan katalog produk aktif dan kategori.
3. Guest dapat membuka detail produk.
4. Jika ingin checkout atau menggunakan keranjang, aplikasi meminta Guest login atau registrasi.

### 5.2 Alur Customer: Belanja sampai Pesanan

```mermaid
flowchart TD
    A[Customer membuka website] --> B[Melihat katalog]
    B --> C[Memilih produk]
    C --> D[Melihat detail produk]
    D --> E{Sudah login?}
    E -- Belum --> F[Login atau registrasi]
    F --> G[Menambahkan produk ke keranjang]
    E -- Sudah --> G
    G --> H[Membuka keranjang]
    H --> I[Mengubah jumlah atau menghapus item]
    I --> J[Melanjutkan checkout]
    J --> K[Memilih alamat pengiriman]
    K --> L[Meninjau ringkasan pesanan]
    L --> M{Konfirmasi checkout?}
    M -- Tidak --> H
    M -- Ya --> N[Pesanan dibuat]
    N --> O[Mengirim informasi/bukti pembayaran]
    O --> P[Menunggu verifikasi]
    P --> Q{Pembayaran diterima?}
    Q -- Tidak --> R[Melihat alasan penolakan dan mengirim ulang]
    R --> O
    Q -- Ya --> S[Pesanan diproses admin]
    S --> T[Pesanan dikirim]
    T --> U[Pesanan selesai]
```

### 5.3 Alur Admin

```mermaid
flowchart TD
    A[Admin login] --> B[Dashboard admin]
    B --> C[Kelola kategori]
    B --> D[Kelola produk dan stok]
    B --> E[Melihat pesanan masuk]
    E --> F[Memeriksa pembayaran]
    F --> G{Pembayaran valid?}
    G -- Tidak --> H[Menolak dengan alasan]
    G -- Ya --> I[Menerima pembayaran]
    I --> J[Memproses pesanan]
    J --> K[Memperbarui status pengiriman]
```

## 6. Detail Perilaku Fitur

### 6.1 Katalog dan Detail Produk
- Hanya produk aktif yang ditampilkan di katalog publik.
- Informasi minimum: nama, foto utama, harga, kategori, deskripsi, dan status ketersediaan.
- Produk yang stoknya habis tetap dapat ditampilkan, tetapi tidak dapat ditambahkan ke keranjang.
- Produk nonaktif tidak dapat dibeli.

### 6.2 Keranjang
- Keranjang hanya tersedia bagi customer yang sudah login.
- Customer dapat menambah produk, mengubah kuantitas, dan menghapus item.
- Kuantitas harus lebih dari nol.
- Aplikasi menampilkan subtotal berdasarkan harga produk terkini.
- Perubahan harga atau stok dapat membuat ringkasan keranjang berubah saat dibuka kembali.

### 6.3 Checkout
- Customer harus memilih alamat pengiriman.
- Sebelum pesanan dibuat, aplikasi menampilkan produk, kuantitas, harga, subtotal, biaya pengiriman, dan total.
- Total akhir dihitung oleh sistem, bukan ditentukan oleh angka yang diketik customer.
- Jika stok tidak mencukupi atau produk sudah tidak aktif, checkout ditolak dan customer diberi informasi yang jelas.
- Setelah berhasil, customer mendapat nomor pesanan dan instruksi pembayaran.

### 6.4 Pembayaran Manual
- Metode MVP: transfer bank/manual.
- Customer mengirim nominal dan informasi referensi atau bukti pembayaran sesuai UI yang disediakan.
- Status awal pembayaran adalah menunggu pemeriksaan.
- Admin dapat menerima atau menolak pembayaran.
- Jika ditolak, alasan penolakan harus ditampilkan kepada customer.
- Customer dapat mengirim ulang pembayaran sesuai kebijakan aplikasi.

### 6.5 Status Pesanan

| Status | Makna bagi customer |
|---|---|
| Menunggu pembayaran | Pesanan sudah dibuat, pembayaran belum diterima |
| Dibayar | Pembayaran telah diverifikasi |
| Diproses | Toko sedang menyiapkan pesanan |
| Dikirim | Pesanan telah diserahkan untuk pengiriman |
| Selesai | Pesanan telah selesai |
| Dibatalkan | Pesanan dibatalkan |

Perubahan status harus mengikuti urutan proses yang masuk akal. Status pembayaran dan status pesanan merupakan dua informasi berbeda.

## 7. Halaman / Layar yang Dibutuhkan

### Area publik
- Beranda / katalog.
- Daftar produk berdasarkan kategori.
- Detail produk.
- Registrasi.
- Login.

### Area customer
- Keranjang.
- Checkout dan pemilihan alamat.
- Daftar alamat.
- Instruksi dan pengiriman pembayaran.
- Riwayat pesanan.
- Detail pesanan dan status.

### Area admin
- Dashboard ringkas.
- Daftar dan formulir kategori.
- Daftar dan formulir produk.
- Daftar pesanan.
- Detail pesanan.
- Pemeriksaan pembayaran dan pembaruan status.

Dokumen ini tidak menentukan desain visual final. UI/UX Designer menentukan layout, komponen, responsif, dan state visual berdasarkan kebutuhan di atas.

## 8. Acceptance Criteria MVP

MVP dapat dianggap siap diuji jika:

- [ ] Guest dapat melihat katalog dan detail produk aktif.
- [ ] Guest dapat registrasi dan login.
- [ ] Customer dapat menambahkan, mengubah, dan menghapus item keranjang.
- [ ] Customer dapat mengelola alamat pengiriman.
- [ ] Customer dapat checkout dengan stok yang tersedia.
- [ ] Sistem menolak checkout jika stok tidak cukup atau produk tidak aktif.
- [ ] Harga dan total pesanan dihitung oleh sistem.
- [ ] Pesanan menyimpan rincian harga dan alamat pada saat transaksi.
- [ ] Customer dapat mengirim pembayaran manual.
- [ ] Admin dapat menerima atau menolak pembayaran.
- [ ] Customer dapat melihat status dan riwayat pesanan.
- [ ] Customer tidak dapat melihat atau mengubah data milik customer lain.
- [ ] Admin dapat mengelola kategori, produk, dan stok.
- [ ] Alur utama diuji pada ukuran desktop dan mobile.

## 9. Pembagian Tanggung Jawab Tim

| Role | Tanggung jawab utama |
|---|---|
| Product Manager | Menjaga scope, prioritas, acceptance criteria, dan keputusan produk |
| UI/UX Designer | User flow, wireframe, desain layar, komponen, dan state UI |
| Frontend Developer | Implementasi halaman, interaksi, validasi tampilan, dan integrasi API |
| Backend Developer | Database, business logic, API, autentikasi, authorization, dan dokumentasi API |
| QA / Tester | Menguji alur, validasi, hak akses, dan skenario gagal |

## 10. Di Luar Keputusan Dokumen Ini

Beberapa detail teknis—seperti nama tabel, tipe kolom, endpoint, format token, dan struktur folder backend—ditentukan di `NEXORA_BACKEND_SPEC.md`.

Keputusan produk yang masih perlu dikonfirmasi tim:
- Besaran atau rumus biaya pengiriman untuk MVP.
- Informasi rekening/instruksi pembayaran yang ditampilkan.
- Batas waktu pembayaran dan kebijakan pembatalan otomatis.
- Apakah customer boleh membatalkan pesanan sebelum dibayar.
- Batas ukuran dan format bukti pembayaran.
- Apakah MVP menggunakan satu admin atau beberapa admin.
