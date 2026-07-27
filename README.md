# Prediksi Keuntungan Penjualan Menggunakan Regresi Linear Berganda

Link Repository: https://github.com/<username>/<nama-repo>

## Deskripsi

Repository ini merupakan lampiran skripsi/tugas akhir yang berisi implementasi model **Regresi Linear Berganda** untuk memprediksi keuntungan penjualan bulanan berdasarkan Total Harga Jual (X1) dan Total Harga Dasar (X2).

## Struktur Repository

- `Dataset/` : Data mentah dan data hasil preprocessing (`data_penjualan.csv`, `data_bersih.csv`, `data_bersih.xlsx`)
- `Preprocessing/` : Notebook praproses data (pembersihan data, standarisasi format tanggal & angka)
- `Regresi_Linear_Berganda/` : Notebook pemodelan, evaluasi, dan prediksi menggunakan Regresi Linear Berganda

## Deskripsi Eksperimen

Penelitian ini menggunakan data penjualan bulanan periode **Januari 2019 – Desember 2025** (84 bulan) untuk membangun model prediksi keuntungan dengan tahapan sebagai berikut:

1. **Preprocessing Data**
   - Pengecekan dan pembersihan nilai hilang/baris tidak valid
   - Standarisasi format tanggal (nama bulan Indonesia & Inggris → `datetime`)
   - Konversi kolom angka (format ribuan) ke tipe numerik
   - Pengurutan data secara kronologis

2. **Pemodelan Regresi Linear Berganda**
   - Eksplorasi data (statistik deskriptif, tren, histogram, korelasi, visualisasi 3D)
   - Pembagian data berbasis waktu: data latih (2019–2024) dan data uji (2025)
   - Pelatihan model: `Y = β0 + β1X1 + β2X2`
   - Evaluasi model menggunakan MAE, MSE, RMSE, dan MAPE
   - Prediksi keuntungan untuk 12 bulan tahun 2026

### Hasil Evaluasi Model

| Metrik | Nilai |
|---|---|
| MAE  | 1.635 |
| MSE  | 27.218.700 |
| RMSE | 5.217 |
| MAPE | 0,00383% |

Berdasarkan kriteria Lewis (1982), MAPE sebesar 0,00383% tergolong **sangat akurat (highly accurate)**.

## Catatan

Repository ini difokuskan pada dokumentasi kode implementasi penelitian.
Hasil eksperimen, analisis, dan pembahasan lengkap disajikan pada laporan skripsi/tugas akhir.
