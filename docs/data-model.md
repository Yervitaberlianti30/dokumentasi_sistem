# Model Data

ERD  berikut disusun dari model GORM, kode SQL, dan migrasi yang dijalankan oleh `backend/config/database.go`.

## ERD

```mermaid
erDiagram
    USERS ||..o{ AUTH_SESSIONS : "memiliki sesi"
    USERS ||..o{ CAMPAIGN : "membuat"
    BUKU ||..o{ CAMPAIGN : "dipromosikan"
    USERS ||..o{ PARTISIPASI_CAMPAIGN : "mengikuti"
    CAMPAIGN ||..o{ PARTISIPASI_CAMPAIGN : "diikuti"
    USERS ||..o{ CAMPAIGN_JOIN : "partisipasi legacy"
    CAMPAIGN ||..o{ CAMPAIGN_JOIN : "partisipasi legacy"
    CAMPAIGN_JOIN ||..o{ SUBMISSIONS : "id_join legacy"
    USERS ||..o{ SUBMISSIONS : "mengirim"
    CAMPAIGN ||..o{ SUBMISSIONS : "menerima"
    USERS o|..o{ SUBMISSIONS : "memverifikasi"
    SUBMISSIONS ||..o| PERFORMA : "memiliki metrik"
    USERS ||..o{ META_ACCOUNTS : "menghubungkan"
    META_ACCOUNTS ||..o{ SOCIAL_POSTS : "menjadwalkan"

    USERS {
        uint id_user PK
        string nama
        string email
        string password
        string role
        datetime created_at
    }
    AUTH_SESSIONS {
        uint id PK
        uint user_id
        string token_hash UK
        datetime expires_at
        datetime created_at
    }
    BUKU {
        uint id_buku PK
        string judul_buku
    }
    CAMPAIGN {
        uint id_campaign PK
        uint id_user
        uint id_buku
        string nama_campaign
        string brief
        string ketentuan
        datetime periode_mulai
        datetime periode_selesai
        float reward
        string status
        datetime created_at
    }
    PARTISIPASI_CAMPAIGN {
        uint id_partisipasi PK
        uint id_user
        uint id_campaign
        datetime created_at
    }
    CAMPAIGN_JOIN {
        int id_join PK
        int id_campaign
        int id_user
        string status
        datetime joined_at
    }
    SUBMISSIONS {
        uint id_submission PK
        int id_join
        uint id_user
        uint id_campaign
        string platform
        string content_url
        string judul_konten
        string catatan
        string status
        uint verified_by
        datetime verified_at
        datetime created_at
    }
    PERFORMA {
        int id_performa PK
        int id_submission
        int views
        int likes
        int comments
        int shares
        datetime updated_at
    }
    META_ACCOUNTS {
        uint id PK
        uint user_id
        string platform
        string instagram_account_id
        string page_id
        string username
        string encrypted_access_token
        datetime token_expires_at
        string status
        datetime created_at
        datetime updated_at
    }
    SOCIAL_POSTS {
        uint id PK
        uint meta_account_id
        string media_url
        string caption
        string type
        datetime scheduled_at
        string status
        string meta_media_id
        string last_error
        datetime published_at
        datetime created_at
        datetime updated_at
    }
```

Garis putus-putus menunjukkan relasi logis dari kolom ID dan pemakaian query aplikasi. Model tidak mendeklarasikan relasi GORM atau foreign key MySQL untuk hubungan-hubungan tersebut, jadi diagram ini bukan jaminan constraint referensial di database. Relasi `SUBMISSIONS`–`PERFORMA` secara aplikasi dimaksudkan satu submission memiliki nol atau satu baris performa, tetapi kolom `performa.id_submission` hanya diberi index, bukan unique constraint.

## Tabel dan Kolom

### `users`

Data akun Creator dan Tim Creative. Nama tabel ditetapkan oleh model `User`.

| Kolom | Keterangan |
|---|---|
| `id_user` | Primary key akun. |
| `nama` | Nama pengguna. |
| `email` | Alamat email akun. |
| `password` | Kredensial password akun. |
| `role` | Peran akun, misalnya `creator` atau `creative`; dipakai middleware untuk akses route. |
| `created_at` | Waktu pembuatan akun. |

### `auth_sessions`

Sesi login yang dikaitkan ke akun. `token_hash` memiliki unique index dan `expires_at` memiliki index.

| Kolom | Keterangan |
|---|---|
| `id` | Primary key sesi. |
| `user_id` | ID akun pemilik sesi. |
| `token_hash` | Hash token sesi, bukan token mentah. |
| `expires_at` | Batas waktu berlakunya sesi. |
| `created_at` | Waktu sesi dibuat. |

### `buku`

Daftar buku yang dapat dipilih untuk campaign.

| Kolom | Keterangan |
|---|---|
| `id_buku` | Primary key buku. |
| `judul_buku` | Judul buku. |

### `campaign`

Informasi campaign promosi, brief, dan periode. `id_user` dan `id_buku` mengacu secara logis ke `users` dan `buku`.

| Kolom | Keterangan |
|---|---|
| `id_campaign` | Primary key campaign. |
| `id_user` | ID pengguna pembuat/pemilik campaign. |
| `id_buku` | ID buku yang dipromosikan. |
| `nama_campaign` | Nama campaign. |
| `brief` | Arahan konten campaign. |
| `ketentuan` | Ketentuan partisipasi dan konten. |
| `periode_mulai` | Tanggal/waktu mulai campaign. |
| `periode_selesai` | Tanggal/waktu berakhir campaign. |
| `reward` | Nilai reward campaign. |
| `status` | Status campaign, misalnya `aktif`, `selesai`, atau `draft`. |
| `created_at` | Waktu campaign dibuat. |

