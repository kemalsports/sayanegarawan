# Negarawan

Situs web Negarawan: kemeja batik dan tenun modern untuk pria, Jakarta. Tersedia dalam dua bahasa (ID / EN).

Produksi: https://sayanegarawan.com

## Teknologi

- Next.js (App Router) sebagai server dan hosting
- Halaman utama berupa HTML statis di `public/index.html`, disajikan di `/` lewat rewrite di `next.config.mjs`
- Deploy di Vercel

## Struktur

```
public/
  index.html        Halaman utama (gaya, skrip, dan konten ID/EN)
  img/              Foto produk, logo, dan logo klien
  favicon-32.png    Favicon
  apple-touch-icon.png
  icon-512.png
app/                Shell Next.js
next.config.mjs     Rewrite `/` ke `/index.html` dan header keamanan
vercel.json         Konfigurasi Vercel
```

## Menjalankan secara lokal

```bash
pnpm install
pnpm dev
```

Buka http://localhost:3000.

## Mengubah konten

- Teks, gaya, dan skrip: edit `public/index.html`. Teks dua bahasa ada di bagian terjemahan ID/EN pada file yang sama.
- Gambar: letakkan di `public/img/` dan rujuk dengan path `/img/nama-file.jpg`.
- Favicon: ganti `favicon-32.png`, `apple-touch-icon.png`, dan `icon-512.png` di `public/`.

## Deploy

Setiap push ke branch `main` akan otomatis dideploy oleh Vercel. Domain `sayanegarawan.com` dan `www.sayanegarawan.com` dikelola lewat pengaturan Domains proyek di Vercel.

Catatan: DNS dikelola di registrar domain, dengan record A `sayanegarawan.com` ke `76.76.21.21` dan CNAME `www` ke `cname.vercel-dns.com`.

## Header keamanan

`next.config.mjs` menambahkan `X-Content-Type-Options`, `Referrer-Policy`, `Strict-Transport-Security`, dan `Permissions-Policy` ke semua respons.
