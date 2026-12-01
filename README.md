# Transformasi Data Event Budaya Bali

Praktikum **Pertemuan 9 — Transformasi Data** (BIFP-243 Akuisisi dan Manajemen Data, Program Studi Informatika INSTIKI).

Proyek ini mengubah data transaksi tiket event budaya Bali yang sudah bersih menjadi data yang **siap dianalisis**: kategori diseragamkan, tanggal berformat campuran dibaca dengan benar, teks komentar dirapikan, dan fitur turunan ditambahkan. Seluruh keputusan transformasi didokumentasikan agar dapat **diulang dan diaudit**.

> Dataset yang dipakai adalah **data contoh fiktif** untuk keperluan praktikum dan tidak memuat data pribadi.

---

## Daftar Isi
- [Tujuan](#tujuan)
- [Dataset](#dataset)
- [Struktur Folder](#struktur-folder)
- [Cara Menjalankan](#cara-menjalankan)
- [Alur Transformasi](#alur-transformasi)
- [Hasil Utama](#hasil-utama)
- [Berkas Keluaran](#berkas-keluaran)
- [Fitur Turunan](#fitur-turunan)
- [Catatan dan Keterbatasan](#catatan-dan-keterbatasan)
- [Persyaratan](#persyaratan)
- [Penulis](#penulis)

---

## Tujuan

1. Mentransformasi data bersih menjadi bentuk yang siap dianalisis.
2. Menormalisasi kategori dengan **mapping eksplisit**, mem-parsing tanggal, dan merapikan teks.
3. Membuat fitur turunan, mengubah format **wide ↔ long**, dan melakukan **scaling**.
4. Mendokumentasikan setiap transformasi dalam berkas JSON.

Sub-CPMK: *SubCPMK-243-06-17-03* — mentransformasi data (normalisasi kategori, parsing tanggal, text normalization, derived feature).

## Dataset

**Berkas:** `event_budaya_bersih.csv` · **Ukuran:** 150 baris × 10 kolom · **Rentang tanggal:** 1 Maret – 26 Agustus 2026

| Kolom | Isi | Masalah yang ditangani |
|---|---|---|
| `id_tiket` | kode unik transaksi | — |
| `tanggal_event` | tanggal transaksi/event | bertipe teks, **format campuran** (`2026-08-01` dan `05/03/2026`) |
| `nama_event` | 5 event (Pesta Kesenian Bali, Ubud Writers Festival, dll.) | sudah konsisten |
| `kabupaten` | Denpasar, Gianyar, Badung | sudah konsisten |
| `jenis_tiket` | Reguler / VIP / Pelajar | 8 ejaan berbeda (`vip `, `REGULER`, `Student`, ...) |
| `asal_pengunjung` | Domestik / Mancanegara | 6 ejaan berbeda (`WNA`, `Turis Asing`, `lokal`, ...) |
| `jumlah_tiket` | 1–8 tiket per transaksi | bahan fitur turunan |
| `harga_satuan` | Rp50.000 – Rp250.000 | bahan fitur turunan dan scaling |
| `durasi_menit` | 50–237 menit | bahan fitur turunan |
| `komentar` | teks bebas (5 kalimat unik) | huruf campur, tanda baca, emotikon, spasi berlebih |

## Struktur Folder

```
.
├── notebooks/
│   └── Pertemuan09_Transformasi_Data_Event_Budaya.ipynb   # notebook utama
├── data/
│   ├── raw/                  # data mentah (read-only, tidak disentuh)
│   ├── interim/
│   │   └── event_budaya_bersih.csv                        # masukan
│   └── processed/            # keluaran data hasil transformasi
├── docs/                     # dokumentasi transformasi (JSON)
├── reports/
│   └── figures/              # grafik hasil
└── README.md
```

Folder `data/interim`, `data/processed`, `docs`, dan `reports/figures` dibuat otomatis oleh notebook jika belum ada.

## Cara Menjalankan

### Google Colab (disarankan)
1. Buka [Google Colab](https://colab.research.google.com), lalu **File → Upload notebook** dan pilih `Pertemuan09_Transformasi_Data_Event_Budaya.ipynb`.
2. Klik **Runtime → Run all**.
3. Saat sel *Langkah 1b* berjalan, klik **Choose Files** dan pilih `event_budaya_bersih.csv`.
4. Jalankan sel opsional di akhir notebook untuk mengunduh semua hasil sebagai `hasil_modul09.zip`.

> Folder `/content` di Colab bersifat sementara. Unduh hasilnya sebelum sesi berakhir.

### Lokal (Jupyter / VS Code)
1. Pasang pustaka yang dibutuhkan (lihat [Persyaratan](#persyaratan)).
2. Letakkan `event_budaya_bersih.csv` di `data/interim/`.
3. Jalankan notebook dari folder proyek atau dari folder `notebooks/`. Lokasi proyek terdeteksi otomatis.

## Alur Transformasi

| Langkah | Isi | Teknik utama |
|---|---|---|
| 1. Persiapan | Import pustaka, membuat struktur folder, memuat data | `pathlib`, `read_csv` |
| 2. Normalisasi kategori | Mapping eksplisit untuk `jenis_tiket` dan `asal_pengunjung`, kolom `_raw` untuk audit, label `Tidak Diketahui` untuk nilai tak dikenal | `strip().map().fillna()`, `crosstab`, `category` |
| 3. Parsing tanggal | Dua format digabung, komponen waktu, fitur musim dan hari libur | `to_datetime(errors="coerce")`, `.dt.*` |
| 4. Normalisasi teks | Case folding, buang tanda baca dan stopword, penanda emotikon | `re.sub`, `apply` |
| 5. Fitur turunan | 12 fitur beserta alasannya, grafik tren 7 hari | `pd.cut`, `rolling("7D")`, `diff`, `cumsum` |
| 6. Reshape | Wide ↔ long dengan pembuktian total konsisten | `pivot_table`, `melt`, `assert` |
| 7. Scaling | Min-max vs z-score pada kolom `pendapatan` | rumus manual, parameter ke JSON |
| 8. Etika | Pengecekan risiko re-identifikasi dengan k-anonymity | `groupby().size().min()` |
| 9. Penyimpanan | CSV, Parquet (opsional), catatan transformasi | `to_csv`, `to_parquet`, `json.dump` |

Setiap sel kode di notebook dilengkapi penjelasan dan interpretasi hasil dalam Bahasa Indonesia.

## Hasil Utama

- **Kategori diseragamkan:** `jenis_tiket` dari 8 ejaan menjadi 3 (Reguler 60, Pelajar 50, VIP 40); `asal_pengunjung` dari 6 ejaan menjadi 2 (Mancanegara 83, Domestik 67).
- **Tanggal:** 101 baris berformat ISO dan 49 baris berformat `dd/mm/yyyy` berhasil diparse seluruhnya (0 `NaT`).
- **Kolom:** dari 10 kolom awal menjadi 36 kolom, termasuk 12 fitur turunan.
- **Reshape:** tabel wide (5×2) dan long (10×3) memiliki total yang sama, yaitu **643 tiket**.
- **Scaling:** untuk `pendapatan` yang sebarannya miring dan memiliki outlier, **z-score lebih sesuai** daripada min-max.
- **k-anonymity:** nilai k tetap 1 pada semua tingkat generalisasi (tanggal, minggu, bulan). Kelompok yang unik turun dari 140/145 (tanggal) menjadi 11/54 (bulan).

## Berkas Keluaran

| Berkas | Isi |
|---|---|
| `data/processed/event_budaya_transformed.csv` | tabel utama hasil transformasi (150 baris × 36 kolom) |
| `data/processed/event_budaya_transformed.parquet` | versi Parquet yang mempertahankan tipe data (dibuat jika `pyarrow` tersedia) |
| `data/processed/tiket_event_wide.csv` | total tiket per event × asal pengunjung (format wide) |
| `data/processed/tiket_event_long.csv` | data yang sama dalam format long |
| `docs/mapping_kategori.json` | mapping kategori beserta aturan pra-proses dan nilai tak dikenal |
| `docs/scaler_params.json` | parameter scaling (min, max, mean, std) agar bisa dipakai ulang |
| `docs/catatan_transformasi.json` | waktu, sumber, jumlah baris/kolom, kolom baru, dan langkah transformasi |
| `reports/figures/tren_tiket_ma7.png` | grafik jumlah tiket dan rata-rata 7 hari |
| `reports/figures/perbandingan_scaling.png` | perbandingan sebaran data asli, min-max, dan z-score |

## Fitur Turunan

| Fitur | Teknik | Alasan |
|---|---|---|
| `pendapatan` | perkalian | nilai transaksi = jumlah tiket × harga satuan |
| `pendapatan_per_menit` | rasio | membandingkan nilai ekonomi per menit pertunjukan |
| `segmen_pesanan` | binning | mengelompokkan ukuran pesanan (kecil/sedang/besar) |
| `segmen_durasi` | binning | membandingkan event singkat dan panjang |
| `tiket_ma7` | rolling mean 7 hari | meredam fluktuasi, melihat tren mingguan |
| `delta_tiket` | selisih (`diff`) | mendeteksi lonjakan atau penurunan antar transaksi |
| `jeda_hari` | selisih tanggal | jarak hari antar transaksi berurutan |
| `pendapatan_kumulatif_event` | `cumsum` per grup | akumulasi omzet tiap event |
| `akhir_pekan` | komponen tanggal | pola hari kerja vs akhir pekan |
| `high_season` | musim | musim liburan Bali (Juli–Agustus, Desember) |
| `hari_libur` | kalender | transaksi pada hari libur nasional |
| `ada_emotikon_sedih` | flag teks | menyimpan sentimen negatif yang hilang saat normalisasi teks |

## Catatan dan Keterbatasan

- **Kualitas data:** `harga_satuan` tidak konsisten dengan `jenis_tiket` (misalnya ada tiket Pelajar seharga Rp250.000 dan VIP seharga Rp50.000). Pada data nyata, temuan ini perlu dikonfirmasi ke pemilik data sebelum `pendapatan` dipakai untuk kesimpulan bisnis.
- **Hari libur:** daftar libur nasional disusun dari SKB 3 Menteri tentang Hari Libur Nasional 2026 dan hanya memuat hari libur nasional (bukan cuti bersama). Periksa kembali dengan SKB resmi. Hari raya Bali seperti Galungan dan Kuningan belum dimasukkan dan dapat ditambahkan dari kalender resmi.
- **Stopword:** daftar stopword disesuaikan untuk latihan ini. Kata seperti "kurang" sengaja dipertahankan karena membalik makna, sedangkan "tapi" dan "sekali" terhapus. Untuk analisis sentimen, daftar ini sebaiknya ditinjau ulang.
- **Data leakage:** pada pemodelan, parameter scaling harus dihitung dari data latih saja, lalu dipakai untuk data uji dan data baru.
- **Privasi:** dataset ini tidak memuat data pribadi. Pada data sungguhan, pertimbangkan generalisasi dan agregasi sebelum data dibagikan (UU No. 27 Tahun 2022 tentang Pelindungan Data Pribadi).

## Persyaratan

- Python 3.10 atau lebih baru
- `pandas`, `numpy`, `matplotlib`
- `pyarrow` (opsional, untuk berkas Parquet; sudah tersedia di Google Colab)

Notebook diuji dengan pandas 3.0.6 dan numpy 2.5.4.

```bash
pip install pandas numpy matplotlib pyarrow
```

## Penulis

Nama: ........................
NIM: ........................
Kelas: ........................

Mata kuliah BIFP-243 Akuisisi dan Manajemen Data · Program Studi Informatika INSTIKI
