# Probite Corner — Restaurant Food Ordering Web Application

Aplikasi web pemesanan makanan dan minuman **end-to-end** untuk restoran **Probite Corner** (*healthy casual dining* berfokus pada protein, bahan seimbang, dan harga terjangkau untuk mahasiswa). Dibangun penuh menggunakan **PHP Native (PDO)**, **MySQL/MariaDB**, **HTML5**, **CSS3**, **Bootstrap 5**, dan **Vanilla JavaScript** dalam satu aplikasi monolitik untuk Customer dan Admin (*Owner* & *Staff*).

---

## 1. Kebutuhan Aplikasi & Stack

- **Web Server:** Apache 2.4+ (`mod_rewrite` aktif) — standar bawaan XAMPP
- **PHP:** PHP 8.1+ (disarankan 8.2 / 8.3 pada XAMPP terbaru) dengan ekstensi `pdo_mysql`, `fileinfo`, `mbstring`
- **Database:** MySQL 8.0+ atau MariaDB 10.4+ (InnoDB, `utf8mb4_unicode_ci`)
- **Frontend:** HTML5, CSS3 (design tokens terpusat), Bootstrap 5.3.3, Vanilla JS, `localStorage` untuk keranjang
- **Timezone:** `Asia/Jakarta` (WIB)

---

## 2. Instalasi XAMPP & Menjalankan Apache / MySQL

1. Instal [XAMPP](https://www.apachefriends.org/) pada komputer Anda.
2. Salin folder `probite-corner/` ke dalam direktori web root XAMPP:
   - Windows: `C:\xampp\htdocs\probite-corner`
   - macOS/Linux: `/opt/lampp/htdocs/probite-corner`
3. Buka **XAMPP Control Panel**, lalu klik **Start** pada layanan **Apache** dan **MySQL**.

---

## 3. Pembuatan Database

1. Buka `http://localhost/phpmyadmin`.
2. Klik tab **SQL** atau **New**, atau langsung import file `database/schema.sql` (file ini sudah menyertakan perintah `CREATE DATABASE IF NOT EXISTS probite_corner`).

---

## 4. Import `database/schema.sql` dan `database/seed.sql`

1. Di phpMyAdmin, pilih menu **Import** → pilih file `database/schema.sql` → klik **Go**.
2. Setelah database `probite_corner` dan 8 tabel inti (`users`, `categories`, `products`, `labels`, `product_labels`, `daily_queue_sequences`, `orders`, `order_items`) terbentuk, pilih database **`probite_corner`** di sidebar kiri.
3. Pilih menu **Import** → pilih file `database/seed.sql` → klik **Go**.
4. Pastikan data terisi tepat:
   - **3 akun Admin** (1 Owner, 2 Staff — seluruh PIN tersimpan sebagai bcrypt hash)
   - **7 kategori** berurutan (`Steak`, `Salad`, `Burrito`, `Rice Bowl`, `Juice`, `Smoothies`, `Refresher`)
   - **28 produk** (4 produk per kategori, seluruhnya berstatus `Tersedia`)

> **Catatan Data:** Harga dan angka nutrisi pada seed awal merupakan estimasi perencanaan awal berdasarkan standar resep penyajian, bukan hasil uji laboratorium atau costing pemasok aktual.

---

## 5. Konfigurasi `.env`, Base URL, dan Identitas Restoran

File `.env` sudah disertakan dengan nilai default XAMPP (dan `.env.example` sebagai template). Sesuaikan bila perlu:

```ini
APP_BASE_URL=
APP_TIMEZONE=Asia/Jakarta
DB_HOST=127.0.0.1
DB_PORT=3306
DB_NAME=probite_corner
DB_USER=root
DB_PASS=
TAX_RATE=0.10
SESSION_TIMEOUT_SECONDS=900
UPLOAD_MAX_BYTES=2097152
RESTAURANT_SPECIAL_CLOSED=false
RESTAURANT_SPECIAL_CLOSED_REASON=""
```

- **Base URL otomatis:** Kosongkan `APP_BASE_URL` saat berjalan di `http://localhost/probite-corner/` — aplikasi otomatis mendeteksi path dan aset.
- **Identitas & Jam Operasional Restoran:** Diatur terpusat di `app/config/restaurant.php`.
- **Penutupan Khusus (Special Closure):** Ubah `RESTAURANT_SPECIAL_CLOSED=true` pada `.env`.

---

## 6. Permission Folder Upload & Storage

Pastikan Apache/PHP memiliki izin tulis pada:
- `public/uploads/products/` (penyimpanan foto produk lokal; eksekusi PHP diblokir oleh `public/uploads/.htaccess`)
- `storage/logs/` (log error PHP)

Pada Windows XAMPP izin tulis biasanya sudah aktif otomatis. Pada Linux/macOS atau hosting cPanel, jalankan:
```bash
chmod -R 755 public/uploads/products storage/logs
```

---

## 7. Akun Demo Admin (Khusus Development)

Halaman login Admin dapat diakses melalui tautan **`I’m an Admin`** di bagian footer website atau langsung ke `/admin/login`.

| Profil Akun | Role | PIN Demo (Development Only) | Hak Akses |
|---|---|---|---|
| **Owner Probite** | `Owner` | `123456` | Akses penuh 5 modul + Omzet & Rata-rata + CRUD Menu/Kategori/Label |
| **Kasir & Dapur 1** | `Staff` | `654321` | Ringkasan (tanpa Omzet/Rata-rata), Pesanan, Antrean, Menu (Read-Only), Inventori |
| **Kasir & Dapur 2** | `Staff` | `112233` | Sama dengan Staff (bisa login bersamaan dari browser/perangkat berbeda) |

> **Keamanan:** PIN disimpan sebagai hash `password_hash()` (`$2y$10$...`). Ganti hash PIN pada tabel `users` sebelum deployment produksi.

---

## 8. Cara Menjalankan di Localhost

1. Buka browser dan kunjungi:
   - **Customer Landing Page:** `http://localhost/probite-corner/`
   - **Halaman Katalog & Order:** `http://localhost/probite-corner/order`
   - **Panel Admin Login:** `http://localhost/probite-corner/admin/login`

---

## 9. Deployment ke Hosting PHP / MySQL

1. Unggah seluruh folder proyek ke server. Sangat disarankan mengarahkan *Document Root* domain/subdomain langsung ke folder `public/` (sehingga `.env`, `app/`, `database/`, dan `storage/` berada di luar web root publik).
2. Jika menggunakan *shared hosting* (`public_html`) tanpa akses ubah Document Root, file `.htaccess` di root proyek sudah memblokir akses langsung ke `app/`, `database/`, `storage/`, `routes/`, dan `.env`.
3. Perbarui `.env` dengan kredensial MySQL hosting, set `APP_DEBUG=false`, `SESSION_COOKIE_SECURE=true` (saat HTTPS aktif), dan isi `APP_BASE_URL` sesuai domain Anda.

---

## 10. Backup & Restore Manual via phpMyAdmin

- **Backup:** Buka phpMyAdmin → pilih database `probite_corner` → tab **Export** → metode **Quick** (format SQL) → klik **Export** untuk mengunduh file `.sql`.
- **Restore:** Buka phpMyAdmin → pilih database `probite_corner` → tab **Import** → pilih file backup `.sql` → klik **Import**.
