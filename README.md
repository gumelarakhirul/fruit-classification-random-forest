# Fruit Classification with Random Forests

A scikit-learn notebook that classifies fruit from a labeled CSV dataset.

## Start here

[Open `Latihan_Random_Forest_027.ipynb`](Latihan_Random_Forest_027.ipynb)

Inspect the [fruit dataset](dataset_buah_klasifikasi.csv) alongside the notebook. For a second modeling approach, see the [decision tree exercise](https://github.com/gumelarakhirul/ml-decision-tree-dataset-buah).

## Run locally

Use a fresh Python environment. Run these commands in a terminal, then select the same Python environment as the notebook kernel.

```sh
git clone https://github.com/gumelarakhirul/fruit-classification-random-forest.git
cd fruit-classification-random-forest
python -m pip install jupyterlab numpy pandas matplotlib scikit-learn joblib
python -m jupyterlab Latihan_Random_Forest_027.ipynb
```

Keep `dataset_buah_klasifikasi.csv` beside the notebook. The sample contains 30 observations and two target classes in `kelas`. Run the cells in order. Back up `random_forest_buah.pkl` first if you want to keep the existing model.

<details>
<summary>Original project documentation</summary>

# 🍎 Random Forest Fruit Classification

Implementasi algoritma **Random Forest** menggunakan **Python** dan **Scikit-learn** untuk melakukan klasifikasi buah berdasarkan karakteristik fisiknya.

## 📌 Deskripsi

Project ini merupakan implementasi algoritma **Random Forest Classifier** pada dataset klasifikasi buah. Seluruh proses dilakukan mulai dari **Data Understanding**, **Data Cleaning**, **Exploratory Data Analysis (EDA)**, **Preprocessing**, **Training Model**, **Evaluasi**, hingga **Prediksi Data Baru**.

## 📂 Dataset

Dataset terdiri dari **30 data** dengan atribut:

- `kulit_buah`
- `warna`
- `ukuran`
- `tekstur`

Target:

- `kelas`
  - Aman
  - Berbahaya

## ⚙️ Library yang Digunakan

- pandas
- matplotlib
- scikit-learn
- joblib

Install dependency:

```bash
python -m pip install numpy pandas matplotlib scikit-learn joblib
```

## 🚀 Tahapan

- Import Dataset
- Data Understanding
- Data Cleaning
- Exploratory Data Analysis (EDA)
- Feature & Target Selection
- One Hot Encoding
- Train-Test Split
- Random Forest Training
- Model Evaluation
- Feature Importance Analysis
- Save & Load Model
- Prediction

## 📊 Hasil Evaluasi

Percobaan dilakukan menggunakan tiga nilai **n_estimators**.

| n_estimators | Accuracy |
|--------------|----------|
| 50 | 66.67% |
| 100 | 66.67% |
| 200 | 66.67% |

Model terbaik kemudian digunakan untuk:

- Analisis Feature Importance
- Menyimpan model (`random_forest_buah.pkl`)
- Prediksi data baru

## 📈 Feature Importance

Fitur yang paling berpengaruh terhadap prediksi model adalah:

1. Warna Hijau
2. Warna Coklat
3. Tekstur Keras

Sedangkan fitur dengan pengaruh paling kecil adalah **Ukuran Kecil**.

## 📁 Struktur Project

```
fruit-classification-random-forest/
│
├── dataset_buah_klasifikasi.csv
├── Latihan_Random_Forest_027.ipynb
├── random_forest_buah.pkl
└── README.md
```

## ▶️ Menjalankan Project

1. Clone repository

```bash
git clone https://github.com/gumelarakhirul/fruit-classification-random-forest.git
```

2. Masuk ke folder project

```bash
cd fruit-classification-random-forest
```

3. Jalankan notebook menggunakan Jupyter Notebook atau Visual Studio Code.

## 👨‍💻 Author

**Gumelar Akhirul Ramadhan**

Politeknik Astra  
Program Studi Rekayasa Perangkat Lunak (TRPL)

---

⭐ Project ini dibuat sebagai tugas praktikum Machine Learning mengenai implementasi algoritma Random Forest menggunakan Python dan Scikit-learn.

</details>
