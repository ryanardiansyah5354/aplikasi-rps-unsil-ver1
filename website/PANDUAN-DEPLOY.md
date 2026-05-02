PANDUAN DEPLOY GENERATOR RPS UNIVERSITAS SILIWANGI

Aplikasi ini dirancang dengan model BYOK (Bring Your Own Key) menggunakan Google Gemini API yang free tier-nya gratis selamanya tanpa kartu kredit. Konsekuensinya:

- Anda sebagai admin TIDAK perlu bayar token AI sama sekali
- Setiap dosen TIDAK perlu bayar apa-apa juga - cukup punya akun Google
- Aplikasi ini adalah static website murni - hosting GRATIS selamanya
- Tidak butuh database, tidak butuh server backend, tidak butuh API key di server

YANG ANDA PERLU SIAPKAN

1. Akun GitHub (daftar gratis di github.com)
2. Akun Vercel ATAU Netlify ATAU Cloudflare Pages (semua gratis)
3. Komputer dengan akses internet

Total waktu: sekitar 15-20 menit untuk deploy pertama kali.

LANGKAH 1: UPLOAD KODE KE GITHUB

GitHub adalah tempat menyimpan kode supaya layanan hosting bisa membacanya.

1. Login ke github.com
2. Klik tombol + di pojok kanan atas, pilih New repository
3. Isi:
   - Repository name: generator-rps-unsil
   - Description: Generator RPS Universitas Siliwangi
   - Pilih Public (recommended) atau Private
   - JANGAN centang Add a README file
4. Klik Create repository

CARA UPLOAD KODE - PILIH SALAH SATU:

CARA A - Upload via Browser (paling mudah untuk pemula):

1. Di halaman repository yang baru dibuat, klik link uploading an existing file
2. Buka folder project (folder yang berisi package.json, vite.config.js, dll.)
3. Pilih SEMUA file dan folder, drag-and-drop ke halaman GitHub
4. Tunggu sampai semua file ter-upload (1-2 menit)
5. Scroll ke bawah, isi commit message: Initial commit
6. Klik Commit changes

CARA B - Menggunakan Git Command Line (untuk yang familiar):

cd path/ke/folder/project
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/USERNAME-ANDA/generator-rps-unsil.git
git push -u origin main

LANGKAH 2: DEPLOY KE LAYANAN HOSTING

Pilih SALAH SATU dari tiga opsi berikut. Vercel paling direkomendasikan karena prosesnya paling mulus.

OPSI A: VERCEL (REKOMENDASI)

1. Buka vercel.com dan login. Sangat dianjurkan login dengan akun GitHub agar otomatis terhubung
2. Setelah masuk dashboard, klik Add New lalu pilih Project
3. Akan muncul daftar repository GitHub Anda. Cari generator-rps-unsil lalu klik Import
4. Di halaman konfigurasi, biarkan semua pengaturan default:
   - Framework Preset: Vite (terdeteksi otomatis)
   - Build Command: npm run build
   - Output Directory: dist
5. JANGAN tambahkan environment variable apapun. Aplikasi BYOK tidak butuh.
6. Klik tombol Deploy
7. Tunggu 1-2 menit sampai deploy selesai
8. Vercel akan memberi link gratis seperti https://generator-rps-unsil.vercel.app

OPSI B: NETLIFY

1. Buka netlify.com dan login dengan akun GitHub
2. Klik Add new site lalu pilih Import an existing project
3. Connect ke GitHub, pilih repository generator-rps-unsil
4. Build settings biasanya terdeteksi otomatis dari netlify.toml
5. Klik Deploy site
6. Netlify akan memberi link gratis seperti https://generator-rps-unsil.netlify.app

OPSI C: CLOUDFLARE PAGES

1. Buka pages.cloudflare.com dan login
2. Klik Create a project lalu Connect to Git
3. Pilih repository generator-rps-unsil
4. Build configuration:
   - Framework preset: Vite
   - Build command: npm run build
   - Build output directory: dist
5. Klik Save and Deploy
6. Cloudflare akan memberi link gratis seperti https://generator-rps-unsil.pages.dev

LANGKAH 3: BAGIKAN KE DOSEN

Setelah deploy berhasil, bagikan link aplikasi ke semua dosen UNSIL beserta panduan singkat:

CONTOH PANDUAN UNTUK DOSEN:

Halo Bapak/Ibu Dosen,

Generator RPS UNSIL sudah dapat diakses GRATIS di:
https://generator-rps-unsil.vercel.app

Untuk menggunakan aplikasi ini, Bapak/Ibu perlu mendaftar API key Google Gemini terlebih dahulu (sekali saja, sekitar 2-3 menit). API key ini GRATIS dan TANPA kartu kredit:

1. Buka aistudio.google.com/app/apikey dan login dengan akun Google Bapak/Ibu (akun Gmail kampus juga bisa)
2. Setujui Terms of Service jika diminta
3. Klik Create API key, pilih project default
4. Salin API key (formatnya AIza...)
5. Buka aplikasi RPS, paste API key di halaman pertama

