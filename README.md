# LumoriaVisuals — ICCTF Projects Page

Halaman landing **Projects** untuk ICCTF (Indonesia Climate Change Trust Fund) —
static HTML satu file dengan peta interaktif (Leaflet), stats counter, kartu
kategori (Project Windows), distribusi regional, dan CTA kontak.

## Isi

- `index.html` — halaman utama (self-contained HTML + CSS + JS inline)

## Fitur

- Peta interaktif Indonesia (Leaflet + CARTO basemap) dengan penanda 50+ proyek
- Filter layer per kategori: **Land Based**, **Adaptation**, **Energy**, **Marine**
- Badge jumlah proyek per region langsung di peta
- Stats counter animasi (total projects, CO2e reduction, partners, donors, grants)
- 4 kartu *Project Windows* dengan tautan ke halaman kategori ICCTF
- 6 kartu distribusi regional (Sumatera, Java, Kalimantan, Sulawesi, Bali–NT, Maluku–Papua)
- Modal popup kontak email dengan tombol *Send* dan *Copy*
- Scroll-reveal animation & tombol *back to top*
- Responsive (breakpoint 1024px, 768px, 480px)
- Style dibungkus `#icctf-projects-wrapper` + `!important` agar aman saat
  di-embed ke tema WordPress

## Cara memakai

### 1. Buka langsung di browser
Cukup buka `index.html` di browser — semua dependensi (Leaflet, Font Awesome,
Google Fonts) di-load via CDN, jadi tidak perlu build step.

### 2. Embed ke WordPress
Paste seluruh isi `index.html` (atau hanya bagian di dalam
`<div id="icctf-projects-wrapper">...</div>` plus `<style>` dan `<script>`)
ke dalam Custom HTML block pada halaman Projects.

### 3. Deploy sebagai static site
Repo ini siap untuk GitHub Pages / Netlify / Vercel tanpa konfigurasi tambahan —
cukup arahkan root ke repo ini.

## Dependensi eksternal (CDN)

- [Leaflet 1.9.4](https://leafletjs.com/) — peta interaktif
- [Leaflet.markercluster 1.5.3](https://github.com/Leaflet/Leaflet.markercluster)
- [Font Awesome 6.5.1](https://fontawesome.com/)
- [Google Fonts — Poppins](https://fonts.google.com/specimen/Poppins)
- Tile basemap: CARTO Light (OSM)

## Kustomisasi cepat

- **Daftar proyek**: edit array `var projects = [...]` di dalam `<script>` pada `index.html`
- **Jumlah per region**: edit array `var regionLabels = [...]`
- **Warna brand**: ubah CSS variables `--primary-green`, `--accent-orange`, dll
  di blok `:root`
- **Email kontak**: ubah `secretariat@icctf.or.id` di bagian *Email Popup*
