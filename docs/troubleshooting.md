# Troubleshooting

Halaman ini membantu mencari penyebab masalah umum saat menjalankan dan menggunakan Platform Creator. Periksa juga pesan error di terminal tempat server dijalankan.

## Aplikasi dan Akun

| Gejala | Kemungkinan penyebab | Solusi |
|---|---|---|
| Server gagal berjalan dan muncul pesan MySQL belum aktif atau gagal terhubung. | MySQL tidak berjalan di `127.0.0.1:3306`, atau pengaturan MySQL lokal berbeda dari yang digunakan aplikasi. | Jalankan MySQL melalui XAMPP, Laragon, atau MySQL Server. Konfigurasi aplikasi saat ini memakai alamat `127.0.0.1:3306`, pengguna `root`, dan tanpa password. Jalankan ulang aplikasi setelah MySQL aktif. |
| Aplikasi tidak bisa dibuka di `localhost:8080`. | Server belum berjalan, port `8080` sedang dipakai, atau aplikasi dijalankan bukan dari folder utama proyek. | Jalankan `go run .` dari folder utama proyek dan periksa pesan di terminal. Pastikan port `8080` tersedia; mengisi variabel `PORT` saja tidak mengubah port aplikasi saat ini. |
| Saat membuka Dashboard Creator atau Tim Creative, aplikasi mengarahkan kembali ke Login. | Sesi login sudah habis atau akun tidak memiliki peran yang sesuai dengan halaman yang dibuka. | Login kembali dengan akun yang sesuai. Pendaftaran publik membuat akun Creator; halaman Tim Creative memerlukan akun dengan peran `creative`. |
| Pendaftaran Creator ditolak. | Password kurang dari 8 karakter atau alamat email sudah terdaftar. | Gunakan password minimal 8 karakter dan alamat email yang belum digunakan. |

## Campaign, Konten, dan Performa

| Gejala | Kemungkinan penyebab | Solusi |
|---|---|---|
| Partisipasi campaign atau pengiriman konten menampilkan error terkait `campaign_join`. | Tabel kompatibilitas `campaign_join` tidak dibuat otomatis saat aplikasi dimulai, tetapi beberapa alur masih menggunakannya. | Pastikan database memiliki tabel `campaign_join` dengan kolom yang digunakan aplikasi: `id_join`, `id_campaign`, `id_user`, `status`, dan `joined_at`. Periksa log terminal dan siapkan tabel tersebut pada database yang benar. |
| Statistik konten tidak muncul, gagal diperbarui, atau berbeda dari angka di platform. | Instagram dan TikTok membatasi pembacaan data dari tautan publik. Pembacaan TikTok juga bergantung pada layanan pihak ketiga. Dalam kondisi tertentu, aplikasi dapat menampilkan angka perkiraan. | Pastikan tautan konten benar dan dapat dibuka. Jika angka tidak tersedia atau tidak sesuai, masukkan statistik aktual melalui fitur input manual. Jangan anggap angka perkiraan sebagai statistik aktual. |

## Hubungan Meta dan Publikasi Instagram

| Gejala | Kemungkinan penyebab | Solusi |
|---|---|---|
| Tombol hubungkan Instagram tidak tersedia atau proses OAuth gagal. | Konfigurasi Meta belum lengkap, URL callback berbeda, izin belum tersedia, atau akun Instagram belum memenuhi syarat. | Periksa `META_APP_ID`, `META_APP_SECRET`, `META_REDIRECT_URI`, `META_GRAPH_API_VERSION`, dan `META_TOKEN_ENCRYPTION_KEY` di `.env`. URL callback harus sama persis dengan yang didaftarkan di Meta. Gunakan akun Instagram Professional yang terhubung ke Facebook Page dan pastikan aplikasi Meta memiliki izin yang dibutuhkan. Setelah mengubah `.env`, jalankan ulang server. |
| Publikasi Instagram gagal karena URL media tidak dapat diakses. | Meta tidak dapat mengambil file media dari alamat lokal seperti `localhost`, atau URL media bukan HTTPS publik. | Gunakan URL media HTTPS yang dapat diakses dari internet. Untuk unggahan lokal, atur `PUBLIC_APP_URL` ke alamat HTTPS publik aplikasi, lalu jalankan ulang server. |
| Token Meta tidak dapat dibaca setelah konfigurasi diubah. | `META_TOKEN_ENCRYPTION_KEY` berbeda dari kunci yang dipakai saat token disimpan. | Kembalikan kunci lama yang sama. Jika kunci lama tidak tersedia, hubungkan ulang akun Meta agar token tersimpan menggunakan kunci baru. Simpan kunci tersebut dengan aman dan jangan menggantinya setelah akun dihubungkan. |
| Jadwal publikasi terlihat berhasil, tetapi konten tidak muncul di Instagram. | Akun yang dipilih adalah akun manual/demo. Akun ini hanya menyimulasikan publikasi di aplikasi. | Untuk publikasi sungguhan, hubungkan akun Instagram melalui OAuth Meta. Akun demo hanya mengubah status jadwal dan membuat ID simulasi; konten tidak diunggah ke Instagram. |
