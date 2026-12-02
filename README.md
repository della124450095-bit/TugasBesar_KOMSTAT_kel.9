# Analisis Dinamika Harga Komoditas Pangan di Provinsi Lampung dan Sumatera Selatan Melalui Implementasi Pengembangan Pemrograman Fungsi R

> **Tugas Besar Komputasi Statistik (`SD-2531003`) — Kelas RA**  
> Program Studi Sains Data, Fakultas Sains, Institut Teknologi Sumatera (ITERA) — 2026

---

## Informasi Kelompok 9 (RA)

| No | Nama Lengkap | NIM |
| :-: | :--- | :---: |
| 1 | **Queenta Thifaal Nabila** | `124450059` |
| 2 | **Wielman Itolo Halawa** | `124450072` |
| 3 | **Della Ainisa Fitri** | `124450095` |
| 4 | **Djofy Prianda Banu** | `124450117` |

**Dosen Pengampu:**
* Mika Alvionita S, S.Si., M.Si.
* Yoga Aji Sukma, S.Mat., M.Stat.
* Yustida Bellini, M.Kom.
* Linda Rassiyanti, S.Si., M.Si.

---

## Dokumen dan Luaran Proyek

Seluruh berkas luaran tugas besar tersedia langsung di repositori ini:

* **Poster Penelitian:** [Lihat / Unduh Poster (`Poster_9_RA.pdf`)](Poster_9_RA.pdf)
* **Laporan Lengkap:** [Unduh Laporan (`Laporan_9_RA.docx`)](Laporan_9_RA.docx)
* **Salindia Presentasi:** [Lihat / Unduh PPT (`PPT_9_RA.pdf`)](PPT_9_RA.pdf)
* **Video Presentasi:** [Unduh Video (`Video_9_RA.mov`)](Video_9_RA.mov)
* **Kode Sumber R:** [Buka R Markdown (`codeR_9_RA.Rmd`)](codeR_9_RA.Rmd)
* **Dataset Bersih:** [Buka Dataset CSV (`Dataset_9_RA.csv`)](Dataset_9_RA.csv)

---

## Ringkasan Penelitian

Penelitian ini mengembangkan rangkaian fungsi R modular, fungsi rekursif, serta pemrograman berorientasi objek berbasis **kelas S3 (`harga_pangan_s3`)** dan **kelas S4 (`harga_pangan`)** menggunakan R dasar (*base R*) tanpa paket tambahan untuk menganalisis dinamika harga bulanan delapan komoditas pangan di Provinsi Lampung dan Sumatera Selatan.

* **Sumber Data:** World Food Programme (WFP) — *Indonesia Food Prices* (`Dataset_9_RA.csv`)
* **Periode & Cakupan:** Januari 2020 – November 2026 (83 bulan); terdiri atas **4.368 observasi asli** yang dilengkapi menjadi **4.648 baris** panel bulanan penuh
* **Penanganan Data Hilang:** Lima bulan yang tidak tersedia pada sumber (Februari–Mei 2024 dan Januari 2026) diisi menggunakan metode interpolasi linear sebanyak **280 nilai (6,0%)**, lalu diuji sensitivitasnya terhadap tiga perlakuan lain (tanpa imputasi, median tahunan, dan *carry-forward*)
* **Wilayah Pengamatan (2 Provinsi, 4 Kota, 7 Pasar):**
  * **Lampung:** Bandar Lampung (*Pasar Smep*, *Pasar Tugu*), Metro (*Pasar Kopindo*, *Pasar Tejo Agung 24*)
  * **Sumatera Selatan:** Lubuklinggau (*Pasar Inpres Lubuklinggau*), Palembang (*Pasar Cinde*, *Pasar Lemabang*)
* **Delapan Komoditas:** Beras (*Rice, medium quality*), Bawang Merah (*Onions, shallot, medium*), Bawang Putih (*Garlic, medium*), Daging Ayam (*Meat, chicken*), Daging Sapi (*Meat, beef, first quality*), Gula Pasir (*Sugar, local*), Minyak Goreng (*Oil, vegetable*), dan Telur Ayam (*Eggs*)

---

## Struktur Repositori

```text
TugasBesar_KOMSTAT_kel.9/
├── Output R/                         # 6 grafik hasil analisis R (300 DPI)
│   ├── 01_garis_beras.png
│   ├── 02_heatmap_cv.png
│   ├── 03_panel_komoditas.png
│   ├── 04_pencilan_bawang_putih.png
│   ├── 05_ema_beras.png
│   └── 06_volatilitas.png
├── Dataset_9_RA.csv                  # Dataset harga pangan bersih (4.368 baris, 12 kolom)
├── Laporan_9_RA.docx                 # Dokumen laporan lengkap Tugas Besar
├── PPT_9_RA.pdf                      # Salindia presentasi Kelompok 9 RA
├── Poster_9_RA.pdf                   # Poster hasil penelitian Kelompok 9 RA
├── Video_9_RA.mov                    # Video pemaparan hasil
├── codeR_9_RA.Rmd                    # Kode lengkap R Markdown (15 fungsi + kelas S3/S4 + uji)
└── README.md                         # Dokumentasi repositori
