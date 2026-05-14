# Peta Sebaran Bantuan Dekranas — Tenun

Dashboard interaktif berbasis web yang memvisualisasikan sebaran bantuan Program Pendidikan Kecakapan Wirausaha (PKW) Dekranas untuk kerajinan **Tenun** di Indonesia, periode **2023 — 2025**.

## Fitur

- **Peta sebaran kab/kota** berbasis Leaflet, marker tiap kab/kota diwarnai berdasarkan rata-rata persentase peserta yang sukses merintis usaha.
- **Heatmap gradasi 3 band**: merah (0–49%), oranye (50–79%), hijau (≥ 80%). Warna semakin pekat = nilai semakin ekstrem di band-nya.
- **Filter Tahun Program** & **Kategori** (Silver / Gold) lewat dropdown.
- **Legenda interaktif** — klik salah satu band untuk filter peta + semua chart sekaligus. Tombol "Tampilkan Semua" untuk reset.
- **3 chart ringkasan** di atas peta:
  - Pie chart distribusi program per kategori
  - Top 7 Provinsi berdasarkan % Merintis Usaha
  - Top 7 Provinsi berdasarkan Jumlah Peserta Didik
- **Tooltip detail** per kab/kota: total nilai bantuan, jumlah peserta didik, jumlah merintis usaha + rata-rata persentase, jumlah belum merintis.
- **Video demo** terlampir (`video.mp4`) — bisa diputar lewat tombol "See video" di dashboard.

## Cara Pakai

1. Clone atau download repo ini.
2. Buka `index.html` di browser (Chrome / Firefox / Safari / Edge).
3. Tidak perlu server — semua aset (data, peta tiles, library) di-load via CDN atau di-embed.

## Stack

- **Leaflet 1.9.4** — interactive map
- **Chart.js 4.4** — pie & bar charts
- **CARTO Light** — basemap tiles
- Vanilla HTML/CSS/JS, no build step

## Data

Data sumber dari laporan Dekranas berisi 40 program tenun yang tersebar di 34 kab/kota di Indonesia. Data sudah ter-embed dalam `index.html` (tidak ada file eksternal).

## License

Internal use. Hubungi pemilik repo untuk izin distribusi.
