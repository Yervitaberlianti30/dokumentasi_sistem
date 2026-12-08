# Konfigurasi

Halaman ini menjelaskan konfigurasi yang tersedia di sistem Platform Creator. Aplikasi dapat dijalankan untuk penggunaan lokal dasar tanpa `.env`. Untuk menghubungkan Instagram sungguhan melalui OAuth Meta, isi konfigurasi Meta di bawah ini.

Di menu **Media Sosial** ada dua jalur yang berbeda:

- **Masukkan Akun** menambahkan akun untuk simulasi/demo. Sistem tidak menghubungi TikTok atau Instagram dan publikasi akun tersebut hanya mengubah status di aplikasi.
- **Hubungkan akun Instagram** menjalankan OAuth Meta dan memakai Meta Graph API. Jalur inilah yang memerlukan Meta App dan variabel `META_*`.

---

## Menyiapkan File `.env`

Salin template `.env.example` ke `.env` di folder utama proyek:

```powershell
Copy-Item .env.example .env
```

Nama variabel di template proyek (nilainya sengaja dikosongkan):

```env
PORT=
APP_URL=
PUBLIC_APP_URL=
DB_HOST=
DB_PORT=
DB_USER=
DB_PASSWORD=
DB_NAME=
SESSION_SECRET=
META_APP_ID=
META_APP_SECRET=
META_REDIRECT_URI=
META_GRAPH_API_VERSION=
META_TOKEN_ENCRYPTION_KEY=
```

Jalankan aplikasi dari folder utama proyek agar `.env` terbaca. Nilai environment yang sudah ditetapkan di sistem operasi akan diprioritaskan daripada nilai di `.env`. Setelah mengubah `.env`, hentikan lalu jalankan ulang aplikasi agar konfigurasi dibaca kembali. 

### Daftar Variabel

| Variabel | Kegunaan dan catatan |
|---|---|
| `PORT` | Template menyediakan variabel ini, tetapi server saat ini menggunakan port tetap `8080` (`:8080`). Mengubah `PORT` belum mengubah port aplikasi. |
| `APP_URL` | Cadangan URL dasar untuk membentuk URL media unggahan jika `PUBLIC_APP_URL` kosong. Agar Meta dapat mengambil unggahan lokal, nilainya harus berupa URL HTTPS publik yang menuju aplikasi. |
| `PUBLIC_APP_URL` | URL publik aplikasi, diutamakan daripada `APP_URL` untuk membentuk URL media unggahan. Gunakan alamat HTTPS yang dapat diakses Meta, bukan `localhost`. Jika keduanya kosong atau bukan HTTPS, unggahan lokal akan tetap menjadi path lokal dan tidak dapat diambil Meta untuk publikasi. |
| `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME` | Tersedia di template, tetapi belum digunakan oleh konfigurasi database saat ini. Aplikasi menggunakan MySQL di `127.0.0.1:3306`, pengguna `root` tanpa password, dan database `platform_creator`. |
| `SESSION_SECRET` | Tersedia di template, tetapi belum digunakan oleh mekanisme sesi aplikasi saat ini. |
| `META_APP_ID` | App ID dari aplikasi yang dibuat di Meta for Developers. |
| `META_APP_SECRET` | App Secret dari aplikasi Meta. Simpan sebagai rahasia dan jangan dibagikan. |
| `META_REDIRECT_URI` | URL callback OAuth. Harus sama persis dengan URL yang didaftarkan pada pengaturan Facebook Login di Meta App. |
| `META_GRAPH_API_VERSION` | Versi Meta Graph API. Kode menggunakan `v22.0` jika variabel ini dikosongkan; gunakan versi yang masih didukung Meta. |
| `META_TOKEN_ENCRYPTION_KEY` | Kunci enkripsi token Meta, berupa teks Base64 dari 32 byte acak. Kode saat ini memakai kunci bawaan jika variabel ini kosong, sehingga integrasi mungkin terlihat aktif tanpa kunci khusus. Ganti dengan kunci acak milik Anda sebelum menghubungkan akun sungguhan. Pertahankan nilai yang sama setelah akun dihubungkan; menggantinya membuat token tersimpan tidak bisa didekripsi dan akun perlu dihubungkan ulang. |

Pada pengembangan lokal, callback yang digunakan aplikasi adalah:

```text
http://localhost:8080/creative/social/meta/callback
```

Untuk server publik, gunakan callback HTTPS dengan path yang sama, misalnya `https://<domain-aplikasi>/creative/social/meta/callback`. Ganti `<domain-aplikasi>` dengan domain Anda dan gunakan URL yang sama persis di `.env` serta Meta App.

Untuk membuat kunci enkripsi secara lokal di PowerShell, jalankan perintah berikut dan simpan hasilnya hanya di `.env`:

```powershell
$bytes = New-Object byte[] 32
$rng = [System.Security.Cryptography.RandomNumberGenerator]::Create()
$rng.GetBytes($bytes)
[Convert]::ToBase64String($bytes)
$rng.Dispose()
```

