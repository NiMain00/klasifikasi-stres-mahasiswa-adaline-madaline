# Klasifikasi Tingkat Stres Mahasiswa dengan ADALINE dan MADALINE

Analisis perbandingan **ADALINE (algoritma LMS)** dan **MADALINE (algoritma MR-II)** untuk mengklasifikasikan tingkat stres mahasiswa ke dalam tiga kelas: *Low*, *Medium*, dan *High*. Kedua model diimplementasikan dari awal dengan NumPy, lalu dibandingkan dengan model baseline yang mereplikasi metode jurnal acuan.

## Deskripsi

Tahapan dalam notebook:

1. Pemilihan 12 fitur, pemeriksaan data, dan analisis korelasi
2. Pembagian data 80:20 secara *stratified* dan normalisasi z-score
3. Replikasi model baseline
4. Pelatihan ADALINE-LMS dan MADALINE-MR-II beserta pemilihan parameter
5. Evaluasi *hold-out* dan *repeated stratified 5-fold cross-validation* (3 ulangan)
6. Uji Wilcoxon *signed-rank* (dengan koreksi Holm terhadap baseline)
7. Uji kapasitas MADALINE, pemangkasan fitur, serta perbandingan waktu latih dan inferensi

## Dataset

Berkas `StressLevelDataset.csv` berisi 1.100 baris, 20 fitur, dan 1 target (`stress_level`), tanpa nilai kosong.

| Kelas | Nilai | Jumlah | Persentase |
|---|---|---|---|
| Low | 0 | 373 | 33,9% |
| Medium | 1 | 358 | 32,5% |
| High | 2 | 369 | 33,5% |

Model ADALINE dan MADALINE memakai 12 fitur berikut:

| Kelompok | Fitur |
|---|---|
| Psikologis | `anxiety_level`, `self_esteem`, `mental_health_history`, `depression` |
| Akademik | `academic_performance`, `study_load`, `teacher_student_relationship`, `future_career_concerns` |
| Fisiologis | `headache`, `blood_pressure`, `sleep_quality`, `breathing_problem` |

Delapan fitur lainnya (`noise_level`, `living_conditions`, `safety`, `basic_needs`, `social_support`, `peer_pressure`, `extracurricular_activities`, `bullying`) hanya dipakai pada analisis korelasi dan replikasi baseline 20 fitur.

## Hasil

### Hold-out 80:20 (220 data uji)

| Model | Parameter terpilih | Akurasi | F1 makro |
|---|---|---|---|
| ADALINE-LMS | α = 0,001 | 89,09% | 0,8920 |
| MADALINE-MR-II | h = 12, α = 0,01 | 85,00% | 0,8501 |

### Repeated stratified 5-fold CV (15 lipatan)

| Model | Akurasi | F1 makro |
|---|---|---|
| SVM (baseline terbaik) | 0,8873 ± 0,0160 | 0,8878 ± 0,0156 |
| ADALINE-LMS | 0,8688 ± 0,0575 | 0,8676 ± 0,0664 |
| MADALINE-MR-II | 0,8445 ± 0,0636 | 0,8425 ± 0,0697 |

### Temuan utama

- ADALINE lebih tinggi daripada MADALINE pada 11 dari 15 lipatan, tetapi perbedaannya **tidak signifikan** (Wilcoxon, p = 0,0554).
- Pada CV, ADALINE berada di peringkat 15 dan MADALINE di peringkat 16 dari 16 model. Setelah koreksi Holm, hanya MADALINE yang signifikan lebih rendah daripada SVM.
- Inferensi ADALINE sekitar 6 µs per sampel dan MADALINE sekitar 15 µs, tercepat di antara model yang diuji.
- Menambah kapasitas MADALINE tidak memberi peningkatan berarti pada data uji.
- Tidak ada pengurangan fitur (k < 12) yang menyamai hasil 12 fitur.

Waktu inferensi bergantung pada perangkat yang dipakai.

## Struktur Repositori

```
.
├── ADALINE_MADALINE_Stres_Mahasiswa.ipynb
├── StressLevelDataset.csv
└── README.md
```

## Panduan Menjalankan

### Lokal

1. Clone repositori.

   ```bash
   git clone https://github.com/NiMain00/klasifikasi-stres-mahasiswa-adaline-madaline.git
   cd klasifikasi-stres-mahasiswa-adaline-madaline
   ```

2. Pasang pustaka.

   ```bash
   pip install numpy pandas matplotlib scipy scikit-learn jupyter
   pip install xgboost lightgbm catboost
   ```

   Baris kedua diperlukan agar semua 14 model baseline dapat dibandingkan.

3. Jalankan notebook.

   ```bash
   jupyter notebook ADALINE_MADALINE_Stres_Mahasiswa.ipynb
   ```

4. Pilih **Run All**.

### Google Colab

1. Unggah notebook ke Google Colab.
2. Unggah `StressLevelDataset.csv` ke direktori kerja Colab.
3. Jika ada pustaka yang belum tersedia, jalankan `!pip install xgboost lightgbm catboost`.
4. Pilih **Runtime > Run all**.

Proses lengkap dapat memakan waktu sekitar 40 menit atau lebih. Hasil berupa tabel (`.csv`, `.json`) dan grafik (`.png`) tersimpan di direktori kerja.

### 5. Penulis

- Nur Ilhamsyah B
- Ahmad Fawsi Karim

#
