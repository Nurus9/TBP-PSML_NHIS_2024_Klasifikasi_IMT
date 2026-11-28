# Pengaruh Penanganan Ketidakseimbangan Kelas terhadap Klasifikasi Indeks Massa Tubuh pada Data NHIS 2024

Lampiran komputasi artikel IJAS. Penelitian membandingkan SVM-RBF, Random Forest, dan CatBoost pada empat kelas IMT. Setiap algoritma diuji pada baseline, random oversampling, random undersampling, SMOTE-NC, dan pembobotan kelas.

[Baca notebook beserta hasilnya](Lampiran_IJAS_NHIS_2024_Klasifikasi_IMT.ipynb)

## Menjalankan ulang di Google Colab

1. Unduh [notebook](Lampiran_IJAS_NHIS_2024_Klasifikasi_IMT.ipynb) dan [ZIP data](data/adult24_NHIS2024_Proses.zip).
2. Buka notebook di Google Colab dan pilih runtime GPU NVIDIA.
3. Gunakan konfigurasi bawaan `USE_GPU=True`, `FAST_CHECK=False`, dan `INPUT_MODE='upload'`.
4. Jalankan seluruh sel dari atas. Saat dialog unggah muncul, pilih ZIP data dalam keadaan utuh.
5. Sel terakhir mengekspor hasil eksperimen ke ZIP.

## Desain dan hasil

Sebanyak 31.796 responden dibagi secara berstrata menjadi 25.436 responden latih dan 6.360 responden uji. Tuning baseline menggunakan tiga fold dalam. Lima fold luar menilai 15 kombinasi algoritma dan perlakuan. CatBoost + SMOTE-NC terpilih dengan Macro F1 CV **0,3864 ± 0,0013** dan Macro F1 holdout **0,3950**. Kombinasi ini mendeteksi 16 dari 110 kasus Underweight pada holdout. Partisi uji pernah digunakan pada eksperimen pembanding sebelumnya.

## Menelusuri hasil

| Pertanyaan | Berkas |
|---|---|
| Bagaimana konfigurasi dan komposisi sampel? | [Metadata](results/metadata.json) dan [distribusi kelas](results/distribusi_target.csv) |
| Fitur dan hiperparameter apa yang terpilih pada refit? | [Fitur](results/fitur_terpilih_training.csv) dan [tuning](results/tuning_refit_summary.csv) |
| Bagaimana kombinasi utama dipilih? | [Skor per fold](results/cv_detail.csv) dan [ringkasan CV](results/cv_summary.csv) |
| Bagaimana kinerja pada holdout? | [Metrik](results/test_metrics.csv) dan [selisih terhadap baseline](results/test_delta.csv) |
| Bagaimana perubahan recall tiap kelas? | [Perubahan dalam poin persentase](results/tradeoff_pp.csv) |

[Sumber dan isi paket data](data/README.md)
