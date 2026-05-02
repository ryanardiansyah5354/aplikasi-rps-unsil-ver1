GENERATOR RPS UNIVERSITAS SILIWANGI

Aplikasi web untuk membantu dosen Universitas Siliwangi menyusun Rencana Pembelajaran Semester (RPS) secara terstandar dan berbantuan kecerdasan buatan, sesuai dengan KKNI dan format LPMPP UNSIL.

Dibuat oleh: Kapus Pengkajian dan Pengembangan Kurikulum, LPMPP UNSIL

ARSITEKTUR - SEPENUHNYA GRATIS

Aplikasi ini menggunakan model BYOK (Bring Your Own Key) dengan Google Gemini API:
- Setiap dosen membawa API key Gemini gratis miliknya masing-masing
- Tidak ada biaya untuk admin maupun dosen
- Static website tanpa backend - host di mana saja secara gratis
- Setup hanya 2-3 menit, tanpa kartu kredit

FITUR

- Wizard 5 langkah lengkap: Identitas Mata Kuliah, CPMK & Sub-CPMK, Rencana Kegiatan 16 pertemuan, Tabel RPS, Komponen Penilaian
- AI assistant untuk generate CPMK, Sub-CPMK, deskripsi mata kuliah, modul ajar, instrumen asesmen, dan rubrik penilaian
- Validasi level KKNI otomatis (D3 sampai S3)
- Constructive alignment antara CPL, CPMK, dan Sub-CPMK
- Export ke Microsoft Word (copy ke clipboard atau download .doc)
- API key tersimpan aman di browser masing-masing dosen
- Mobile responsive

AI PROVIDER

Aplikasi ini menggunakan Google Gemini 2.5 Flash via API:
- Free tier sekitar 1000 request per hari per akun
- Cukup untuk 50+ RPS lengkap per hari per dosen
- Tidak butuh kartu kredit untuk daftar
- Kualitas cukup baik untuk konten akademik

CATATAN PRIVASI: Pada free tier, Google diizinkan menggunakan prompt untuk improve model. Untuk konten akademik biasa hal ini umumnya tidak masalah. Bila butuh privasi penuh, dosen dapat aktifkan billing di Google AI Studio (tidak menambah biaya jika di bawah free quota).

DEPLOY

Lihat panduan lengkap di file PANDUAN-DEPLOY.md.

Singkatnya:
1. Upload kode ini ke GitHub
2. Connect repository ke Vercel/Netlify/Cloudflare Pages
3. Klik Deploy
4. Bagikan link ke dosen

Tidak perlu environment variable, tidak perlu konfigurasi backend.

DEVELOPMENT LOKAL

npm install
npm run dev

Buka http://localhost:3000

BUILD PRODUCTION

npm run build

Output ada di folder dist.

TEKNOLOGI

- React 18 + Vite
- Tailwind CSS
- Lucide React (ikon)
- Google Gemini 2.5 Flash (BYOK direct browser access)

LISENSI

Aplikasi ini dibuat untuk kepentingan internal Universitas Siliwangi.
Untuk penggunaan di luar UNSIL, mohon koordinasi dengan LPMPP UNSIL.
