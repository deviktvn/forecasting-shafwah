Demand Forecasting Shafwah POS

Salon Muslimah Shafwah mencatat transaksi secara manual di buku kas, sehingga
pemilik sulit memprediksi kebutuhan layanan per kategori. Model ini memprediksi
jumlah item harian untuk 5 kategori layanan (PAKET, Perawatan Badan, Perawatan
Facial Acne, Perawatan Facial Brightening & Anti Aging, Perawatan Rambut)
berdasarkan data historis 16 Juni–31 Oktober 2026.

Prediksi dipakai untuk perencanaan jadwal stylist, persiapan bahan treatment,
dan antisipasi permintaan layanan.

Sumber Data
- `demand_harian_kategori.csv` — 690 baris (138 hari × 5 kategori), kolom:
  `tanggal`, `kategori_layanan`, `jumlah_item`, `omzet`, `is_weekend`, `split`.
- `agregat_harian.csv` — 184 baris (1 Mei–31 Okt 2026), data agregat harian.

Periode demand yang dipakai untuk modeling: 16 Jun–31 Okt 2026 (138 hari)
karena periode sebelumnya masih berupa input buku lama tanpa nama layanan.

Statistik demand per kategori:
| Kategori | Mean | Proporsi Hari Bernilai Nol |
|---|---:|---:|
| Perawatan Rambut | 13,27 | 0,0% |
| Perawatan Badan | 2,62 | 8,7% |
| Facial Brightening & Anti Aging | 2,30 | 11,6% |
| Facial Acne | 0,84 | 42,0% |
| PAKET | 0,78 | 47,8% |

Kategori PAKET dan Facial Acne memiliki proporsi hari bernilai nol yang tinggi
sehingga tergolong berkepadatan rendah dengan pola permintaan intermiten.

Library yang Digunakan
| Library | Versi | Kegunaan |
|---|---|---|
| pandas | 2.2.2 | Load & manipulasi data |
| numpy | 1.26.4 | Komputasi numerik |
| prophet | 1.1.6 | Model forecasting time series |
| scikit-learn | 1.5.0 | Random Forest, metrik MAE/RMSE |
| lightgbm | 4.3.0 | Model gradient boosting |
| matplotlib | 3.9.0 | Visualisasi |
| seaborn | 0.13.2 | Visualisasi |

Struktur Notebook
File: `forecast-shafwah.ipynb`

1. Install & import library.
2. Load data + validasi grid (690 baris, tanpa missing value).
3. Statistik deskriptif & proporsi hari bernilai nol per kategori.
4. Visualisasi time series dengan batas train/test (540/150).
5. Modeling & evaluasi MAE, RMSE, MAPE, sMAPE dengan membandingkan 3 model (Random Forest, Prophet, LightGBM)
6. Prediksi 7 hari ke depan dengan model terpilih (Random Forest).

Hasil Evaluasi Model
Evaluasi pada data test (30 hari terakhir per kategori, split berbasis waktu):

| Model | MAE | RMSE | MAPE (%) | sMAPE (%) |
|---|---:|---:|---:|---:|
| Prophet | 1.34 | 1.66 | 42.51 | 76.03 |
| RandomForest | 1.37 | 1.70 | 38.99 | 75.05 |
| LightGBM | 1.42 | 1.76 | 41.10 | 79.29 |

Model terpilih: Random Forest

Alasan pemilihan:
- MAPE (38,99%) dan sMAPE (75,05%) terendah di antara ketiga model.
- Lebih baik menangani kategori berkepadatan rendah dengan proporsi hari
  bernilai nol tinggi (PAKET 47,8%; Facial Acne 42,0%).
- MAE/RMSE kompetitif dan hanya berselisih tipis dari Prophet (1,34/1,66).

Prediksi 7 Hari ke Depan
Model Random Forest memprediksi jumlah item harian 1–7 Nov 2026 per kategori,
beserta rentang ketidakpastian 80%.

Grafik: `forecast_rf_7hari.png`

Ringkasan prediksi per kategori (rata-rata 7 hari):
- Perawatan Rambut: tertinggi, 11–19 item/hari.
- Perawatan Badan: 2–4 item/hari.
- Facial Brightening & Anti Aging: 2–3 item/hari.
- Facial Acne: ±1 item/hari.
- PAKET: ±1 item/hari (paling rendah kepadatannya).