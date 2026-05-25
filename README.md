# LumoriaVisuals — ICCTF Projects & Blog Pages

Halaman landing untuk ICCTF (Indonesia Climate Change Trust Fund) —
static HTML self-contained:

- **Projects page** dengan peta interaktif (Leaflet), stats counter, kartu
  kategori (Project Windows), distribusi regional, dan CTA kontak.
- **Blog & Berita page** dengan featured post, filter kategori sticky,
  pencarian live, sort, pagination, most-read list, dan newsletter subscribe.

## Isi

- `index.html` — halaman **Projects** (self-contained HTML + CSS + JS inline)
- `blog.html` — halaman **Blog & Berita** (self-contained HTML + CSS + JS inline)

## Fitur

### Projects page (`index.html`)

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

### Blog & Berita page (`blog.html`)

- Hero dengan headline besar, search bar live (debounced 300ms), dan
  *quick topic tags* (Mangrove, Peatland, Energi Surya, REDD+, Adaptasi)
- Filter kategori sticky di-top: **Semua, Land Based, Adaptation, Energy,
  Marine, News, Insights, Events** + dropdown sort (Terbaru / Terlama / Paling Dibaca)
- *Editor's Pick* — featured card lebar dengan gambar, meta lengkap, author, dan tombol *Baca Selengkapnya*
- Grid 3 kolom artikel (12 sample posts) dengan gambar, kategori tag berwarna,
  tanggal chip, judul, excerpt, author avatar, dan estimasi waktu baca
- Pagination otomatis (9 artikel per halaman) dengan smooth-scroll ke grid
- Empty state ramah pengguna saat hasil pencarian kosong
- Section **Most Read** dengan numbering besar dan view counter
- Form *Subscribe Newsletter* dengan success state animasi
- CTA "Punya Cerita Iklim untuk Dibagikan?" + email popup yang sama dengan Projects page
- Back-to-top, scroll-reveal animation
- Responsive (breakpoint 1024px, 768px, 480px)
- Style dibungkus `#icctf-blog-wrapper` + `!important` agar aman di-embed ke WordPress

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

### Projects page
- **Daftar proyek**: edit array `var projects = [...]` di dalam `<script>` pada `index.html`
- **Jumlah per region**: edit array `var regionLabels = [...]`

### Blog page
- **Artikel**: edit array `var posts = [...]` di dalam `<script>` pada `blog.html` —
  setiap object butuh `id, title, excerpt, category (mitigation|adaptation|energy|marine|news|insights|events), categoryLabel, date (YYYY-MM-DD), readTime, author, authorRole, location, image, views`. Tambahkan `featured: true` untuk *Editor's Pick*.
- **Topik populer**: edit `<a data-quick="...">` di dalam `.hero-tags`
- **Artikel per halaman**: ubah `state.perPage` di `<script>`

### Bersama
- **Warna brand**: ubah CSS variables `--primary-green`, `--accent-orange`, dll
  di blok `:root`
- **Email kontak**: ubah `secretariat@icctf.or.id` di bagian *Email Popup*
