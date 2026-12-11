# Unit Converter — Aplikasi Konversi Satuan Berbasis Laravel

Aplikasi web konversi satuan untuk kategori **Panjang (Length)**, **Berat (Weight)**, dan **Suhu (Temperature)** yang dibangun menggunakan framework Laravel dengan pemrosesan sisi server (*server-side processing*), arsitektur berlapis (*Route – Form Request – Controller – Service – Blade*), validasi batas fisika ketat, antarmuka responsif *mobile-first*, serta cakupan pengujian otomatis (*Unit Test* & *Feature Test*).

**Referensi Spesifikasi Proyek**: [roadmap.sh Unit Converter](https://roadmap.sh/projects/unit-converter)
- **URL Aplikasi Publik**: [laravel-unit-converter-production-8a93c208.up.railway.app](https://laravel-unit-converter-salsa-8a93c208.up.railway.app/converter/temperature)
- **Repositori Kode Sumber**: https://github.com/salsaen/laravel-unit-converter

> **Catatan Dokumentasi**: Tambahkan tangkapan layar (*screenshot*) antarmuka beranda dan halaman konversi pada direktori `docs/` (misalnya `docs/screenshot-home.png` dan `docs/screenshot-converter.png`) setelah aplikasi dijalankan, lalu tautkan di bagian ini.

---

## 1. Tujuan Pembelajaran dan Ruang Lingkup Fitur

Proyek ini dirancang untuk mengimplementasikan pola rekayasa perangkat lunak web modern yang bersih, aman, dan teruji tanpa bergantung pada basis data (*stateless web application*):

### Ruang Lingkup Fitur Utama
- **Navigasi Multi-Kategori**: Perpindahan mulus antara halaman beranda (`/`) dan tiga kategori konversi (`/converter/length`, `/converter/weight`, `/converter/temperature`) dengan indikator status aktif dan aksesibilitas pembaca layar (`aria-current="page"`).
- **Pemrosesan Sisi Server (*Server-Side Processing*)**: Seluruh kalkulasi dieksekusi di server melalui pengiriman formulir HTTP `POST` dengan pola **Post-Redirect-Get (PRG)** untuk mencegah pengiriman ulang data ganda (*duplicate submission*) saat pengguna menyegarkan halaman (*refresh* / `F5`).
- **Validasi Input dan Batas Fisik Ketat**:
  - Menolak input kosong (`required`), teks non-numerik (`numeric`), satuan lintas kategori (`Rule::in()`), serta angka yang melampaui batas presisi ganda IEEE 754 (`is_finite()`, mencegah hasil `INF`).
  - Menolak nilai negatif ($< 0$) pada besaran fisik panjang dan berat, sementara tetap menerima nilai nol ($0$).
  - Menerima suhu negatif yang valid (seperti $-40^\circ\text{C}$) dan menolak suhu di bawah batas **nol mutlak** ($-273{,}15^\circ\text{C}$, $-459{,}67^\circ\text{F}$, dan $0\text{ K}$).
- **Retensi State dan Perlindungan Keamanan**:
  - Mempertahankan nilai input (`old()`) dan pilihan dropdown satuan setelah pengiriman formulir (baik saat berhasil maupun gagal validasi).
  - Melindungi setiap permintaan `POST` menggunakan token `@csrf` serta mencegah *Cross-Site Scripting* (XSS) melalui *auto-escaping* Blade (`{{ ... }}`).
- **Antarmuka Responsif dan Aksesibel**: Tata letak *mobile-first* berbasis CSS murni dengan *design tokens* (`:root`), indikator fokus keyboard (`:focus-visible`), pembungkusan angka presisi panjang (`overflow-wrap: anywhere`), serta kompilasi aset melalui Vite tanpa dependensi framework CSS/JS tambahan.

---

## 2. Daftar Satuan yang Didukung

| Kategori | Parameter URL | Jumlah Satuan | Satuan yang Didukung (Kode Internal) |
| :--- | :--- | :---: | :--- |
| **Panjang (Length)** | `length` | 8 | Millimeter (`mm`), Centimeter (`cm`), Meter (`m`), Kilometer (`km`), Inch (`inch`), Foot (`foot`), Yard (`yard`), Mile (`mile`) |
| **Berat (Weight)** | `weight` | 5 | Milligram (`mg`), Gram (`g`), Kilogram (`kg`), Ounce (`ounce`), Pound (`pound`) |
| **Suhu (Temperature)** | `temperature` | 3 | Celsius (`celsius`), Fahrenheit (`fahrenheit`), Kelvin (`kelvin`) |

---

## 3. Teknologi yang Digunakan

*Isi kolom **Versi Aktual Terverifikasi** di bawah ini berdasarkan output perintah `php -v`, `php artisan --version`, `composer -V`, dan `node -v` pada lingkungan Anda:*

| Komponen | Teknologi | Persyaratan Minimum | Versi Aktual Terverifikasi |
| :--- | :--- | :---: | :---: |
| **Bahasa Pemrograman** | PHP | $\ge 8.2.0$ | `<VERSI_PHP_AKTUAL>` |
| **Backend Framework** | Laravel | $11.\text{x}$ / $12.\text{x}$ / $13.\text{x}$ | `<VERSI_LARAVEL_AKTUAL>` |
| **Manajer Paket PHP** | Composer | $\ge 2.2.0$ | `<VERSI_COMPOSER_AKTUAL>` |
| **Templating Engine** | Laravel Blade | Bawaan Laravel | Bawaan Laravel |
| **Frontend Asset Bundler** | Vite + CSS Murni | Node.js $\ge 18.\text{x}$ | `<VERSI_NODE_AKTUAL>` |
| **Automated Testing** | PHPUnit | Bawaan Laravel | `<VERSI_PHPUNIT_AKTUAL>` |
| **Penyimpanan Sesi** | File / Cookie Session | Tanpa Database | Tanpa Database |

---

## 4. Prasyarat Instalasi

Pastikan perangkat lunak berikut telah terinstal dan terdaftar di *PATH* sistem operasi Anda:

1. **PHP** versi $8.2$ atau lebih baru (dengan ekstensi standar Laravel: `mbstring`, `openssl`, `tokenizer`, `xml`, `ctype`, `json`, `bcmath`, `fileinfo`).
2. **Composer** versi $2.2$ atau lebih baru.
3. **Node.js** versi $18$ LTS atau lebih baru beserta **NPM**.
4. **Git** untuk kloning dan pengelolaan repositori.

---

## 5. Instalasi, Konfigurasi, dan Menjalankan Aplikasi Lokal

1. **Unduh repositori proyek**:
   ```bash
   git clone <URL_REPOSITORY_GITHUB_ANDA> unit-converter
   cd unit-converter