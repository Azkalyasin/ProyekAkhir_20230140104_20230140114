# Klasifikasi Tingkat Keparahan Kecelakaan Lalu Lintas di Amerika Serikat dengan Apache Spark

Proyek akhir mata kuliah Analisis Big Data.

**Tim:** Azkal Adzkia Yassin (20230140104), Eko Ramadhan Nugroho (20230140114)

## Deskripsi proyek

Kecelakaan lalu lintas menimbulkan korban, kemacetan, dan biaya penanganan darurat. Proyek ini membangun alur big data yang mengolah dataset **US Accidents (Februari 2016 – Maret 2023)**, berisi 7.728.394 kecelakaan dan 46 kolom, dengan **Apache Spark (PySpark)** di Google Colab.

Prosess ini menghasilkan:

1. **Analisis** faktor yang berkaitan dengan keparahan kecelakaan: lokasi, waktu, cuaca, dan fitur jalan.
2. **Model klasifikasi** Severity 1–4 dengan Spark MLlib (Decision Tree, Random Forest) dan XGBoost terdistribusi.
3. **Data agregat** (11 CSV) yang menjadi sumber dasbor Tableau Public.

**Hasil utama:** model terbaik adalah XGBoost dengan penanganan imbalance.

| Metrik | Tanpa penanganan | Dengan penanganan |
|---|---|---|
| Balanced Accuracy | 0,38 | **0,72** |
| Recall Severity 4 | 0,06 | **0,65** |
| Macro F1 | 0,42 | **0,44** |
| Akurasi | 0,84 | 0,65 |

Data uji berisi 309.407 baris. Severity mengukur dampak kecelakaan terhadap arus lalu lintas, bukan tingkat cedera korban.

---

## Struktur folder

```
ProyekAkhir_20230140104_NIM2/
├── README.md
├── requirements.txt
├── notebooks/
│   ├── 01_modeling.ipynb          # baca CSV, preprocessing, split stratified, 
│   │                              # pelatihan 3 model × 2 skenario, evaluasi, tuning, 
│   └── 02_dashboard_prep.ipynb    # ekspor 11 CSV agregat untuk dasbor        # 
├── data/
│   ├── sources.md                 # sumber dataset dan cara mengunduhnya
│   └── dashboard/                 # 11 CSV hasil 02_dashboard_prep (sumber dasbor)
├── models/                        # isi us_accidents_models.zip hasil 01_modeling
│   ├── hasil_evaluasi.csv         # metrik semua model dan skenario
│   ├── confusion_*.csv            # confusion matrix tiap model
│   └── dengan_penanganan/         # PipelineModel Spark: decision_tree, random_forest,
│                                  # random_forest_tuned, xgboost
└── docs/
    ├── arsitektur_pipeline.png    # diagram arsitektur 6 tahap
    ├── gambar/                    # grafik hasil (metrik, confusion matrix, feature importance, tren)
    ├── screenshot/                # tangkapan layar dasbor Tableau
```

---

## Dependensi

| Komponen | Versi |
|---|---|
| Lingkungan | Google Colab (Python 3), RAM driver Spark 8 GB |
| Apache Spark (PySpark) | 4.0.5 |
| XGBoost (`xgboost.spark`) | 3.4.1 |
| pandas, NumPy, Matplotlib, Seaborn | bawaan Colab |
| Penyimpanan | Google Drive |
| Dasbor | Tableau Public; dasbor web memakai Leaflet 1.9.4 dan Chart.js dari CDN |

Di Colab, jalankan sel berikut sekali di awal setiap notebook bila versi PySpark atau XGBoost belum sesuai:

```python
!pip install -q pyspark==4.0.5 xgboost==3.4.1
```

---

## Langkah menjalankan

### 0. Siapkan data
1. Unduh `US_Accidents_March23.csv` dari Kaggle. Rinciannya ada di [`data/sources.md`](data/sources.md).
2. Unggah ke **root My Drive**, sehingga path-nya `/content/drive/MyDrive/US_Accidents_March23.csv`.
   Kalau disimpan di tempat lain, ubah `DATA_PATH` di kedua notebook.

### 1. Jalankan notebook berurutan di Google Colab
Untuk setiap notebook: buka di Colab, pilih **Runtime → Run all**, lalu izinkan akses Google Drive.

| Notebook | Isi | Keluaran | Perkiraan waktu |
|---|---|---|---|
| `01_modeling` | baca CSV (sampel 20%), preprocessing, split stratified 80:20, resampling + bobot kelas, pelatihan dan evaluasi DT/RF/XGBoost, tuning RF, simpan model | `MyDrive/US_Accidents_models/us_accidents_models.zip` | ± 35 menit, ditambah ± 2,8 jam untuk tuning RF |
| `02_dashboard_prep` | agregasi spasial, temporal, cuaca/jalan dari seluruh data; muat model; prediksi data uji | `MyDrive/US_Accidents_exports/` (11 CSV) dan `dashboard_exports.zip` | ± 15 menit |

Sel tuning Random Forest di `01_modeling` boleh dilewati (tidak dijalankan) agar lebih cepat; sel simpan model tetap berjalan.

### 2. Dasbor
- **Tableau Public:** hubungkan setiap CSV di `data/dashboard/` sebagai sumber data terpisah. Langkah lengkapnya ada di [`docs/panduan_dashboard_tableau.md`](docs/panduan_dashboard_tableau.md). Tautan dasbor: (isi: tautan Tableau Public).
- **Dasbor web (opsional):**
  ```bash
  cd src/web_dashboard
  python build_data.py        # membuat ulang data.js dari data/dashboard/*.csv
  python -m http.server 8000  # buka http://localhost:8000
  ```
  Versi daring: https://dasbor-kecelakaan-us.vercel.app

### Memakai model yang sudah disertakan (tanpa melatih ulang)
1. Kompres isi folder `models/` menjadi `us_accidents_models.zip`. File `metadata.json` harus berada di root zip.
2. Unggah zip itu ke `MyDrive/US_Accidents_models/`.
3. Jalankan `02_dashboard_prep` saja.

---

## Catatan reprodusibilitas

- **Seed.** Seed acak ditetapkan 42 (`SEED`). `02_dashboard_prep` mengulang sampling dan split yang sama persis dengan `01_modeling`, lalu memeriksa bahwa confusion matrix XGBoost identik dengan hasil evaluasi.
- **Output notebook.** `01_modeling` menyimpan output dari eksekusi awal; angka di laporan berasal dari eksekusi tersebut.
- **Akurasi turun setelah penanganan imbalance.** Data uji dibiarkan berdistribusi asli (Severity 2 sekitar 80%). Akurasi turun (0,84 → 0,65) karena model tidak lagi menebak Severity 2 untuk semua kasus.
- **Potensi kebocoran fitur.** Fitur `Distance(mi)` baru diketahui setelah kecelakaan berdampak, sehingga berpotensi bocor. Kinerja model pada saat laporan pertama masuk kemungkinan lebih rendah.
