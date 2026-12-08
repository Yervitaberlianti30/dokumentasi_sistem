# Instalasi

Panduan ini menjelaskan langkah-langkah memasang dan menjalankan **Platform Creator** di komputer lokal dari proses *clone* repositori hingga aplikasi dapat diakses melalui browser, termasuk cara menyiapkan akun **Tim Creative** pertama.

---

## Prasyarat

Pastikan perangkat Anda sudah terpasang perangkat lunak berikut:

| Komponen | Keterangan |
|---|---|
| **Git** | Digunakan untuk mengunduh source code repositori. |
| **Go** | Versi **1.27** atau versi Go yang kompatibel. |
| **MySQL / MariaDB** | Dapat menggunakan layanan MySQL dari **XAMPP**,  **MySQL Server** yang berjalan di port `3306`. |
| **Browser** | Chrome, Edge, atau Firefox versi terbaru. |

---

## Langkah Instalasi

### 1. Clone Repositori

Buka terminal (PowerShell atau Command Prompt), lalu unduh repositori proyek dan masuk ke direktori proyek:

```powershell
git clone https://github.com/Yervitaberlianti30/platform_creator.git
cd platform_creator
```

!!! note "platfrom-creator"
    Perintah `git clone` di atas membuat folder `platform_creator`, jadi lanjutkan dengan `cd platform_creator`. Jika Anda meng-clone repositori ke folder dengan nama lain, ganti `platform_creator` pada perintah `cd` dengan nama folder tersebut.

### 2. Aktifkan Layanan MySQL

1. Buka **XAMPP**.
2. Jalankan service **MySQL** hingga berstatus aktif di `127.0.0.1:3306`.

!!! info "Pembuatan Database & Tabel Otomatis"
    Pada konfigurasi saat ini (`backend/config/database.go`), aplikasi terhubung ke MySQL lokal pada alamat `127.0.0.1:3306` dengan pengguna `root` tanpa password. Pastikan konfigurasi MySQL lokal Anda sesuai. Saat server Go dijalankan, aplikasi akan otomatis:

    - Membuat database `platform_creator` jika belum ada (`CREATE DATABASE IF NOT EXISTS`).
    - Menjalankan migrasi tabel (`users`, `buku`, `campaign`, `partisipasi_campaign`, `submissions`, `performa`, `auth_sessions`, `meta_accounts`, dan `social_posts`).
    - Mengisi data awal dua buku: *Persiapan UKOM Profesi Ners Jilid 1* dan *Persiapan UKOM Profesi Ners Jilid 2*.

### 3. Unduh Dependensi dan Jalankan Server

Pastikan Go sudah terpasang, lalu jalankan perintah berikut dari folder proyek:

```powershell
go mod download
go run .
```

Jika berhasil berjalan tanpa error, terminal akan menampilkan pesan bahwa:

- Database berhasil terhubung.
- Layanan sinkronisasi statistik latar belakang aktif.
- Worker publikasi Meta aktif.
- Server HTTP Gin berjalan pada port `:8080`.

File `.env` tidak diperlukan untuk menjalankan aplikasi secara lokal. Jika ingin menghubungkan akun Instagram/Meta, ikuti panduan [Konfigurasi](configuration.md). Jangan unggah rahasia integrasi ke repositori.

### 4. Buka Aplikasi di Browser

Buka browser dan akses alamat berikut:

```text
http://localhost:8080
```

Jika halaman **Beranda Platform Creator** sudah muncul, instalasi aplikasi telah berhasil.

---

## Login dengan Akun Tim Creative

Akun **Tim Creative** pertama sudah dibuat otomatis oleh aplikasi saat pertama kali dijalankan, jika database belum memiliki pengguna dengan peran `creative`. Anda tidak perlu membuat akun tersebut secara manual.

Gunakan akun awal berikut untuk login:

| Kolom | Nilai |
|---|---|
| Email | `creative@platform.com` |
| Password | `******` |

Buka `http://localhost:8080/login`, masukkan email dan password di atas, lalu Anda akan diarahkan ke dashboard Tim Creative (`/creative/dashboard`).


Halaman pendaftaran publik (`/register`) hanya membuat akun dengan peran **Creator**. Untuk mencoba alur Creator, daftar melalui `http://localhost:8080/register` dengan password minimal 8 karakter, lalu login melalui `/login`.

---

## Langkah Selanjutnya

Untuk mengatur variabel `.env` dan menghubungkan akun Meta/Instagram, lanjutkan ke halaman [Konfigurasi](configuration.md).
