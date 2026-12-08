# Arsitektur Sistem

Dokumen ini menggambarkan arsitektur berdasarkan implementasi Platform Creator saat ini.

## Diagram Komponen

```mermaid
flowchart LR
    Browser["Browser<br/>HTML, form, dan JavaScript"]

    subgraph App["Aplikasi Go"]
        Gin["Gin Router dan Middleware"]
        Controllers["Controllers<br/>handler HTTP"]
        Services["Services<br/>logika bisnis dan integrasi"]
        Templates["Template HTML<br/>frontend/*.html"]
        Static["File statis dan unggahan<br/>frontend/static"]
        TrendData["Data tren<br/>backend/data/social_trends.json"]
        Workers["Background workers<br/>sinkronisasi metrik dan publikasi"]
    end

    MySQL[("MySQL<br/>platform_creator")]
    Meta["Meta OAuth dan Graph API"]
    Instagram["Instagram<br/>tautan konten publik"]
    TikTok["TikTok<br/>tautan konten publik"]
    TikWM["TikWM<br/>layanan pembaca metrik TikTok"]

    Browser <-->|"HTTP: halaman, form, dan endpoint"| Gin
    Gin --> Controllers
    Controllers --> Services
    Controllers -->|"render halaman"| Templates
    Templates -->|"HTML"| Browser
    Gin -->|"serve /static"| Static
    Static -->|"CSS, gambar, dan media"| Browser

    Services <-->|"GORM: baca dan tulis"| MySQL
    Workers --> Services
    Services -->|"baca JSON, maksimal 3 tren"| TrendData
    Gin -->|"302 redirect ke Meta"| Browser
    Browser -->|"permintaan otorisasi OAuth"| Meta
    Meta -->|"redirect berisi code/state"| Browser
    Browser -->|"GET callback OAuth"| Gin
    Services -->|"tukar code dan panggil Graph API"| Meta
    Services <-->|"HTTP: halaman publik dan URL sumber"| Instagram
    Services <-->|"HTTP: URL sumber tren"| TikTok
    Services -->|"permintaan pembacaan metrik"| TikWM
    TikWM <-->|"membaca data konten"| TikTok
```

## Alur dan Batas Integrasi

- **Browser ke Go:** Gin menyajikan halaman HTML dari `frontend/*.html`, file di `/static`, serta menerima permintaan form dan endpoint. Middleware memeriksa sesi dan role untuk route Tim Creative atau Creator.
- **Go ke MySQL:** Controller dan service membaca atau menyimpan data melalui GORM. Kode saat ini menggunakan MySQL di `127.0.0.1:3306` dan database `platform_creator`; tabel model dimigrasikan saat aplikasi dimulai.
- **OAuth dan publikasi Instagram melalui Meta:** route Go memulai OAuth, lalu browser diarahkan ke Meta. Meta mengarahkan browser kembali ke route callback Go dengan kode otorisasi; server menukarkan kode tersebut, menyimpan token terenkripsi, dan menggunakan Meta Graph API untuk memublikasikan media Instagram. Meta harus dapat mengakses URL media melalui HTTPS publik.
- **Instagram/TikTok untuk metrik bukan API resmi:** kode mencoba membaca metrik dari halaman sumber publik Instagram atau melalui layanan pihak ketiga TikWM untuk TikTok. Jika pembacaan gagal dan tidak ada metrik, service dapat menghasilkan angka awal; angka tersebut bukan statistik aktual dari platform.
- **TikTok bukan integrasi publikasi resmi:** aplikasi memvalidasi format tautan TikTok dan mencoba membaca metrik melalui layanan TikWM. Akun manual dan publikasi yang disimulasikan tidak mengirim konten ke TikTok.
- **Tren di Beranda:** daftar topik dibaca dari `backend/data/social_trends.json` (dengan `data/social_trends.json` sebagai lokasi alternatif). Server mencoba mengambil informasi dari URL sumber dan menampilkan hingga tiga item; ini bukan pencarian tren real-time di seluruh platform.
- **Background workers:** `main.go` memulai sinkronisasi metrik berkala dan worker publikasi terjadwal. Worker publikasi memeriksa jadwal yang jatuh tempo dan memperbarui status item di MySQL.
- **Penyimpanan media:** file unggahan disimpan di `frontend/static/uploads/social` dan dilayani sebagai file statis. Untuk publikasi Meta, file lokal perlu dapat diakses melalui URL HTTPS publik.

## Isi Folder dan File Kode

| Lokasi | Isi dan tanggung jawab |
|---|---|
| `main.go` | Entry point: memuat konfigurasi environment, membuka database, menjalankan background workers, menyiapkan route, lalu menjalankan server di port 8080. |
| `backend/config/` | Pembacaan `.env`, koneksi MySQL, migrasi model, dan data awal buku serta akun. |
| `backend/routes/` | Pemetaan URL dan metode HTTP ke controller, middleware autentikasi/role, serta konfigurasi template dan file statis. |
| `backend/controllers/` | Handler request: autentikasi, campaign, submission, performa, media sosial, dan halaman Beranda. Controller menghubungkan request dengan service/model dan memilih respons atau template. |
| `backend/services/` | Logika aplikasi dan integrasi: campaign, autentikasi, pembacaan metrik, validasi tautan Instagram/TikTok, tren, OAuth Meta, publikasi Meta, serta worker berkala. |
| `backend/models/` | Struct dan pemetaan GORM untuk user, sesi, buku, campaign, partisipasi, submission, performa, akun Meta, dan jadwal publikasi. |
| `backend/data/` | Data JSON tren media sosial yang dibaca service tren untuk ditampilkan di Beranda. |
| `frontend/` | Template HTML untuk Beranda, login/daftar, halaman Tim Creative, dan halaman Creator. Gin memuat template dari folder ini. |
| `frontend/static/css/` | Stylesheet halaman publik, Tim Creative, dan Creator. |
| `frontend/static/images/` | Gambar antarmuka yang digunakan aplikasi. |
| `frontend/static/uploads/social/` | File media yang diunggah untuk konten media sosial; tersimpan di filesystem server, bukan di MySQL. |
| `data/` | Salinan alternatif `social_trends.json`; service mencari file di `backend/data/` terlebih dahulu, lalu lokasi ini. |
| `docs/` | Sumber dokumentasi Markdown, gambar panduan, dan konfigurasi MkDocs berada di root pada `mkdocs.yml`. |
| `site/` | Hasil statis build MkDocs, bukan source aplikasi. Folder ini dapat dibuat ulang dari dokumentasi. |

`go.mod` dan `go.sum` mendefinisikan modul Go beserta dependensinya. File `.env` menyimpan konfigurasi lokal; gunakan `.env.example` sebagai acuan nama variabel tanpa memasukkan nilai rahasia ke dokumentasi atau repository.

## Langkah Selanjutnya

Lanjutkan ke [Model Data](data-model.md) untuk melihat entitas, tabel, dan hubungan data yang digunakan aplikasi.