### `partisipasi_campaign`

Partisipasi Creator pada campaign yang dipakai halaman Creator. `id_user` dan `id_campaign` memiliki index masing-masing; model tidak menetapkan unique gabungan untuk mencegah duplikasi.

| Kolom | Keterangan |
|---|---|
| `id_partisipasi` | Primary key partisipasi. |
| `id_user` | ID Creator yang berpartisipasi. |
| `id_campaign` | ID campaign yang diikuti. |
| `created_at` | Waktu partisipasi dicatat. |

### `campaign_join` (tabel kompatibilitas)

Kode pengiriman konten juga membaca atau membuat tabel `campaign_join` untuk memperoleh `id_join`, lalu menyimpan nilainya pada `submissions.id_join`. Kolom yang digunakan kode adalah `id_join`, `id_campaign`, `id_user`, `status`, dan `joined_at`.

**Catatan:** `ConnectDatabase()` tidak memigrasikan atau membuat tabel ini. Definisi struct `CampaignJoin` di `models/campaign_join.go` hanya memuat tag JSON; handler yang memakai tabel tersebut membuat struct GORM lokal. Karena itu tabel ini harus sudah tersedia di database agar alur yang merujuknya berhasil.

### `submissions`

Kiriman tautan konten Creator. Tabel dimigrasikan dari model `Submission` dan juga memiliki pembuatan SQL untuk database yang belum memiliki tabel.

| Kolom | Keterangan |
|---|---|
| `id_submission` | Primary key submission. |
| `id_join` | ID partisipasi dari `campaign_join` pada alur kompatibilitas. |
| `id_user` | ID Creator pengirim; memiliki index. |
| `id_campaign` | ID campaign terkait; memiliki index. |
| `platform` | Platform konten, misalnya Instagram atau TikTok. |
| `content_url` | Tautan konten yang dikirim. |
| `judul_konten` | Judul atau keterangan konten. |
| `catatan` | Catatan tambahan dari Creator. |
| `status` | Status verifikasi; nilai awal model adalah `menunggu`. |
| `verified_by` | ID pengguna yang memverifikasi, jika ada. |
| `verified_at` | Waktu verifikasi, jika sudah diverifikasi. |
| `created_at` | Waktu submission dibuat. |

### `performa`

Metrik yang dikaitkan ke submission melalui `id_submission`.

| Kolom | Keterangan |
|---|---|
| `id_performa` | Primary key data performa. |
| `id_submission` | ID submission yang diukur; memiliki index. |
| `views` | Jumlah views, default `0`. |
| `likes` | Jumlah likes, default `0`. |
| `comments` | Jumlah komentar, default `0`. |
| `shares` | Jumlah shares, default `0`. |
| `updated_at` | Waktu metrik diperbarui. |

### `meta_accounts`

Akun platform yang dihubungkan oleh Tim Creative. Model memberi unique index gabungan pada `user_id` dan `instagram_account_id`.

| Kolom | Keterangan |
|---|---|
| `id` | Primary key akun terhubung. |
| `user_id` | ID pengguna yang menghubungkan akun. |
| `platform` | Platform akun; default model `instagram`. |
| `instagram_account_id` | ID akun Instagram/akun platform yang disimpan. |
| `page_id` | ID Facebook Page terkait bila menggunakan koneksi Meta. |
| `username` | Nama akun. |
| `encrypted_access_token` | Token akses yang disimpan dalam bentuk terenkripsi. |
| `token_expires_at` | Waktu kedaluwarsa token, jika tersedia. |
| `status` | Status koneksi; default model `connected`. |
| `created_at` | Waktu record dibuat. |
| `updated_at` | Waktu record diperbarui. |

### `social_posts`

Item publikasi media sosial yang dijadwalkan atau telah diproses.

| Kolom | Keterangan |
|---|---|
| `id` | Primary key item publikasi. |
| `meta_account_id` | ID akun terhubung yang digunakan; memiliki index. |
| `media_url` | URL media yang akan dipublikasikan. |
| `caption` | Caption publikasi. |
| `type` | Jenis konten, misalnya post atau story. |
| `scheduled_at` | Waktu publikasi; memiliki index. |
| `status` | Status pemrosesan; default model `scheduled`, memiliki index. |
| `meta_media_id` | ID media yang dikembalikan Meta setelah publikasi. |
| `last_error` | Pesan error terakhir jika pemrosesan gagal. |
| `published_at` | Waktu publikasi berhasil, jika ada. |
| `created_at` | Waktu item dibuat. |
| `updated_at` | Waktu item diperbarui. |

## Catatan Kesesuaian dengan Kode

- Tabel utama di atas dibuat atau dimigrasikan oleh `ConnectDatabase()`. Kolom model yang tidak disebut dalam SQL `CREATE TABLE IF NOT EXISTS` tetap ditambahkan oleh `AutoMigrate` untuk tabel yang dimodelkan.
- Terdapat dua representasi partisipasi: `partisipasi_campaign` pada model aplikasi dan `campaign_join` yang masih dirujuk oleh alur submission tertentu. Jangan menganggap keduanya satu tabel.
- `campaign_join` tidak dibuat oleh migrasi startup. Selain itu, controller/service SQL lama mengacu pada kolom `tanggal_upload` di `submissions`, sedangkan kolom itu tidak ada pada model `Submission` maupun DDL bootstrap saat ini. SQL controller/service lama tersebut juga tidak didaftarkan sebagai route di `backend/routes/routes.go`.
- `backend/data/social_trends.json` dan `data/social_trends.json` adalah file JSON, bukan tabel MySQL.

## Langkah Selanjutnya

Lanjutkan ke [Alur Proses](process-flow.md) untuk melihat bagaimana data dan komponen sistem bekerja dalam alur aplikasi.
