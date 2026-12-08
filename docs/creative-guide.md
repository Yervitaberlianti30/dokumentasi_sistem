# Panduan Pengguna Tim Creative

Panduan ini menjelaskan penggunaan fitur Tim Creative setelah berhasil login. Masuk melalui halaman `/login` dengan akun ber-role **creative**. Menu Tim Creative tersedia di sisi kiri Dashboard.

---

## 1. Mengelola Campaign

### Membuat campaign

1. Buka menu **Campaign**, lalu pilih **Buat Campaign**.
![alt text](<WhatsApp Image 2026-12-08 at 08.53.49.jpeg>)
2. Isi buku, judul campaign, tanggal mulai dan selesai, brief, serta ketentuan.
![alt text](<WhatsApp Image 2026-12-08 at 10.22.35.jpeg>)
**Keterangan anotasi:** 1) Pilih Buku; 2) Isi Judul Campaign; 3) Pilih Tanggal; 4) Isi Brief; 5) Isi Ketentuan.
3. Isi **Reward** jika ada; kolom ini opsional.
4. Centang **Publikasikan Campaign** agar campaign dibuat dengan status `aktif`. Jika tidak dicentang, campaign disimpan sebagai `draft`.
5. Pilih **Publikasikan** untuk menyimpan. Tanggal selesai tidak boleh lebih awal daripada tanggal mulai.

Pilihan buku yang tersedia pada formulir adalah **Persiapan UKOM Profesi Ners Jilid 1** dan **Jilid 2**. Campaign berstatus aktif ditampilkan kepada Creator; status draft belum dipublikasikan.

### Mengubah status atau menghapus campaign

- Tab **Semua**, **Aktif**, dan **Selesai** menyaring daftar campaign. Gunakan **Semua** untuk melihat campaign.
![alt text](image-13.png)
- Ubah status melalui pilihan pada kolom **Status**: `aktif`, `selesai`, atau `draft`.
![alt text](image-14.png)
- Untuk menghapus, buka menu titik tiga pada baris campaign, pilih **Hapus**, lalu konfirmasi. Hapus hanya jika campaign memang tidak diperlukan lagi.
![alt text](<WhatsApp Image 2026-12-08 at 08.59.05.jpeg>)

Daftar campaign juga menampilkan buku, periode, jumlah Creator yang bergabung, dan jumlah submissions.

---

## 2. Memeriksa Submissions

1. Buka menu **Submissions**.
2. Gunakan tab **Menunggu**, **Disetujui**, atau **Ditolak**. Jumlah pada setiap tab menunjukkan jumlah submission per status.
3. Jika perlu, pilih campaign pada filter **Semua Campaign**.
4. Buka tautan di kolom **Konten** untuk meninjau konten Creator.
5. Pilih tombol centang untuk **menyetujui** atau tombol silang untuk **menolak**.

Submission yang disetujui akan memicu upaya sinkronisasi metrik. Status dan waktu verifikasi disimpan oleh sistem. Untuk memeriksa kembali konten, gunakan tautan yang ditampilkan pada baris submission.

![Tampilan halaman Submissions Tim Creative](<WhatsApp Image 2026-12-08 at 09.26.01.jpeg>)

**Keterangan anotasi:** 1) filter status submission; 2) buka tautan konten untuk memeriksa kiriman; 3) setujui atau tolak kiriman.

---

## 3. Media Sosial dan Jadwal Publikasi

Menu **Media Sosial** memiliki dua cara menambahkan akun:

- **Masukkan Akun**: memasukkan nama akun TikTok atau Instagram untuk keperluan demo. Jika dibuat melalui formulir ini, sistem tidak login ke platform dan publikasi hanya disimulasikan di aplikasi—bukan dikirim ke TikTok atau Instagram.
- **Hubungkan akun Instagram**: memulai OAuth Meta untuk akun Instagram profesional yang terhubung ke Facebook Page. Ini adalah jalur untuk mengirim publikasi sungguhan melalui Meta. Persiapan Meta App ada di halaman [Konfigurasi](configuration.md).

Integrasi API langsung yang tersedia di sistem adalah Instagram melalui Meta. Pilihan TikTok pada formulir konten tidak berarti aplikasi terhubung ke API TikTok; jangan menganggap postingan demo TikTok telah diterbitkan ke TikTok.

### Membuat jadwal atau publikasi

1. Pilih akun.
2. Pilih jenis konten: Instagram Feed atau Story. Formulir juga menampilkan pilihan TikTok, dengan batasan demo/API seperti dijelaskan di atas.
3. Unggah file foto atau video. Format yang diterima sistem: JPG/JPEG, PNG, WEBP, MP4, MOV, dan WEBM.
4. Isi caption untuk konten feed bila diperlukan. Caption dibatasi maksimal 2.200 karakter; caption Story dikosongkan oleh sistem.
5. Pilih **Jadwalkan Otomatis** dan isi tanggal serta waktu di masa depan, atau pilih **Publikasikan Sekarang**.
6. Tekan tombol jadwal/publikasi dan lihat hasilnya di bagian **Antrian publikasi**.
![alt text](<WhatsApp Image 2026-12-08 at 09.14.55.jpeg>)

