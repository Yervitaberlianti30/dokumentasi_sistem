# Platform Creator

**Platform Creator** adalah sistem informasi berbasis web untuk menghubungkan **Tim Creative** dan **Creator** dalam mengelola campaign promosi buku—khususnya buku **Persiapan UKOM Profesi Ners Jilid 1 & 2**—secara terstruktur, terukur, dan transparan.

---

## Tujuan Sistem
Platform Creator bertujuan memusatkan pengelolaan campaign promosi buku UKOM, mulai dari pembuatan campaign dan partisipasi Creator hingga verifikasi konten serta pemantauan performa dan rekap campaign.

## Pengguna Sistem
- **Tim Creative** — membuat dan mengelola campaign, meninjau kiriman konten, memverifikasi submission, serta memantau performa dan rekap.
- **Creator** — mendaftar, mengikuti campaign aktif, mengirimkan tautan konten, serta melihat status verifikasi dan performa kontennya.

---

## Nilai Jual Utama

1. **Pengelolaan Campaign dan Partisipasi Creator**  
   Tim Creative menyiapkan brief, ketentuan, periode, reward, dan status campaign. Creator dapat mengikuti campaign aktif dan mengirimkan tautan kontennya melalui platform.
2. **Verifikasi Konten Terpusat**  
   Kiriman Creator tercatat sebagai submission dengan status verifikasi, sehingga Tim Creative dapat meninjau dan menyetujui atau menolak konten.
3. **Pemantauan Performa dan Rekap Campaign**  
   Performa konten yang disetujui ditampilkan dalam metrik views, likes, komentar, dan shares. Metrik dapat disinkronkan dari tautan yang didukung atau diperbarui secara manual; hasil sinkronisasi bergantung pada ketersediaan data dari platform sumber. Rekap merangkum partisipasi, kiriman, persetujuan, dan metrik campaign.
4. **Referensi Tren untuk Ide Konten**  
   Beranda menampilkan referensi tren TikTok dan Instagram dari berkas data tren aplikasi. Sistem mencoba memperbarui informasi metrik dari URL sumber; ini bukan layanan pencarian tren real-time.
5. **Penjadwalan Publikasi Instagram**  
   Tim Creative dapat menghubungkan akun Instagram profesional melalui OAuth Meta yang telah dikonfigurasi, lalu mengunggah media untuk dijadwalkan atau dipublikasikan melalui Meta Graph API.
6. **Ringan dan Cepat Dijalankan**  
   Dibangun menggunakan **Go (Gin + GORM)** dan **MySQL** dengan antarmuka HTML/CSS/JavaScript tanpa ketergantungan build frontend yang rumit.

---

## Alur Singkat Platform

```mermaid
flowchart LR
    A[Tim Creative] -->|Buat Campaign| B[Campaign Aktif]
    B -->|Ikuti Campaign| C[Creator]
    C -->|Kirim Link TikTok / Instagram| D[Submission Menunggu]
    D -->|Verifikasi Disetujui| E[Performa & Rekap Campaign]
    A -->|Jadwalkan Konten| F[Publikasi Media Sosial]
```

---

## Fitur Utama

### 1. Halaman Beranda
Halaman publik utama (`/`) memperkenalkan alur kerja platform, menampilkan daftar campaign aktif, dan menyediakan hingga tiga referensi tren TikTok dan Instagram dari berkas `social_trends.json`. Sistem mencoba mengambil informasi tambahan dari URL sumber, tetapi daftar topiknya berasal dari data yang disediakan aplikasi dan bukan hasil crawling pencarian real-time.
#### Halaman Publik Awal
![alt text](image-10.png)
#### Alur Kerja
![alt text](image-8.png)
#### Daftar Campaign Aktif
![alt text](image-9.png)



### 2. Manajemen Campaign (Tim Creative)
Tim Creative dapat membuat campaign baru untuk buku tertentu (misalnya *Persiapan UKOM Profesi Ners Jilid 1* dan *Jilid 2*), menentukan periode mulai dan selesai, brief, ketentuan, nominal reward, serta mengubah status campaign (`Aktif`, `Selesai`, atau `Draft`).

![alt text](image.png)

### 3. Eksplorasi Campaign & Pengiriman Konten (Creator)
Creator dapat melihat detail brief, ketentuan, periode, dan reward campaign yang tersedia, mengikuti campaign, lalu mengirimkan tautan konten yang sudah dipublikasikan. Kiriman tersimpan sebagai submission dan menunggu verifikasi Tim Creative. Sistem menyediakan pembacaan tautan dan metrik untuk platform yang didukung; hasilnya bergantung pada aksesibilitas konten dan layanan sumber.
#### Melihat Daftar Campaign
![alt text](image-6.png)
#### Mengirimkan Link Konten
![alt text](image-7.png)


### 4. Verifikasi Submissions
Seluruh konten yang dikirim Creator masuk ke daftar **Submissions** Tim Creative dengan status awal `Menunggu`. Tim Creative dapat meninjau tautan konten dan memilih **Setujui** atau **Tolak**.

![alt text](image-11.png)

### 5. Monitoring Performa & Rekap Campaign
Konten yang sudah disetujui tampil di halaman **Performa** untuk Creator maupun Tim Creative. Pengguna dapat melihat metrik, menyinkronkan ulang data (`Sync`) bila tersedia dari tautan sumber, dan memperbarui angka secara manual. Tim Creative juga memiliki halaman **Rekap Campaign** yang merangkum jumlah Creator, konten terkirim, konten disetujui, dan metrik per campaign.
#### Performa Konten
![alt text](image-3.png)
#### Rekap Konten
![alt text](image-2.png)

### 6. Media Sosial & Jadwal Publikasi
Tim Creative dapat menghubungkan akun Instagram profesional melalui OAuth Meta, mengunggah foto atau video, menulis caption, lalu menjadwalkan publikasi atau memilih *publish now*. Fitur publikasi melalui Meta memerlukan konfigurasi integrasi server dan media yang dapat diakses melalui URL HTTPS publik.
#### Menghubungkan Akun
![alt text](image-4.png)
#### Menjadwalkan Konten
![alt text](image-1.png)

---

## Langkah Selanjutnya

Untuk mulai memasang dan menjalankan aplikasi di komputer lokal Anda, silakan lanjut ke halaman [Instalasi](installation.md).
