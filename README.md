# Analisis Dinamika dan Volatilitas Harga Pangan di Provinsi Lampung dan Sumatera Selatan (2020–2026)

![Poster Penelitian](Poster_9_RA.png)

> **Catatan:** Sesuaikan nama file gambar poster di atas (misalnya `Poster_9_RA.png` atau `Poster_9_RA.jpg`) dengan nama file poster yang ada di repositori ini.

---

## Informasi Kelompok

* **Mata Kuliah:** Komputasi Statistika (RA)
* **Program Studi:** Sains Data — Institut Teknologi Sumatera (ITERA)
* **Kelompok:** 9
* **Tahun Ajaran:** 2026/2027 Ganjil

| No | Nama Lengkap | NIM | Peran / Kontribusi |
| :-: | :--- | :---: | :--- |
| 1 | Djofy Prianda Banu | `[Isi NIM]` | Pengembangan Arsitektur Fungsi R, Kelas S4 & Analisis |
| 2 | Queenta `[Nama Lengkap]` | `124450059` | Prapemrosesan Data, Imputasi & Visualisasi |
| 3 | Della `[Nama Lengkap]` | `124450095` | Penyusunan Laporan, Poster & Dokumentasi Repositori |
| 4 | `[Nama Anggota 4]` | `[Isi NIM]` | Audit Data & Pengujian Validasi |
| 5 | `[Nama Anggota 5]` | `[Isi NIM]` | Analisis Sensitivitas & Sintesis Hasil |

---

## Ringkasan Proyek dan Dataset

Proyek ini mengembangkan paket fungsi R terstruktur berbasis pemrograman berorientasi objek (**kelas S4 `harga_pangan`**) untuk menganalisis dinamika harga eceran delapan komoditas pangan strategis di **Provinsi Lampung** dan **Provinsi Sumatera Selatan** pada periode **Januari 2020 – November 2026**.

* **Sumber Data:** World Food Programme (WFP) — *Indonesia Food Prices* (`Dataset_9_RA.csv`)
* **Cakupan Observasi:** 4.368 baris data asli yang dilengkapi menjadi **4.648 baris** panel bulanan penuh (280 titik observasi kosong pada periode Februari–Mei 2024 dan Januari 2026 diisi menggunakan interpolasi linier)
* **Cakupan Wilayah:**
  * **Lampung:** Bandar Lampung (*Pasar Smep*, *Pasar Tugu*), Metro (*Pasar Kopindo*, *Pasar Tejo Agung 24*)
  * **Sumatera Selatan:** Lubuklinggau (*Pasar Inpres Lubuklinggau*), Palembang (*Pasar Cinde*, *Pasar Lemabang*)
* **Delapan Komoditas Pangan:** Beras (*Rice, medium quality*), Bawang Merah (*Onions, shallot, medium*), Bawang Putih (*Garlic, medium*), Daging Ayam (*Meat, chicken*), Daging Sapi (*Meat, beef, first quality*), Gula Pasir (*Sugar, local*), Minyak Goreng (*Oil, vegetable*), dan Telur Ayam (*Eggs*)

---

## Struktur Repositori

```text
TugasBesar_KOMSTAT_kel.9/
├── Dataset_9_RA.csv                  # Dataset harga pangan bersih (4.368 baris, 12 kolom)
├── codeR_9_RA.Rmd                    # Kode lengkap R Markdown (15 fungsi + kelas S4 + pengujian)
├── Poster_9_RA.pdf                   # Poster hasil penelitian Kelompok 9 RA
├── Output R/                         # Hasil ekspor grafik resolusi tinggi (300 DPI)
│   ├── 01_garis_beras.png
│   ├── 02_heatmap_cv.png
│   ├── 03_panel_komoditas.png
│   ├── 04_pencilan_bawang_putih.png
│   ├── 05_ema_beras.png
│   └── 06_volatilitas.png
└── README.md                         # Dokumentasi utama proyek