## Menyiapkan Meta App dan Akun Instagram

Integrasi ini menggunakan alur OAuth Meta untuk Instagram API dengan Facebook Login. Aplikasi hanya menemukan akun Instagram profesional yang terhubung ke Facebook Page.

### 1. Siapkan akun dan Facebook Page

Sebelum menghubungkan akun:

1. Ubah akun Instagram menjadi akun **Professional** (Business atau Creator).
2. Hubungkan akun Instagram tersebut ke sebuah **Facebook Page**.
3. Pastikan akun Facebook yang akan memberikan izin memiliki akses/tugas yang diperlukan pada Page tersebut.

### 2. Buat dan konfigurasi Meta App

1. Masuk atau daftar di [Meta for Developers](https://developers.facebook.com/) dan buka **My Apps**.
2. Buat aplikasi baru, lalu pilih use case/produk yang menyediakan **Facebook Login** untuk aplikasi web. Nama menu dapat berubah mengikuti dashboard Meta.
3. Dari dashboard aplikasi, catat **App ID** dan **App Secret**. Masukkan keduanya ke `META_APP_ID` dan `META_APP_SECRET` pada `.env`. Jangan membagikan App Secret.
4. Tambahkan/konfigurasikan produk **Facebook Login** untuk web. Pada pengaturan OAuth, aktifkan **Client OAuth Login** dan **Web OAuth Login** jika pilihan tersebut tersedia, lalu masukkan URL callback aplikasi pada **Valid OAuth Redirect URIs**:

   - Lokal: `http://localhost:8080/creative/social/meta/callback`
   - Server publik: `https://<domain-aplikasi>/creative/social/meta/callback`

5. Isi `META_REDIRECT_URI` di `.env` dengan URL callback yang sama persis. Untuk server publik, gunakan HTTPS.
6. Di dashboard Meta, lengkapi pengaturan dasar aplikasi dan domain sesuai alamat aplikasi Anda. Untuk mencoba dari komputer sendiri, jalankan aplikasi pada `localhost`; untuk penggunaan publik, siapkan domain HTTPS.

### 3. Izin yang diminta aplikasi

Saat login, aplikasi meminta izin berikut:

| Izin | Kegunaan |
|---|---|
| `pages_show_list` | Menemukan Facebook Page yang dapat diakses oleh pengguna. |
| `pages_read_engagement` | Izin Page yang juga diminta oleh alur OAuth aplikasi. |
| `instagram_basic` | Membaca informasi akun Instagram profesional yang ditemukan pada Page. |
| `instagram_content_publish` | Izin untuk endpoint publikasi Instagram yang dipanggil aplikasi. |

Daftar izin di atas adalah scope yang benar-benar diminta oleh alur OAuth aplikasi. Aktifkan izin yang diperlukan pada Meta App sesuai dashboard Meta. Dalam mode Development, hanya akun yang memiliki peran pada aplikasi (misalnya Admin, Developer, atau Tester) yang dapat menguji alur. Untuk mengizinkan pengguna di luar peran aplikasi, ikuti proses **App Review** dan minta access level yang sesuai dari Meta. Persetujuan dan persyaratan dapat berubah sesuai kebijakan Meta.

### 4. Hubungkan akun dari aplikasi

1. Jalankan aplikasi dan login sebagai **Tim Creative**.
2. Buka menu **Media Sosial** (`/creative/social`) dan pilih **Hubungkan akun Instagram**.
3. Login ke Facebook dengan akun yang memiliki akses ke Page, lalu setujui izin yang diminta.
4. Jika berhasil, akun Instagram profesional yang terhubung ke Page akan tampil di daftar akun.

Tombol **Hubungkan akun Instagram** hanya ditampilkan jika konfigurasi OAuth lolos pemeriksaan aplikasi. Pemeriksaan ini memerlukan App ID, App Secret, callback yang valid, versi Graph API dengan format yang dikenali, dan kunci enkripsi 32 byte. Karena kode menyediakan kunci bawaan, tetap isi `META_TOKEN_ENCRYPTION_KEY` dengan kunci sendiri sebelum menyimpan token sungguhan.

Jika koneksi gagal, pastikan App ID, App Secret, callback URL, izin Meta, serta akses akun Facebook ke Page sudah benar. Jika tidak ada akun Instagram profesional yang terhubung ke Page, aplikasi tidak akan menemukan akun untuk disimpan.

Untuk rincian resmi mengenai persyaratan akun dan API, lihat dokumentasi Meta tentang [Instagram API dengan Facebook Login](https://developers.facebook.com/documentation/instagram-platform/instagram-api-with-facebook-login/), [Facebook Login manual flow](https://developers.facebook.com/documentation/facebook-login/guides/advanced/manual-flow/), dan [izin API Meta](https://developers.facebook.com/documentation/development/permissions/).

Setelah aplikasi dikonfigurasi, lanjutkan ke [Panduan Tim Creative](creative-guide.md) atau [Panduan Creator](creator-guide.md) sesuai peran pengguna.
