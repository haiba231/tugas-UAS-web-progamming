# Sistem Informasi Pencatatan Capaian Tahfidz Santri
**Pondok Pesantren Al-Ihsan Baron Bogor**

Aplikasi web berbasis **Laravel 12, MySQL, Tailwind CSS v4, Alpine.js, Chart.js, dan DomPDF** untuk pencatatan capaian hafalan baru (lintas surah, halaman pecahan desimal proporsional anti-*overlap*, nilai A–D berpredikat Arab), pencatatan muraja'ah sederhana, absensi sesi tahfidz anti-duplikat, Peta Progres 30 Juz interaktif, Rapor PDF siap cetak, dan rekap Excel/CSV secara *real time*.

---

## Fitur Utama & Ruang Lingkup
- **3 Hak Akses (Tanpa Registrasi Publik):**
  1. **Admin / PJ Al-Qur'an (`admin`)** — Dashboard global, kelola akun pengguna, biodata guru, wali santri (*One-to-Many*), kelompok tahfidz (+ PIN akses opsional 4–6 digit), periode semester aktif tunggal, data santri + **Hafalan Awal**, monitoring lintas kelompok, `activity_logs`, serta ekspor PDF & Excel/CSV.
  2. **Guru / Ustadz Penyimak (`guru`)** — Login memakai **1 akun guru bersama**, memilih kelompok & nama ustadz penyimak (+ verifikasi PIN hash dengan *rate limiting* maks. 5 percobaan/menit), tombol **Ganti Kelompok** di navbar tanpa logout, akses ketat hanya untuk santri pada `active_group_id`.
  3. **Wali Santri (`wali_santri`, *Read-Only*)** — Satu akun dapat tertaut ke 1 atau lebih anak (dengan kartu ringkasan semua anak + tab switcher), melihat KPI keseluruhan vs semester aktif, Peta Progres 30 Juz interaktif, grafik bulanan, riwayat setoran & predikat Arab (`Mumtaz`, `Jayyid Jiddan`, `Jayyid`, `Maqbul`), muraja'ah, absensi, dan unduh Rapor PDF.
- **Standar Mushaf 604 Halaman & Indeks Ayat Global (`1–6236`):**
  - Diparsing otomatis dari `database/seeders/data/quran-data.xml` (Tanzil.info, CC-BY) oleh `QuranMetadataSeeder` lengkap dengan validasi `114 surah / 30 juz / 604 halaman / 6236 ayat`.
  - Menggunakan *interval merging* sehingga setoran *overlap* tidak pernah dihitung ganda, dan Hafalan Awal maupun setoran semester sebelumnya tidak menggelembungkan capaian semester aktif.

---

## Panduan Instalasi Lokal (XAMPP, Composer, Node & Git)

### 1. Prasyarat
- **XAMPP** (Apache & MySQL, PHP 8.2+)
- **Composer 2.x**
- **Node.js 18+ & NPM**
- **Git**

### 2. Clone / Siapkan Proyek
```bash
git clone <url-repo-github-anda> tahfidz-al-ihsan
cd tahfidz-al-ihsan
```
*(Jika memulai dari folder lokal proyek ini, lewati langkah `git clone`.)*

### 3. Instal Dependensi PHP & Frontend
```bash
composer install
npm install
npm run build
```

### 4. Konfigurasi Lingkungan & Database MySQL
1. Salin file `.env.example` menjadi `.env` (jika belum ada) dan buat application key:
   ```bash
   copy .env.example .env
   php artisan key:generate
   ```
2. Pastikan konfigurasi database di `.env` mengarah ke MySQL XAMPP:
   ```env
   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=db_tahfidz
   DB_USERNAME=root
   DB_PASSWORD=
   ```
3. Jalankan **MySQL** dari XAMPP Control Panel, buka `http://localhost/phpmyadmin`, lalu buat database baru bernama **`db_tahfidz`** (collation `utf8mb4_unicode_ci`).
4. Pastikan file metadata resmi Al-Qur'an tersedia di:
   ```text
   database/seeders/data/quran-data.xml
   ```
5. Jalankan migrasi & seeder:
   ```bash
   php artisan migrate --seed
   ```
   Pastikan muncul konfirmasi:
   `QuranMetadataSeeder selesai: 114 surah, 30 juz, 604 halaman mushaf, 6236 ayat tervalidasi.`

### 5. Menjalankan Aplikasi Lokal
```bash
php artisan serve
```
Buka di browser: **`http://127.0.0.1:8000`**

*(Untuk pengembangan tampilan real-time, jalankan `npm run dev` pada terminal terpisah.)*

### 6. Menjalankan Automated Test (PHPUnit)
Pengujian otomatis berjalan terisolasi di SQLite `:memory:` (`phpunit.xml`), sehingga **tidak menghapus data di MySQL `db_tahfidz`**:
```bash
php artisan test
```

### 7. Simpan ke Git & GitHub
```bash
git add .
git commit -m "Initial release: Sistem Informasi Tahfidz Ponpes Al-Ihsan Baron Bogor"
git branch -M main
git remote add origin <url-repo-github-anda>
git push -u origin main
```

---

## Daftar Akun Demo (`DemoDataSeeder`)

| Peran | Email | Kata Sandi | Keterangan |
| :--- | :--- | :--- | :--- |
| **Admin / PJ Al-Qur'an** | `admin@alihsanbaron.sch.id` | `password` | Akses penuh seluruh modul & master data |
| **Guru (Akun Bersama)** | `guru@alihsanbaron.sch.id` | `password` | Pilih kelompok & ustadz setelah login |
| **Wali Santri (2 Anak)** | `wali.budi@alihsanbaron.sch.id` | `password` | Tertaut ke **Ahmad Zaki Ramadhan** & **Aisyah Humaira Santoso** |
| **Wali Santri (1 Anak)** | `wali.hendri@alihsanbaron.sch.id` | `password` | Tertaut ke **Muhammad Farhan Hakim** |
| **Wali Santri (1 Anak)** | `wali.siti@alihsanbaron.sch.id` | `password` | Tertaut ke **Nabila Azzahra Putri** |

### Daftar Kelompok Tahfidz & PIN Demo
- **Halaqah Abu Bakar Ash-Shiddiq** — PIN Aktif: **`1234`** (Ustadz default: Ust. Ahmad Fauzi, Lc.)
- **Halaqah Umar bin Khattab** — **Tanpa PIN** (Ustadz default: Ust. Muhammad Ridwan, S.Pd.I)
- **Halaqah Utsman bin Affan** — PIN Aktif: **`2026`** (Ustadz default: Ust. Abdurrahman Al-Hafidz)

---

## Atribusi Lisensi Metadata Al-Qur'an
**Data metadata Al-Qur'an: Tanzil.info (CC-BY).**  
Metadata struktur surah, batas juz (`juz_ranges`), dan batas halaman mushaf 604 halaman (`mushaf_pages`) bersumber dari Tanzil Project (`quran-data.xml`).
