# PT. Awan Cipta Guna — Company Profile

Company profile berbasis AstroJS + Tailwind CSS v4, dengan blog Markdown/MDX dan Decap CMS (Git-based CMS).

## Kebutuhan

- Node.js 20.3+ (disarankan versi LTS aktif)
- npm
- Git dan akun GitHub

## Menjalankan secara lokal

```bash
npm install
npm run dev
```

Buka alamat lokal yang ditampilkan Astro (umumnya http://localhost:4321).

## Build production

```bash
npm run build
npm run preview
```

Hasil build berada di folder `dist/`.

## Struktur penting

```text
public/
  admin/             # Dashboard Decap CMS
  images/            # Gambar statis dan OG image
  uploads/           # Media yang diunggah melalui CMS
src/
  components/        # Header dan Footer
  content/news/      # Artikel Markdown/MDX
  layouts/           # Layout SEO global
  pages/             # Halaman website dan routing artikel
  styles/            # Tailwind dan CSS global
```

## Mengaktifkan CMS

1. Buat repository GitHub bernama `pt-awan-cipta-guna`, lalu push seluruh source code ke branch `main`.
2. Edit `public/admin/config.yml`:
   - `repo`: ganti menjadi `USERNAME_ANDA/pt-awan-cipta-guna`.
   - `base_url`: isi URL OAuth proxy yang Anda deploy.
3. Decap CMS dengan backend GitHub memerlukan OAuth flow. `base_url` di atas adalah endpoint OAuth proxy, bukan URL website biasa. Siapkan OAuth proxy/serverless function yang menggunakan GitHub OAuth App, lalu set callback URL sesuai penyedia hosting. Simpan `client_secret` hanya di environment variables server, jangan di file frontend atau repository.
4. Deploy website terlebih dahulu. Setelah OAuth proxy aktif, buka `https://domain-anda/admin/` dan login dengan GitHub.
5. CMS menyimpan artikel ke `src/content/news/` dan media ke `public/uploads/`. Perubahan di branch akan memicu build/deploy otomatis bila integrasi Git provider sudah diaktifkan.

**Catatan:** Decap CMS tidak menyediakan server OAuth GitHub mandiri di dalam paket frontend ini. Konfigurasi OAuth proxy merupakan langkah deployment yang wajib untuk autentikasi GitHub. Untuk Netlify, opsi Git Gateway hanya digunakan bila masih tersedia/diaktifkan pada akun dan proyek Anda; jangan menganggapnya aktif secara default.

## Deploy ke Netlify

- Import repository dari GitHub di Netlify.
- Build command: `npm run build`
- Publish directory: `dist`
- File `netlify.toml` sudah disediakan.
- Set domain produksi pada `site` di `astro.config.mjs`, `site_url` di `public/admin/config.yml`, dan URL sitemap di `public/robots.txt`.

## Deploy ke Vercel

- Import repository GitHub di Vercel.
- Framework preset: Astro.
- Build command: `npm run build`
- Output directory: `dist`
- File `vercel.json` sudah disediakan.

## SEO

Sudah tersedia title, meta description, canonical, Open Graph, Twitter Card, robots.txt, sitemap, struktur heading, dan SEO metadata per artikel. Ganti URL domain placeholder sebelum production.

## Sebelum go-live

Lengkapi alamat kantor, nomor WhatsApp, email, logo final, legalitas/NIB bila ingin ditampilkan, profil perusahaan yang telah diverifikasi, foto kegiatan, serta rincian program pendidikan yang benar-benar diselenggarakan. Konten contoh pada proyek ini perlu ditinjau sebelum dipublikasikan.
