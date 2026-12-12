# Sumber data

## Dataset mentah

| | |
|---|---|
| Nama | US Accidents (2016 - 2023) |
| Penyedia | Sobhan Moosavi dkk., dipublikasikan di Kaggle |
| Tautan | https://www.kaggle.com/datasets/sobhanmoosavi/us-accidents |
| Berkas | `US_Accidents_March23.csv` (sekitar 3 GB) |
| Ukuran | 7.728.394 baris, 46 kolom, 49 negara bagian AS |
| Periode | Februari 2016 - Maret 2023 |
| Lisensi | CC BY-NC-SA 4.0 |
| Target | `Severity` 1-4 (dampak terhadap arus lalu lintas; 1 = paling ringan) |

Dataset mentah **tidak disertakan** di repositori ini karena ukurannya besar. Cara mendapatkannya:

1. Buka tautan Kaggle di atas, masuk akun, lalu klik **Download**.
2. Ekstrak arsipnya dan ambil `US_Accidents_March23.csv`.
3. Unggah ke root Google Drive (`MyDrive/US_Accidents_March23.csv`).

Rujukan:
- S. Moosavi, M. H. Samavatian, S. Parthasarathy, dan R. Ramnath, "A Countrywide Traffic Accident Dataset," arXiv:1906.05409, 2019.
- S. Moosavi, M. H. Samavatian, S. Parthasarathy, R. Teodorescu, dan R. Ramnath, "Accident Risk Prediction based on Heterogeneous Sparse Data: New Dataset and Insights," Proc. 27th ACM SIGSPATIAL, 2019.

## Isi folder `dashboard/`

Sebelas CSV hasil `notebooks/02_dashboard_prep.ipynb`. Semuanya berupa data agregat atau sampel kecil, sehingga ringan dan aman dibagikan. File-file ini juga menjadi sumber data dasbor Tableau.

| Berkas | Isi |
|---|---|
| `per_state.csv` | Jumlah kecelakaan per negara bagian dan Severity (seluruh data) |
| `peta_grid.csv` | Jumlah dan % parah per kotak grid 0,1° × 0,1° |
| `peta_titik_sampel.csv` | Sampel maks. 25.000 kecelakaan per Severity, dengan `Bobot_Sampel` |
| `waktu.csv` | Jumlah per tahun, bulan, hari, jam, dan Severity |
| `cuaca.csv` | Jumlah per kondisi cuaca (20 teratas + Lainnya) dan Severity |
| `kondisi_jalan.csv` | Jumlah per fitur jalan (ada/tidak) dan Severity |
| `metrik_model.csv` | Metrik semua model dan skenario (format panjang) |
| `confusion_matrix.csv` | Confusion matrix ketiga model (dengan penanganan) |
| `feature_importance.csv` | Importance fitur ketiga model |
| `prediksi_per_state.csv` | Jumlah prediksi benar XGBoost per negara bagian dan Severity aktual |
| `prediksi_titik.csv` | Sampel maks. 10.000 prediksi XGBoost per kelas, dengan lokasi |
