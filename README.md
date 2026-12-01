# BantuIn Landing Page

Situs statis (HTML, CSS, JavaScript) tanpa build step.

## Struktur
- `index.html` halaman utama
- `css/style.css` gaya dan token warna (`:root`)
- `js/main.js` interaksi: menu, tab, FAQ, animasi, formulir
- `assets/logo.svg` logo sementara. Ganti dengan logo asli BantuIn (nama file sama).

## Formulir
Isi `FORM_ENDPOINT` di `js/main.js` (mis. Formspree) agar data tersimpan. Kosong = mode pratinjau.

## Deploy ke Vercel
Push ke GitHub, impor repo di Vercel, Framework Preset: Other. Tanpa build command.
