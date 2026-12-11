# Praktikum Data Mining – Evaluasi Model Klasifikasi ISPU DKI Jakarta

Repository ini berisi pengerjaan praktikum mata kuliah **Data Mining** dengan topik evaluasi performa model klasifikasi menggunakan dataset Indeks Standar Pencemar Udara (ISPU) dari stasiun DKI1 Bunderan HI, Jakarta.

Praktikum ini berfokus pada penerapan algoritma **Decision Tree** untuk memprediksi hari dengan kualitas udara kategori TIDAK SEHAT berdasarkan beberapa parameter polutan udara.

## 📌 Tujuan Praktikum

1. Memahami konsep Confusion Matrix dalam evaluasi model klasifikasi.
2. Menghitung Accuracy, Precision, Recall, dan F1-Score secara manual.
3. Mengimplementasikan evaluasi model menggunakan Python dan Scikit-learn.
4. Menganalisis performa model klasifikasi pada dataset yang tidak seimbang (*imbalanced dataset*).
5. Membandingkan performa Decision Tree dengan baseline classifier.
6. Memahami pengaruh perubahan threshold terhadap hasil prediksi.

## 📂 Dataset

Dataset yang digunakan adalah data ISPU dari stasiun **DKI1 (Bunderan HI), Jakarta**.

- Sumber data: Dataset ISPU DKI Jakarta yang disediakan dalam praktikum.
- Rentang tanggal: 1 Januari 2010 – 28 Februari 2025.
- Jumlah data mentah: 5.173 baris.
- Jumlah data setelah pembersihan: 5.059 baris.

### Fitur yang Digunakan

| Fitur | Keterangan |
|---|---|
| pm10 | Konsentrasi PM10 |
| so2 | Konsentrasi sulfur dioksida |
| co | Konsentrasi karbon monoksida |
| o3 | Konsentrasi ozon |
| no2 | Konsentrasi nitrogen dioksida |
| month | Bulan pengukuran |

Target klasifikasi adalah `isUnhealthy`:
- `0` = BAIK atau SEDANG.
- `1` = TIDAK SEHAT.

Kolom `pm25` tidak digunakan karena memiliki banyak nilai kosong. Sementara itu, kolom `max`, `critical`, dan `categori` tidak digunakan sebagai fitur untuk menghindari kebocoran data (*data leakage*).

## 🛠️ Teknologi dan Library

Praktikum ini menggunakan beberapa teknologi dan library berikut:

- Python
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Scikit-learn

## 📖 Tahapan Praktikum

### 1. Import Library
Mengimpor library yang dibutuhkan untuk pengolahan data, visualisasi, dan pemodelan klasifikasi.

### 2. Memuat dan Mengeksplorasi Dataset
Membaca dataset ISPU DKI Jakarta, memeriksa struktur data, tipe data, nilai kosong, dan distribusi kategori kualitas udara.

### 3. Pembersihan Data dan Pembentukan Label
Menghapus data dengan kategori TIDAK ADA DATA, menentukan target klasifikasi, dan memilih fitur yang akan digunakan.

### 4. Membagi Data dan Melatih Model
Membagi dataset menjadi 70% data latih dan 30% data uji menggunakan stratified sampling. Model yang digunakan adalah Decision Tree dengan parameter `max_depth=4` dan `class_weight='balanced'`.

Nilai kosong pada fitur ditangani menggunakan median dari data latih.

### 5. Menghitung Confusion Matrix
Mengidentifikasi nilai:
- True Positive (TP)
- True Negative (TN)
- False Positive (FP)
- False Negative (FN)

### 6. Perhitungan Manual dan Verifikasi
Menghitung Accuracy, Precision, Recall, dan F1-Score secara manual, kemudian membandingkannya dengan hasil Scikit-learn.

### 7. Visualisasi Confusion Matrix
Menampilkan hasil evaluasi model dalam bentuk visualisasi Confusion Matrix.

### 8. Interpretasi dan Studi Kasus
Menganalisis kesalahan prediksi, khususnya dampak hari dengan kualitas udara tidak sehat yang gagal terdeteksi oleh model.

### 9. Eksperimen Baseline
Membandingkan Decision Tree dengan baseline yang selalu memprediksi kualitas udara sebagai bukan TIDAK SEHAT.

### 10. Eksperimen Threshold
Menganalisis perubahan Precision, Recall, dan F1-Score berdasarkan beberapa nilai threshold prediksi.

## 📊 Hasil Evaluasi Model

Berdasarkan pengujian pada data uji, diperoleh Confusion Matrix berikut:

| Komponen | Hasil |
|---|---:|
| True Positive (TP) | 53 |
| True Negative (TN) | 1.421 |
| False Positive (FP) | 41 |
| False Negative (FN) | 3 |

### Metrik Evaluasi

| Metrik | Hasil |
|---|---:|
| Accuracy | 97,10% |
| Precision | 56,38% |
| Recall | 94,64% |
| F1-Score | 70,67% |

### Analisis Hasil

Model Decision Tree berhasil mendeteksi 53 dari 56 hari yang sebenarnya memiliki kategori kualitas udara TIDAK SEHAT.

Hasil evaluasi menunjukkan bahwa model memiliki Recall sebesar 94,64%, yang berarti sebagian besar hari dengan kualitas udara tidak sehat berhasil terdeteksi. Namun, Precision sebesar 56,38% menunjukkan bahwa masih terdapat sejumlah prediksi peringatan yang tidak sesuai dengan kondisi sebenarnya.

### Perbandingan dengan Baseline

Model dibandingkan dengan baseline yang selalu memprediksi kelas 0 (bukan TIDAK SEHAT).

| Model | Accuracy | Recall |
|---|---:|---:|
| Baseline semua negatif | 96,31% | 0% |
| Decision Tree | 97,10% | 94,64% |

Perbandingan ini menunjukkan bahwa accuracy yang tinggi belum tentu menandakan model mampu mengenali kelas minoritas. Decision Tree memberikan hasil yang lebih baik dalam mendeteksi hari dengan kualitas udara tidak sehat.

## 🚀 Cara Menjalankan Praktikum

1. Clone repository:

   ```bash
   git clone https://github.com/Faizthahir/Praktikum-Data-Mining-Evaluasi-Model-ISPU-DKI.git
   ```

2. Masuk ke direktori repository:

   ```bash
   cd Praktikum-Data-Mining-Evaluasi-Model-ISPU-DKI
   ```

3. Install library yang diperlukan:

   ```bash
   pip install numpy pandas matplotlib scikit-learn jupyter
   ```

4. Jalankan Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

5. Buka file `Praktikum_Evaluasi_Model_ISPU_DKI.ipynb` dan jalankan seluruh cell secara berurutan.

Pastikan file dataset `ispu_dki1.csv` berada dalam folder yang sama dengan notebook.

## 📝 Catatan

Dataset digunakan untuk keperluan pembelajaran dan eksperimen evaluasi model klasifikasi. Hasil prediksi merupakan hasil pemodelan berdasarkan data historis, bukan sistem peringatan kualitas udara secara real-time.

---

**Mata Kuliah:** Data Mining  
**Program Studi:** Informatika  
**Fakultas:** Teknik  
**Universitas:** Universitas Negeri Padang
