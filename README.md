# Analisis Dinamika Harga Komoditas Pangan di Provinsi Lampung dan Sumatera Selatan Melalui Implementasi Pengembangan Pemrograman Fungsi R

<p align="center">
  <img src="images/poster.png" alt="Poster Tugas Besar Komputasi Statistika Kelompok 9" width="80%">
</p>

---

## Pengenalan dan Latar Belakang

Repositori ini merupakan dokumentasi resmi **Tugas Besar Mata Kuliah Komputasi Statistika**, Program Studi Sains Data, Institut Teknologi Sumatera (ITERA). Proyek ini berfokus pada analisis dinamika, pola tren, serta tingkat fluktuasi harga berbagai komoditas pangan strategis di **Provinsi Lampung** dan **Provinsi Sumatera Selatan**.

Stabilitas harga komoditas pangan merupakan salah satu indikator penting dalam menjaga daya beli masyarakat dan ketahanan pangan regional. Perbedaan karakteristik geografis, jalur distribusi, serta musim panen antara Provinsi Lampung dan Sumatera Selatan sering kali memicu disparitas dan volatilitas harga yang beragam pada tiap komoditas. 

Untuk menjawab kebutuhan analisis yang cepat, konsisten, dan dapat direplikasi (*reproducible*), proyek ini menerapkan pendekatan **pengembangan pemrograman fungsi kustom (*custom functions*) menggunakan bahasa pemrograman R**. Dengan pendekatan ini, seluruh alur kerja mulai dari prapemrosesan data (*data wrangling*), perhitungan metrik statistik, hingga pembuatan visualisasi dilakukan secara otomatis dan terstruktur.

### Tujuan Penelitian
1. Mengembangkan fungsi kustom pada bahasa R untuk mengotomatisasi proses pembersihan data, perhitungan statistik deskriptif, dan analisis volatilitas harga pangan.
2. Mengidentifikasi pola pergerakan (tren) dan tingkat fluktuasi harga komoditas pangan di Provinsi Lampung dan Provinsi Sumatera Selatan.
3. Membandingkan karakteristik serta disparitas harga rata-rata antar kedua provinsi sebagai dasar pemahaman dinamika pasar regional.

---

## Informasi Kelompok

* **Mata Kuliah:** Komputasi Statistika
* **Program Studi:** Sains Data, Institut Teknologi Sumatera (ITERA)
* **Kelas:** RA
* **Kelompok:** 9
* **Tahun Ajaran:** 2026/2027 Ganjil

| No | Nama Lengkap | NIM | Peran / Kontribusi |
| :-: | :--- | :---: | :--- |
| 1 | Djofy Prianda Banu | `[Isi NIM]` | `[Misal: Pengembangan Fungsi R & Analisis]` |
| 2 | Queenta `[Nama Lengkap]` | `124450059` | `[Misal: Prapemrosesan Data & Visualisasi]` |
| 3 | Della `[Nama Lengkap]` | `124450095` | `[Misal: Penyusunan Laporan & Dokumentasi]` |
| 4 | `[Nama Anggota 4]` | `[Isi NIM]` | `[Isi Peran]` |
| 5 | `[Nama Anggota 5]` | `[Isi NIM]` | `[Isi Peran]` |

---

## Metodologi dan Implementasi Fungsi R

Seluruh analisis pada `Dataset_9_RA.csv` dijalankan melalui dokumen R Markdown (`codeR_9_RA.Rmd`) dengan tahapan komputasi sebagai berikut:

1. **Prapemrosesan Data (*Data Wrangling*):** Standardisasi format tanggal, penanganan nilai hilang (*missing values*), serta penyaringan komoditas dan wilayah (Lampung dan Sumatera Selatan).
2. **Pengembangan Fungsi Statistik Deskriptif:** Pembuatan fungsi R untuk menghitung rata-rata (*mean*), nilai tengah (*median*), nilai minimum-maksimum, standar deviasi, serta koefisien variasi (*coefficient of variation*) sebagai ukuran volatilitas harga.
3. **Pengembangan Fungsi Visualisasi Otomatis:** Pembuatan fungsi berbasis `ggplot2` untuk menghasilkan grafik deret waktu (*time-series*), distribusi harga (*boxplot*), dan perbandingan antarprovinsi secara seragam tanpa penulisan ulang skrip manual.

---

## Cuplikan dan Preview Output

