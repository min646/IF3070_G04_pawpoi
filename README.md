# Tugas Besar 2 IF3070 Dasar Inteligensi Artifisial - Kelompok 04

Repositori ini berisi implementasi algoritma *Supervised Learning* beserta perbandingannya dengan `scikit-learn` untuk:

1. **Klasifikasi (Deteksi Situs Phishing):** K-Nearest Neighbors (KNN), Decision Tree Learning (CART), Logistic Regression, dan Naive Bayes.
2. **Regresi (Prediksi Rating Pemain Sepak Bola):** Linear Regression dengan *gradient descent*.

## Struktur Repositori

```text
IF3070_G04_pawpoi/
├── data/
│   ├── klasifikasi/      
│   └── regresi/            
├── docs/                   
├── output/                
├── src/
│   ├── klasifikasi.ipynb
│   └── regresi.ipynb
└── README.md
```

## Setup dan Cara Menjalankan

### 1. Prerequisites

```bash
pip install numpy pandas matplotlib scikit-learn jupyter
```

### 2. Clone
```bash
git clone <https://github.com/min646/IF3070_G04_pawpoi/tree/main>
cd IF3070_G04_pawpoi
```

### 3. Menjalankan Notebook
1. Jalankan Jupyter Notebook:
   ```bash
   jupyter notebook
   ```
2. Buka `src/klasifikasi.ipynb` untuk klasifikasi atau `src/regresi.ipynb` untuk regresi, lalu jalankan (**Run All**).
3. File hasil prediksi tersimpan di folder `output/`.

## Pembagian Tugas

| Nama | NIM | Pembagian Tugas |
| :--- | :---: | :--- |
| Amanda Trishya A. | 18224020 | KNN |
| Mineva Azzahra | 18224029 | EDA, data cleaning, preprocessing |
| Yumna Fathonah K. | 18224063 | Naive Bayes |
| Benedicta Sherin C. P. | 18224065 | DTL |
| Adriel Nathanael S. | 18224109 | Linear Regression |