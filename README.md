# Web Komentar & Chat Real-Time (Supabase + Jitsi Meet)

Aplikasi web chat ringan bergaya *messenger* yang dibangun menggunakan **HTML5, CSS3, dan Vanilla JavaScript**, terintegrasi dengan **Supabase** (autentikasi & penyimpanan pesan) serta **Jitsi Meet External API** untuk panggilan video.

## Fitur Utama

- **Autentikasi Email & Password:** Login dan logout pengguna melalui `supabase.auth` (`signInWithPassword` dan `signOut`).
- **Chat Real-Time (*Polling* 2 Detik):** Mengirim dan menampilkan 50 pesan terbaru dari tabel `comment` secara otomatis, lengkap dengan penanda gelembung pesan pengirim/penerima dan format waktu 24 jam (`id-ID`).
- **Integrasi Video Call (Jitsi Meet):** Menyediakan fungsi `startVideoCall()` dan `endVideoCall()` menggunakan `meet.jit.si` dalam layar penuh (*overlay*).
- **Auto-Logout Saat Tidak Aktif (*Idle*):** Mengeluarkan pengguna secara otomatis setelah 5 menit tanpa aktivitas (gerak mouse, ketikan, klik, atau gulir halaman).
- **Antarmuka Responsif Mobile:** Tata letak fleksibel dengan *media query* khusus perangkat layar kecil (`max-width: 480px`).

## Struktur Repositori

```text
.
├── index.html                                # Struktur UI (Login, Ruang Chat, Overlay Video) & gaya CSS
├── script.js                                 # Logika Supabase Auth, CRUD chat, Jitsi Meet, & idle timer
├── README.md                                 # Ringkasan proyek dan panduan penggunaan
├── .gitignore                                # Daftar pengecualian file lokal
└── docs/
    └── KONFIGURASI_SUPABASE_DAN_JITSI.md     # Panduan setup tabel Supabase, RLS, Jitsi, & keamanan
```

## Cara Menjalankan Secara Lokal

1. **Kloning repositori:**
   ```bash
   git clone https://github.com/Lantip1412/web-komentar-saya.git
   cd web-komentar-saya
   ```
2. **Siapkan proyek Supabase:**
   - Buat proyek di [Supabase](https://supabase.com) dan aktifkan *Email Auth*.
   - Buat tabel `comment` sesuai skema di [`docs/KONFIGURASI_SUPABASE_DAN_JITSI.md`](docs/KONFIGURASI_SUPABASE_DAN_JITSI.md).
3. **Konfigurasi `script.js`:**
   - Ganti `SUPABASE_URL`, `SUPABASE_KEY` (gunakan *anon/publishable key* yang dilindungi *Row Level Security*, **bukan** `service_role` key), dan `ROOM_NAME` sesuai proyek Anda.
4. **Jalankan melalui server lokal** (disarankan menggunakan ekstensi Live Server atau Python HTTP server):
   ```bash
   python -m http.server 8080
   ```
   Lalu buka `http://localhost:8080` di browser.

## Catatan Keamanan & Privasi

- Nilai `SUPABASE_URL`, `SUPABASE_KEY`, dan `ROOM_NAME` di `script.js` menggunakan *placeholder* demi menjaga keamanan kredensial dan privasi ruang panggilan.
- Selalu aktifkan **Row Level Security (RLS)** pada tabel `comment` di Supabase sebelum men-deploy ke publik.

## Dokumentasi Lengkap

Lihat [`docs/KONFIGURASI_SUPABASE_DAN_JITSI.md`](docs/KONFIGURASI_SUPABASE_DAN_JITSI.md) untuk skema SQL tabel `comment`, kebijakan RLS, cara mengaktifkan tombol Video Call, dan catatan keamanan XSS.