Berikut adalah pratinjau hasil visualisasi dan ringkasan luaran utama yang dihasilkan dari eksekusi pemrograman fungsi R:

### 1. Tren Pergerakan Harga Komoditas Pangan
<p align="center">
  <img src="images/output_tren_harga.png" alt="Grafik Tren Pergerakan Harga Komoditas Pangan" width="85%">
</p>
<p align="center"><em>Gambar 1. Grafik deret waktu pergerakan harga komoditas pangan di Provinsi Lampung dan Sumatera Selatan.</em></p>

### 2. Perbandingan Harga Rata-Rata Antarprovinsi
<p align="center">
  <img src="images/output_perbandingan_provinsi.png" alt="Grafik Perbandingan Harga Antarprovinsi" width="85%">
</p>
<p align="center"><em>Gambar 2. Perbandingan distribusi dan rata-rata harga komoditas antara Provinsi Lampung dan Sumatera Selatan.</em></p>

### 3. Ringkasan Statistik Deskriptif dan Volatilitas
<p align="center">
  <img src="images/output_statistik_deskriptif.png" alt="Tabel Output Statistik Deskriptif di R" width="85%">
</p>
<p align="center"><em>Gambar 3. Cuplikan hasil keluaran fungsi statistik deskriptif dan tingkat volatilitas harga pada R.</em></p>

---

## Pembahasan Singkat Output

Berdasarkan hasil eksekusi fungsi R terhadap `Dataset_9_RA.csv` dan pratinjau visualisasi di atas, diperoleh beberapa temuan utama:

* **Dinamika dan Pola Tren Harga:** `[Uraikan secara ringkas komoditas apa yang menunjukkan tren kenaikan paling tajam atau penurunan signifikan selama periode pengamatan di kedua provinsi.]`
* **Analisis Volatilitas Harga:** `[Jelaskan komoditas mana yang memiliki nilai standar deviasi atau koefisien variasi tertinggi (paling fluktuatif, misalnya cabai/bawang) serta komoditas mana yang harganya cenderung paling stabil (misalnya beras/gula).]`
* **Perbandingan Lampung dan Sumatera Selatan:** `[Jelaskan perbedaan umum tingkat harga antara Provinsi Lampung dan Sumatera Selatan—misalnya provinsi mana yang cenderung memiliki harga rata-rata lebih tinggi pada komoditas tertentu serta dugaan faktor penyebabnya seperti biaya distribusi atau pasokan lokal.]`
* **Efektivitas Pemrograman Fungsi R:** Penggunaan fungsi kustom terbukti menyederhanakan proses analisis multikomoditas. Perubahan parameter wilayah atau jenis komoditas dapat dilakukan dengan cepat, menjaga konsistensi format grafik, serta meminimalkan risiko kesalahan komputasi manual.

---

## Kesimpulan

Implementasi pengembangan pemrograman fungsi pada bahasa R berhasil memetakan dinamika harga komoditas pangan di Provinsi Lampung dan Sumatera Selatan secara sistematis, terukur, dan mudah direplikasi. Dari sisi substansi data, `[tambahkan 1–2 kalimat kesimpulan utama mengenai komoditas paling fluktuatif dan perbandingan harga kedua provinsi]`. Hasil pemetaan ini diharapkan dapat menjadi gambaran awal dalam memantau stabilitas harga pangan di wilayah Sumatera bagian selatan.

---

## Struktur Folder Repositori

```text
TugasBesar_KOMSTAT_kel.9/
├── images/
│   ├── poster.png                       # Versi gambar dari Poster_9_RA.pdf untuk preview
│   ├── output_tren_harga.png            # Preview grafik tren harga dari R
│   ├── output_perbandingan_provinsi.png # Preview grafik perbandingan antarprovinsi
│   └── output_statistik_deskriptif.png  # Preview tabel/output statistik dari R
├── Dataset_9_RA.csv                     # Dataset harga komoditas pangan Lampung & Sumsel
├── Laporan_9_RA.docx                    # Laporan lengkap Tugas Besar Komputasi Statistika
├── PPT_9_RA.pdf                         # Salindia presentasi hasil analisis
├── Poster_9_RA.pdf                      # Poster infografis penelitian (format PDF)
├── README.md                            # Dokumentasi utama repositori (tampil di portofolio)
├── Video_9_RA.mov                       # Video pemaparan Tugas Besar Kelompok 9
└── codeR_9_RA.Rmd                       # Source code R Markdown (fungsi R, analisis, & visualisasi)
