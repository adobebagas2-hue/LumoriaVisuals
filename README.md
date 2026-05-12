# LumoriaVisuals — ICCTF Projects & Dashboard Pages

Kumpulan halaman static HTML untuk ICCTF (Indonesia Climate Change Trust Fund) —
self-contained satu file (HTML + CSS + JS inline), siap dipakai standalone atau
di-embed ke tema WordPress tanpa terganggu style dari tema.

## Isi

- `index.html` — halaman landing **Projects** dengan peta interaktif (Leaflet),
  stats counter, kartu kategori (Project Windows), distribusi regional, dan CTA
  kontak.
- `dashboard.html` — **Dashboard Rencana Kerja ICCTF 2026** yang menarik data
  live dari Google Spreadsheet (LAUTRA, AFD, TOSCA, Transformasi BLU) dengan
  tampilan Grid / Timeline / Tabel, filter kuartal & proyek, pencarian, progress
  ring per kuartal, dan dark mode.

## Fitur `index.html` (Projects Page)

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

## Fitur `dashboard.html` (Rencana Kerja 2026)

- Live data dari Google Spreadsheet (auto-refresh tiap 30 detik) — tidak perlu
  backend, cukup spreadsheet yang di-share **Anyone with the link**
- Stats card per proyek (LAUTRA, AFD, TOSCA, Transformasi BLU) dengan animated
  counter
- Distribusi kegiatan per kuartal dalam bentuk progress ring SVG (Q1 – Q4)
- 3 mode tampilan: **Grid**, **Timeline**, **Tabel**
- Filter kuartal & proyek + pencarian teks dengan highlight
- Dark mode toggle (preferensi disimpan di `localStorage`)
- Responsive (breakpoint 1024px, 768px) + print stylesheet
- Style dibungkus `#icctf-dashboard-wrapper` + `!important` agar aman saat
  di-embed ke tema WordPress tanpa terganggu style tema

## Cara memakai

### 1. Buka langsung di browser
Cukup buka file HTML yang relevan (`index.html` atau `dashboard.html`) di
browser — semua dependensi (Leaflet, Font Awesome, Google Fonts) di-load via
CDN, jadi tidak perlu build step.

### 2. Embed ke WordPress

- **Projects page**: paste seluruh isi `index.html` (atau hanya bagian di dalam
  `<div id="icctf-projects-wrapper">...</div>` plus `<style>` dan `<script>`)
  ke dalam Custom HTML block pada halaman Projects.
- **Dashboard Rencana Kerja**: paste seluruh isi `dashboard.html` (atau hanya
  bagian di dalam `<div id="icctf-dashboard-wrapper">...</div>` plus `<style>`
  dan `<script>`) ke dalam Custom HTML block. Pastikan juga me-load CDN Inter
  font + Font Awesome di header halaman / dalam blok yang sama supaya icon &
  font tampil benar.

Karena seluruh selector CSS sudah di-prefix dengan id wrapper masing-masing dan
memakai `!important`, halaman tetap tampil sesuai desain meskipun tema WordPress
sedang aktif.

### 3. Deploy sebagai static site
Repo ini siap untuk GitHub Pages / Netlify / Vercel tanpa konfigurasi tambahan —
cukup arahkan root ke repo ini.

## Dependensi eksternal (CDN)

### `index.html`

- [Leaflet 1.9.4](https://leafletjs.com/) — peta interaktif
- [Leaflet.markercluster 1.5.3](https://github.com/Leaflet/Leaflet.markercluster)
- [Font Awesome 6.5.1](https://fontawesome.com/)
- [Google Fonts — Poppins](https://fonts.google.com/specimen/Poppins)
- Tile basemap: CARTO Light (OSM)

### `dashboard.html`

- [Font Awesome 6.5.0](https://fontawesome.com/)
- [Google Fonts — Inter](https://fonts.google.com/specimen/Inter)
- [Google Sheets gviz CSV endpoint](https://docs.google.com/spreadsheets/) — sebagai backend baca-only

## Kustomisasi cepat

### `index.html`

- **Daftar proyek**: edit array `var projects = [...]` di dalam `<script>` pada `index.html`
- **Jumlah per region**: edit array `var regionLabels = [...]`
- **Warna brand**: ubah CSS variables `--primary-green`, `--accent-orange`, dll
  di blok `:root`
- **Email kontak**: ubah `secretariat@icctf.or.id` di bagian *Email Popup*

### `dashboard.html`

- **Sumber data**: ubah konstanta `SHEET_ID` di `<script>` agar mengarah ke
  spreadsheet lain. Pastikan spreadsheet di-share **Anyone with the link**.
- **Interval auto-refresh**: ubah konstanta `REFRESH_INTERVAL` (default 30000 ms).
- **Daftar proyek yang dikenali**: ubah array `knownProjects` di fungsi
  `transformToStructured()` (default: `LAUTRA`, `AFD`, `TOSCA`, `Transformasi BLU`).
- **Warna brand per proyek**: ubah CSS variables `--lautra`, `--afd`, `--tosca`,
  `--blu` (beserta varian `-light` dan `-bg`) di blok `#icctf-dashboard-wrapper`.
