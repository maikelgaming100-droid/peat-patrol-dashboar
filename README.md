# Dashboard Petugas Lapangan — Peringatan Dini Kebakaran Gambut Sabangau

Proyek UAS Sistem Informasi Kehutanan — Program Studi Teknologi Rekayasa Perangkat Lunak, Politeknik Pertanian Negeri Samarinda.

- **Nama:** Maikel Pehaganta Sembiring
- **NIM:** H243600290 (Digit terakhir: 0)
- **Konsep Tampilan:** Dashboard Petugas Lapangan (satu layar ringkas, *mobile-first*)
- **URL Aplikasi (Vercel):** [(https://peat-patrol-dashboar-teht.vercel.app/)]

## Cara Menjalankan
1. Buka folder proyek di VS Code.
2. Pastikan `index.html` dan `sabangau_sample.csv` berada di folder yang sama.
3. Jalankan `index.html` menggunakan ekstensi **Live Server** di VS Code (atau *deploy* ke Vercel).

## Tangkapan Layar
![Tampilan Dashboard](<Cuplikan 2026-12-17 183649.png layar>)

## Ringkasan Satu Halaman
- **Metode Imputasi Terbaik:** Interpolasi Linier (RMSE [isi angka RMSE Linier] m, MAPE [isi angka MAPE Linier]%) dibandingkan Moving Average (3 hari) (RMSE [isi angka RMSE MA] m, MAPE [isi angka MAPE MA]%) — pilih metode dengan RMSE dan MAPE terkecil sesuai hasil evaluasi di aplikasi.
- **Aturan Klasifikasi Risiko (Skala 0–300):**
  - Rendah (0–75): WT > -0,25 m dan kelembapan tanah cukup basah.
  - Sedang (76–150): WT antara -0,25 m s.d. -0,40 m atau kelembapan mulai menurun.
  - Tinggi (151–225): WT melampaui ambang kritis ≤ -0,40 m dengan curah hujan minim.
  - Ekstrem (226–300): WT ≤ -0,60 m, tanah kering, dan tanpa hujan signifikan.
- **Keterbatasan:** Menggunakan penyederhanaan model linier jangka pendek pada data titik pengamatan sehingga **bukan alat peringatan resmi**.

## Sumber & Pustaka
- Dataset: 192 pengamatan harian lahan gambut Sabangau, Kalimantan Tengah (dibagikan dosen).
- Baseline: paket R `peatfr` (`github.com/mellygsIn/peatfr`), Mahdiyasa et al. (2025), Taufik et al. (2022), PP No. 57 Tahun 2016 (ambang muka air tanah -0,4 m).
- Modul acuan: Syam'ani (2025), *Pemrosesan Citra Penginderaan Jauh Berbasis Python dan Google Earth Engine, Vol. 1: Fundamentals* (ULM Press).
- Pustaka web: Chart.js v4.4.1 (CDN).
