# Analisis Dinamika Harga Komoditas Pangan di Provinsi Lampung dan Sumatera Selatan Melalui Implementasi Pengembangan Pemrograman Fungsi R

**Tugas Besar Mata Kuliah Komputasi Statistik — Kelompok 9 · Kelas RA**  
Program Studi Sains Data, Fakultas Sains, Institut Teknologi Sumatera (ITERA) · 2026

## Anggota Kelompok 9 (Kelas RA)

* **Queenta Thifaal Nabila** (`124450059`)
* **Wielman Itolo Halawa** (`124450072`)
* **Della Ainisa Fitri** (`124450095`)
* **Djofy Prianda Banu** (`124450117`)

## Ringkasan Proyek

Penelitian ini menganalisis dinamika, disparitas antarwilayah, serta pola volatilitas harga bulanan **8 komoditas pangan strategis** (beras, bawang merah, bawang putih, daging ayam, daging sapi, gula, minyak goreng, dan telur) di **Provinsi Lampung** dan **Provinsi Sumatera Selatan** sepanjang **Januari 2020 – November 2026** (83 bulan) berdasarkan data **World Food Programme (WFP)** pada **4 kota** dan **7 pasar**. Sebanyak **4.368 observasi asli** dilengkapi menjadi panel penuh **4.648 baris** dengan **280 nilai imputasi linier (6,0%)** pada lima bulan kosong (Februari–Mei 2024 dan Januari 2026), kemudian diaudit ketimpangan antarpasar serta diuji sensitivitasnya di bawah 4 perlakuan data hilang.

Seluruh alur komputasi ditulis mandiri di **R dasar (*base R*)** tanpa paket eksternal melalui **15 fungsi kustom** (`bersihkan_wfp`, `lengkapi_bulan`, `imputasi_harga`, `hitung_cv`, `deteksi_outlier`, `perubahan_bulanan`, `agregat_wilayah`, `ema_rekursif`, `ema_iteratif`, `tambah_era`, `tandai_stale`, `deviasi_antarpasar`, `selisih_wilayah`, `imputasi_carry_forward`, `uji_sensitivitas_imputasi`), pemrograman berorientasi objek **kelas S3** (`harga_pangan_s3`) dan **kelas formal S4** (`harga_pangan`) beserta metode generik `show`, `summary`, `status`, `bandingkan`, `haluskan`, dan `plot`.

## Ringkasan Visual (Poster)

<img src="Poster_9_RA.png" alt="Poster Penelitian Kelompok 9 RA" width="100%">

## Visualisasi & Temuan Utama

### 1. Tren Rata-Rata Harga Beras per Provinsi
Harga beras di **Lampung** rata-rata **3,03% lebih rendah** (selisih **Rp406/kg**) dibandingkan **Sumatera Selatan**. Kedua provinsi mengalami lonjakan tren konsisten sejak pertengahan 2022 dari kisaran **Rp11 ribu/kg** hingga menembus **Rp16 ribu/kg** pada akhir 2026 dengan korelasi tingkat harga sangat tinggi (**r = 0,964**), meskipun korelasi perubahan bulanannya rendah (**r = 0,213**). Titik lingkaran menandai lima bulan hasil imputasi linier.

<img src="Output%20R/01_garis_beras.png" alt="Rata-rata Harga Beras per Provinsi" width="100%">

### 2. Peta Koefisien Variasi (CV) per Kota & Komoditas
Komoditas hortikultura mendominasi ketidakstabilan harga di keempat kota pengamatan, memuncak pada **bawang merah di Metro (23,8%)** dan **bawang putih di Bandar Lampung (22,4%)**, disusul **minyak goreng di Metro (22,3%)**. Sebaliknya, **daging sapi** menjadi komoditas paling stabil secara relatif di seluruh kota dengan rentang CV hanya **5,5%–6,3%**, diikuti **telur (9,0%–10,7%)**.

<img src="Output%20R/02_heatmap_cv.png" alt="Heatmap Koefisien Variasi Harga per Kota dan Komoditas" width="100%">

### 3. Dinamika Delapan Komoditas & Efek Pasar Cinde
Panel delapan komoditas memperlihatkan perbedaan pola pergerakan yang tegas: lonjakan struktural **minyak goreng** pada 2022, pergeseran level harga permanen pada **beras** dan **gula**, serta fluktuasi musiman tajam pada **bawang merah** dan **daging ayam**. Audit `deviasi_antarpasar()` dan `selisih_wilayah()` mengungkap bahwa selisih harga mencolok Lampung terhadap Sumatera Selatan pada **bawang merah (−15,8%)** dan **bawang putih (−10,7%)** sangat didorong oleh tingginya pencatatan di **Pasar Cinde (Palembang)**; saat pasar tersebut dikeluarkan, selisihnya menyempit drastis menjadi **−5,5%** dan **−1,6%**.

