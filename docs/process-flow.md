# Alur Proses

Diagram berikut mengikuti route dan proses yang ada di kode aplikasi. Garis pada diagram menunjukkan urutan komunikasi, bukan foreign key di database.

## A. Kirim Konten, Verifikasi, dan Sinkronisasi Performa

```mermaid
sequenceDiagram
    actor Creator
    actor Creative as Tim Creative
    participant Go as Server Go
    participant DB as MySQL
    participant Metrics as Layanan pembaca metrik
    participant Platform as Instagram atau TikTok
    participant Worker as Sinkronisasi berkala

    Creator->>Go: POST /creator/kirim/konten (campaign, platform, link)
    Go->>DB: Cari atau coba buat campaign_join
    Go->>DB: Simpan submission dengan status menunggu
    alt Creator menyertakan angka performa
        Go->>DB: Simpan angka yang dikirim ke tabel performa
    else Angka performa tidak disertakan
        Go->>Metrics: Baca metrik dari link konten
        Metrics->>Platform: Coba ambil data konten
        alt Data berhasil dibaca
            Platform-->>Metrics: Metrik yang tersedia
            Metrics->>DB: Buat atau perbarui performa
        else Data live gagal dibaca
            Metrics->>DB: Simpan angka awal perkiraan jika belum ada data
        end
    end
    Go-->>Creator: Submission diterima dan menunggu verifikasi

    Creative->>Go: POST /creative/submissions/status/:id
    Go->>DB: Perbarui status, verified_by, dan verified_at
    alt Status disetujui
        Go->>Metrics: Sinkronkan metrik dari link submission
        Metrics->>Platform: Coba baca metrik terbaru
        alt Data berhasil dibaca
            Platform-->>Metrics: Metrik yang tersedia
            Metrics->>DB: Buat atau perbarui performa
        else Data live gagal dibaca
            Metrics->>DB: Pertahankan data lama, atau simpan angka perkiraan jika belum ada
        end
    else Status selain disetujui
        Note over Go,DB: Tidak ada sinkronisasi langsung dari proses verifikasi ini
    end

    loop Saat aplikasi mulai dan setiap 5 menit
        Worker->>DB: Ambil semua submission
        Worker->>Metrics: Coba sinkronkan metrik setiap submission
        Metrics->>Platform: Baca data dari link
        Metrics->>DB: Simpan hasil, atau gunakan aturan fallback
    end
```

**Keterangan:** Saat Creator mengirim konten, angka performa yang diisi pengguna langsung disimpan. Jika tidak diisi, aplikasi mencoba membaca metrik dari link. Pembacaan Instagram atau TikTok dapat gagal; dalam kondisi tertentu aplikasi menyimpan angka awal perkiraan atau menghitung sebagian angka, sehingga hasilnya belum tentu statistik aktual. Setelah Tim Creative menyetujui submission, aplikasi mencoba sinkronisasi lagi. Proses berkala berjalan saat aplikasi mulai dan kemudian setiap 5 menit, serta mencoba menyinkronkan semua submission, termasuk yang belum disetujui.

Handler pengiriman juga mencari atau mencoba membuat `campaign_join`. Tabel tersebut tidak dibuat oleh migrasi startup; jika tabel tidak tersedia, kode mencatat kegagalan operasi itu tetapi tetap melanjutkan penyimpanan submission.

## B. Membuat Jadwal dan Publikasi Otomatis ke Instagram

```mermaid
sequenceDiagram
    actor Creative as Tim Creative
    participant Go as Server Go
    participant DB as MySQL
    participant Worker as Worker publikasi
    participant Meta as Meta Graph API
    participant Instagram

    Creative->>Go: POST /creative/social (akun, media, caption, waktu)
    Go->>DB: Pastikan akun terhubung milik pengguna
    Go->>Go: Validasi media dan waktu publikasi
    Go->>DB: Simpan social_posts dengan status scheduled
    Go-->>Creative: Jadwal berhasil disimpan

    loop Saat aplikasi berjalan: pemeriksaan awal dan setiap 1 menit
        Worker->>DB: Ambil hingga 10 post yang waktunya tiba
        DB-->>Worker: Post berstatus scheduled
        Worker->>DB: Ubah status menjadi publishing
        Worker->>DB: Periksa akun dan ambil token tersimpan
        alt Akun langsung/demo
            Worker->>DB: Tandai published dengan ID simulasi
            Note over Worker,DB: Tidak ada publikasi nyata ke Instagram
        else Akun Meta OAuth
            Worker->>Meta: Buat media container dari URL HTTPS publik
            Meta-->>Worker: ID container
            loop Sampai pemrosesan media selesai atau gagal
                Worker->>Meta: Periksa status container
                Meta-->>Worker: Status pemrosesan
            end
            alt Container selesai
                Worker->>Meta: Panggil media_publish
                Meta->>Instagram: Terbitkan media
                Instagram-->>Meta: Hasil publikasi
                Meta-->>Worker: ID media Instagram
                Worker->>DB: Tandai published, simpan ID dan waktu publikasi
            else Akun, token, URL, API, atau pemrosesan bermasalah
                Worker->>DB: Tandai failed dan simpan last_error
            end
        end
    end
```

**Keterangan:** Aplikasi menyimpan jadwal di `social_posts`. Worker (proses otomatis) memeriksa jadwal saat aplikasi mulai. Setiap pemeriksaan memproses maksimal 10 jadwal yang waktunya sudah tiba. Agar konten benar-benar terbit di Instagram, akun harus terhubung melalui Meta dan file media harus memiliki URL HTTPS publik yang dapat diakses Meta. Jika menggunakan akun demo, konten tidak diunggah ke Instagram; aplikasi hanya menandai jadwal sebagai terbit dan membuat ID simulasi.

## Langkah Selanjutnya

Lanjutkan ke [Daftar Rute](routes.md) untuk melihat URL yang tersedia dan fungsi masing-masing.