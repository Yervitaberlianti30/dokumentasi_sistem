# Daftar Rute

Daftar ini adalah bagian URL dinamis. Akses **Umum** berarti route tidak memakai middleware autentikasi pada pendaftaran route; route tersebut tetap dapat melakukan pemeriksaan atau validasi di dalam handler.

## Route Umum

| Method | URL | Akses | Fungsi |
|---|---|---|---|
| `GET` | `/` | Umum | Menampilkan halaman beranda. |
| `GET` | `/login` | Umum | Menampilkan formulir login. |
| `POST` | `/login` | Umum | Memproses login. |
| `GET` | `/register` | Umum | Menampilkan formulir pendaftaran Creator. |
| `POST` | `/register` | Umum | Mendaftarkan akun Creator. |
| `GET`, `HEAD` | `/static/*filepath` | Umum | Menyajikan file statis dari `frontend/static`. |
| `POST` | `/api/tiktok/validate` | Umum | Memvalidasi tautan TikTok. |
| `POST` | `/api/instagram/validate` | Umum | Memvalidasi tautan Instagram. |
| `POST` | `/api/social/stats` | Umum | Mencoba membaca statistik dari tautan konten. |
| `POST` | `/api/parse-stats` | Umum | Route alternatif untuk membaca statistik dari tautan konten. |
| `GET` | `/logout` | Umum | Memproses logout dan mengakhiri sesi jika ada. |

## Route Tim Creative

Semua route pada bagian ini berada di grup `/creative` dan memerlukan sesi login dengan peran `creative`.

| Method | URL | Akses | Fungsi |
|---|---|---|---|
| `GET` | `/creative/dashboard` | Tim Creative | Menampilkan dashboard Tim Creative. |
| `GET` | `/creative/social` | Tim Creative | Menampilkan halaman akun dan antrean publikasi media sosial. |
| `POST` | `/creative/social` | Tim Creative | Membuat publikasi langsung atau menyimpan jadwal konten. |
| `POST` | `/creative/social/:id/cancel` | Tim Creative | Membatalkan item publikasi terjadwal. |
| `POST` | `/creative/social/:id/retry` | Tim Creative | Mencoba kembali publikasi yang gagal. |
| `POST` | `/creative/social/:id/delete` | Tim Creative | Menghapus item publikasi. |
| `GET` | `/creative/social/:id/delete` | Tim Creative | Menjalankan handler penghapusan item publikasi. |
| `GET` | `/creative/social/meta/connect` | Tim Creative | Memulai proses OAuth Meta untuk menghubungkan akun. |
| `GET` | `/creative/social/meta/callback` | Tim Creative | Menangani callback OAuth Meta. |
| `POST` | `/creative/social/accounts/manual` | Tim Creative | Menambahkan koneksi akun secara manual/demo. |
| `POST` | `/creative/social/accounts/:id/disconnect` | Tim Creative | Memutuskan koneksi akun media sosial. |
| `GET` | `/creative/tren` | Tim Creative | Mengarahkan pengguna ke dashboard. |
| `GET` | `/creative/tren-media-sosial` | Tim Creative | Mengarahkan pengguna ke dashboard. |
| `GET` | `/creative/campaign` | Tim Creative | Menampilkan daftar campaign. |
| `GET` | `/creative/campaign/create` | Tim Creative | Menampilkan formulir pembuatan campaign. |
| `POST` | `/creative/campaign/create` | Tim Creative | Membuat campaign. |
| `POST` | `/creative/campaign/status/:id` | Tim Creative | Memperbarui status campaign. |
| `GET` | `/creative/campaign/status/:id` | Tim Creative | Menjalankan handler pembaruan status campaign. |
| `GET` | `/creative/campaign/status/:id/:status` | Tim Creative | Memperbarui status campaign sesuai nilai pada URL. |
| `POST` | `/creative/campaign/delete/:id` | Tim Creative | Menghapus campaign. |
| `GET` | `/creative/campaign/delete/:id` | Tim Creative | Menjalankan handler penghapusan campaign. |
| `GET` | `/creative/submissions` | Tim Creative | Menampilkan daftar submission Creator. |
| `POST` | `/creative/submissions/status/:id` | Tim Creative | Memperbarui status verifikasi submission. |
| `GET` | `/creative/submissions/status/:id` | Tim Creative | Menjalankan handler pembaruan status verifikasi. |
| `GET` | `/creative/performa` | Tim Creative | Menampilkan data performa konten. |
| `POST` | `/creative/performa/update/:id` | Tim Creative | Memperbarui data performa submission. |
| `POST` | `/creative/performa/sync/:id` | Tim Creative | Meminta sinkronisasi metrik submission. |
| `GET` | `/creative/rekap` | Tim Creative | Menampilkan rekap campaign dan performa. |

## Route Creator

Semua route pada bagian ini berada di grup `/creator` dan memerlukan sesi login dengan peran `creator`.

| Method | URL | Akses | Fungsi |
|---|---|---|---|
| `GET` | `/creator/dashboard` | Creator | Menampilkan dashboard Creator. |
| `GET` | `/creator/campaign` | Creator | Menampilkan campaign yang tersedia. |
| `GET` | `/creator/campaign/detail/:id` | Creator | Menampilkan detail campaign. |
| `POST` | `/creator/campaign/ikuti/:id` | Creator | Mengikuti campaign. |
| `GET` | `/creator/campaign/ikuti/:id` | Creator | Menjalankan handler untuk mengikuti campaign. |
| `POST` | `/creator/campaign/batal/:id` | Creator | Membatalkan keikutsertaan pada campaign. |
| `GET` | `/creator/campaign/batal/:id` | Creator | Menjalankan handler pembatalan keikutsertaan. |
| `GET` | `/creator/konten` | Creator | Menampilkan konten/submission milik Creator. |
| `POST` | `/creator/konten/delete/:id` | Creator | Menghapus submission. |
| `GET` | `/creator/konten/delete/:id` | Creator | Menjalankan handler penghapusan submission. |
| `GET` | `/creator/kirim/konten` | Creator | Menampilkan formulir pengiriman tautan konten. |
| `POST` | `/creator/kirim/konten` | Creator | Mengirim tautan konten ke campaign. |
| `GET` | `/creator/performa` | Creator | Menampilkan performa konten Creator. |
| `POST` | `/creator/performa/update/:id` | Creator | Memperbarui data performa submission. |
| `POST` | `/creator/performa/sync/:id` | Creator | Meminta sinkronisasi metrik submission. |

## Catatan

- Beberapa aksi perubahan data juga didaftarkan menggunakan `GET`—misalnya route status, ikuti/batal ikuti, dan hapus. Daftar ini mencatat route sesuai pendaftaran di kode, bukan menyatakan bahwa penggunaan `GET` untuk mengubah data adalah pola yang disarankan.
- Route API validasi tautan dan pembacaan statistik tidak berada di grup autentikasi Tim Creative atau Creator.
- Route Meta callback termasuk grup Tim Creative, sehingga middleware peran Creative tetap berlaku saat callback diterima.

## Langkah Selanjutnya

Lanjutkan ke [Troubleshooting](troubleshooting.md) untuk melihat masalah umum, penyebab, dan solusinya.