<img src="Output%20R/03_panel_komoditas.png" alt="Panel Harga Rata-rata Delapan Komoditas per Provinsi" width="100%">

### 4. Deteksi Pencilan Perubahan Bulanan (Bawang Putih)
Pengujian `deteksi_outlier()` menggunakan metode *z-score* ($\vert{}z\vert{} > 3$) mengidentifikasi **11 titik pencilan perubahan bulanan** di seluruh pasar, didominasi lonjakan serentak **Februari 2020 (+33,6% hingga +54,6%)**, koreksi tajam **Juni 2020 (−33,2% hingga −33,7%)**, serta lonjakan **+52,8%** di Pasar Cinde pada **Januari 2024**. Perhitungan `perubahan_bulanan()` secara ketat mengabaikan transisi dari/ke blok imputasi (pita abu-abu) agar tidak menghasilkan sinyal pencilan semu.

<img src="Output%20R/04_pencilan_bawang_putih.png" alt="Deteksi Pencilan Perubahan Bulanan Bawang Putih" width="100%">

### 5. Pemulusan Tren Rekursif (*Exponential Moving Average*)
Implementasi fungsi rekursif `ema_rekursif()` dengan faktor penghalus **α = 0,2** (terverifikasi identik terhadap versi perulangan `ema_iteratif()`) secara efektif meredam fluktuasi jangka pendek pada data beras dan menegaskan lintasan kenaikan struktural di kedua provinsi, sekaligus menjaga kesinambungan pola tren melewati periode imputasi.

<img src="Output%20R/05_ema_beras.png" alt="Harga Beras dan Pemulusan EMA Rekursif" width="100%">

### 6. Perbandingan Dua Ukuran Volatilitas (CV vs. SD Perubahan Bulanan)
Mengukur gejolak dari dua metrik menghasilkan profil risiko yang berbeda: **bawang putih** dan **bawang merah** sama-sama menempati puncak **CV harga (20,8%)**, namun secara bulanan **bawang merah** jauh lebih bergejolak (**SD 15,7%** vs. **10,3%**). Sebaliknya, **beras** mencatat CV menengah (**13,8%**) akibat tren naik jangka panjang tetapi paling tenang secara bulanan (**SD 1,6%**), sedangkan **daging ayam** memiliki CV relatif rendah (**10,2%**) dengan ayunan bulanan tinggi (**SD 9,4%**).

<img src="Output%20R/06_volatilitas.png" alt="Perbandingan CV Harga dan SD Perubahan Bulanan" width="100%">

## Kesimpulan

Pengembangan fungsi modular dan arsitektur **kelas S4 `harga_pangan`** pada R dasar terbukti menghasilkan alur analisis harga pangan yang tervalidasi, terstruktur, dan sepenuhnya dapat direplikasi (*reproducible*). Secara substansi, volatilitas harga di Lampung dan Sumatera Selatan terpusat pada komoditas hortikultura (**bawang merah** dan **bawang putih**), sementara **daging sapi** paling stabil secara keseluruhan dan **beras** paling landai perubahan bulanannya. Uji sensitivitas (`uji_sensitivitas_imputasi()`) memastikan bahwa perbedaan metode penanganan 5 bulan data hilang hanya menggeser selisih harga antarprovinsi maksimal **0,7 poin persentase**, sehingga seluruh kesimpulan utama tetap konsisten.

## Struktur Repositori

```text
TugasBesar_KOMSTAT_kel.9/
├── Output R/                         # 6 grafik luaran analisis R (300 DPI)
│   ├── 01_garis_beras.png
│   ├── 02_heatmap_cv.png
│   ├── 03_panel_komoditas.png
│   ├── 04_pencilan_bawang_putih.png
│   ├── 05_ema_beras.png
│   └── 06_volatilitas.png
├── Dataset_9_RA.csv                  # Dataset bersih harga pangan WFP (4.368 baris)
├── Laporan_9_RA.docx                 # Laporan lengkap Tugas Besar Komputasi Statistik
├── PPT_9_RA.pdf                      # Salindia presentasi Kelompok 9 RA
├── Poster_9_RA.pdf                   # Poster penelitian (format PDF untuk pengumpulan)
├── Poster_9_RA.png                   # Poster penelitian (format PNG untuk tampilan README)
├── Video_9_RA.mov                    # Video pemaparan Tugas Besar
├── codeR_9_RA.Rmd                    # Kode lengkap R Markdown (15 fungsi + kelas S3/S4)
└── README.md                         # Dokumentasi utama repositori