Free tier Google Gemini memberi sekitar 1000 request per hari, cukup untuk membuat 50+ RPS per hari.

API key Bapak/Ibu disimpan hanya di browser perangkat masing-masing, tidak di server kampus, sehingga aman dan privat.

Catatan: Pada free tier, Google diizinkan menggunakan prompt untuk meningkatkan model AI. Untuk konten RPS akademik biasa, hal ini umumnya tidak masalah karena tidak ada informasi rahasia.

LANGKAH 4 (OPSIONAL): MENGGUNAKAN DOMAIN UNSIL

Jika UNSIL ingin pakai domain resmi seperti rps.unsil.ac.id:

UNTUK VERCEL:
1. Di dashboard Vercel, buka project, klik Settings lalu Domains
2. Masukkan domain yang diinginkan, contoh rps.unsil.ac.id
3. Vercel akan memberi instruksi DNS (CNAME record)
4. Koordinasikan dengan tim IT/PUSKOM UNSIL untuk menambahkan record DNS tersebut
5. Setelah DNS aktif (biasanya 5 menit sampai 24 jam), aplikasi bisa diakses via domain UNSIL

UNTUK NETLIFY:
- Mirip dengan Vercel. Buka Site settings lalu Domain management

UNTUK CLOUDFLARE PAGES:
- Buka project, tab Custom domains, klik Set up a custom domain

UPDATE KODE APLIKASI

Jika nanti ada perbaikan/update kode:
1. Edit file di GitHub langsung melalui browser, ATAU push perubahan via git
2. Layanan hosting akan otomatis rebuild dan redeploy dalam 1-2 menit
3. Tidak perlu konfigurasi ulang

DEVELOPMENT LOKAL (UNTUK PENGEMBANG)

Jika ingin test/modifikasi aplikasi di komputer sendiri sebelum deploy:

cd folder-project
npm install
npm run dev

Buka http://localhost:3000 di browser. Aplikasi akan langsung jalan. Saat masukkan API key, dia akan tersimpan di localStorage browser di komputer Anda saja.

Untuk build production:

npm run build

Hasil build ada di folder dist, bisa di-host di server statis manapun.

TROUBLESHOOTING

Aplikasi terbuka tapi tombol AI gagal terus

- Pastikan dosen sudah masukkan API key Gemini di halaman setup awal
- Cek apakah kuota harian belum terlewati (1000 request/hari, reset jam 14-15 WIB)
- API key mungkin sudah dicabut - minta dosen ganti via menu Pengaturan

Error "API key tidak valid"

- Format API key Gemini harus diawali AIza dan panjangnya sekitar 39 karakter
- Pastikan API key di-copy lengkap, tidak terpotong, tanpa spasi
- Coba buat API key baru di aistudio.google.com/app/apikey jika tetap gagal

Error "Kuota harian habis"

- Free tier Gemini punya batas sekitar 1000 request/hari
- Reset terjadi tengah malam waktu Pacific (sekitar pukul 14-15 WIB)
- Tunggu reset atau dosen bisa upgrade ke billed tier (tetap gratis di bawah quota)

Error "Konten diblokir filter keamanan"

- Gemini punya filter konten yang kadang false positive
- Coba ulangi atau ubah sedikit prompt
- Mata kuliah dengan topik sensitif (misalnya kriminologi, militer, kesehatan reproduksi) lebih sering tertrigger

Browser dosen menolak request ke Gemini

- Pastikan tidak ada extension browser yang memblokir (adblocker tertentu)
- Coba browser lain (Chrome/Firefox/Edge versi terbaru)
- Pastikan koneksi internet stabil

Dosen kesulitan login ke Google AI Studio

- Pastikan akun Google aktif (bukan tersuspend)
- Coba browser lain atau mode incognito
- Bila kampus pakai Google Workspace, beberapa fitur mungkin dibatasi admin domain

KEAMANAN & PRIVASI

API key dosen disimpan di localStorage browser masing-masing. Implikasi:
- Aman karena tidak ada server pusat yang menyimpan key
- Risiko: jika dosen pakai komputer publik, key bisa diakses orang lain
- Edukasi dosen untuk:
  - Hanya pakai komputer pribadi
  - Klik Hapus API Key di menu Pengaturan sebelum logout dari komputer publik

Mengenai privasi konten:
- Free tier Gemini memungkinkan Google menggunakan prompt untuk training model
- Untuk RPS akademik biasa, ini umumnya tidak masalah (konten tidak rahasia)
- Bila ada konten sensitif, dosen dapat aktifkan billing di Google AI Studio (Cloud Console) yang tidak menggunakan data untuk training

ESKALASI MASALAH

- Masalah kode/bug aplikasi: koordinasi dengan pengembang aplikasi
- Masalah Google Gemini API: support.google.com atau community Google AI
- Masalah hosting Vercel: vercel.com/help
- Masalah hosting Netlify: netlify.com/support
- Integrasi domain UNSIL: PUSKOM/Tim IT UNSIL

Selamat menggunakan!

LPMPP - Universitas Siliwangi
Pusat Pengkajian dan Pengembangan Kurikulum