**Keterangan anotasi:** 1) pilih akun media sosial; 2) pilih jenis konten; 3) unggah file foto atau video; 4) isi caption; 5) pilih jadwal publikasi dan tentukan tanggal serta waktu; 6) tekan tombol untuk menjadwalkan atau mempublikasikan konten.

Untuk akun Instagram OAuth, media harus dapat diakses Meta melalui URL HTTPS publik. Unggahan dari komputer lokal memerlukan `PUBLIC_APP_URL` (atau `APP_URL`) yang mengarah ke aplikasi melalui HTTPS; lihat [Konfigurasi](configuration.md). Akun demo tidak mengirim media ke platform eksternal.

### Mengelola antrian

Antrian menampilkan hingga 50 jadwal terbaru untuk akun yang sedang dipilih. Status yang dapat terlihat antara lain **Terjadwal**, **Mengunggah**, **Terpublikasi**, **Gagal**, dan **Dibatalkan**.

- **Batalkan jadwal** tersedia untuk konten yang masih terjadwal.
- **Coba Publikasi Ulang** tersedia untuk konten yang gagal.
- **Hapus** menghapus item dari antrian. Saat dialog konfirmasi browser muncul, pilih **OK** untuk menghapus atau **Cancel** untuk membatalkan penghapusan.
- **Putuskan** pada daftar akun akan memutus akun; jadwal yang belum diproses juga dibatalkan.

![Tampilan Media Sosial dan antrian publikasi](<WhatsApp Image 2026-12-08 at 09.35.08.jpeg>)

**Keterangan anotasi:** 1) pilih akun media sosial; 2) isi jenis konten dan media pada formulir jadwal; 3) gunakan aksi pada item di antrian, termasuk **Batalkan jadwal** atau **Hapus**.

Worker aplikasi memeriksa jadwal yang jatuh tempo secara berkala. Waktu pada formulir mengikuti waktu perangkat Anda. Untuk akun OAuth, hasil publikasi tetap bergantung pada izin, token, batasan akun, serta ketersediaan layanan Meta.

---

## 4. Melihat Performa

Menu **Performa** menampilkan submission yang berstatus **Disetujui**, beserta Views, Likes, Komentar, dan Shares. Kartu ringkasan menghitung total metrik dari konten yang tampil.

1. Gunakan filter campaign untuk menyaring daftar dan ringkasan berdasarkan campaign.
2. **Analisis** membuka ringkasan metrik dan analisis yang disediakan antarmuka.
3. **Sync** mencoba mengambil metrik dari tautan konten.
4. **Input** membuka formulir untuk memasukkan Views, Likes, Komentar, dan Shares secara manual, lalu pilih **Simpan Stats**.
![alt text](<WhatsApp Image 2026-12-08 at 09.21.25.jpeg>)

**Keterangan anotasi:** 1) filter campaign; 2) buka analisis performa; 3) sinkronkan metrik dari tautan konten; 4) masukkan metrik secara manual.

Sinkronisasi bergantung pada apakah sumber dapat diakses dan menyediakan data. Jika pengambilan gagal dan belum ada metrik, sistem dapat mengisi angka awal perkiraan; jangan anggap angka tersebut sebagai statistik aktual. Periksa sumbernya dan gunakan **Input** untuk memasukkan angka yang sudah diverifikasi. Sinkronisasi berikutnya dapat memperbarui angka bila data berhasil dibaca dari sumber.

---

## 5. Membaca Rekap Campaign

Menu **Rekap** menampilkan kartu ringkasan untuk total campaign, total Creator terdaftar, total konten, konten disetujui, dan total Views. Tabel per campaign mencakup periode, Creator yang mengirim submission, jumlah konten dikirim/disetujui, Views, Likes, Komentar, dan Shares.
![alt text](image-15.png)

---

## 6. Melihat Tren Media Sosial

Referensi tren media sosial berada di halaman **Beranda** platform, bukan di menu dashboard Tim Creative. Bagian ini menampilkan hingga tiga referensi tren TikTok dan Instagram yang dapat digunakan untuk mencari ide campaign dan konten promosi.

1. Buka halaman **Beranda** platform.
2. Pilih **Tren Medsos** di navigasi bagian atas, atau gulir ke bagian **Crawling Data Tren Media Sosial**.
3. Baca kartu tren: platform, topik, hashtag, deskripsi, dan waktu data ditampilkan.
4. Pilih **Lihat Tren** pada kartu untuk membuka tautan sumber terkait.
![alt text](<WhatsApp Image 2026-12-08 at 09.49.19.jpeg>)

Daftar topik berasal dari data tren yang disediakan aplikasi. Sistem mencoba memperbarui informasi dari tautan sumber, sehingga tampilan ini merupakan referensi ide dan bukan hasil pencarian tren real-time di seluruh platform.

---

## Keluar dari Akun

Pilih **Logout** di menu samping untuk mengakhiri sesi Tim Creative.

Untuk alur pengguna Creator, lihat [Panduan Pengguna Creator](creator-guide.md).
