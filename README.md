# ☕ Analisis Penjualan Kopi NangKau (2021–2023)

Proyek ini bertujuan untuk membersihkan, mengolah, dan menganalisis data penjualan harian Kopi NangKau dari tahun **2021–2023** guna menghasilkan insight bisnis yang dapat membantu peningkatan performa penjualan.

---

## 📌 Latar Belakang
Dataset penjualan mengandung beberapa permasalahan umum seperti:
- Data duplikat
- Nilai kosong (missing value)
- Ketidakkonsistenan harga
- Format tanggal yang terpisah

Sebagai **Data Analyst**, tugas utama adalah memastikan data bersih dan akurat sebelum digunakan untuk analisis dan pengambilan keputusan bisnis.

---

## 🛠 Tools & Library
- **Python**
- **Pandas**
- **Matplotlib**
- **Google Colab / Jupyter Notebook**

---

## 📂 Struktur Data
Kolom utama dataset:
- `Tahun`
- `Bulan`
- `Tanggal`
- `Produk`
- `Unit_Terjual`
- `Harga_Per_Unit`

Daftar produk:
- Espresso
- Latte
- Cappuccino
- Americano
- Croissant
- Donat

📈 Harga produk mengalami **kenaikan 2% setiap tahun** dari harga dasar tahun 2021.

---

## ✅ Tahapan Analisis

### 1️⃣ Exploratory Data Analysis (EDA)
- Menampilkan 10 baris pertama data
- Menghitung jumlah baris & kolom
- Mengecek data duplikat
- Mengecek missing value per kolom
- Memastikan tipe data numerik pada `Unit_Terjual` & `Harga_Per_Unit`

---

### 2️⃣ Data Cleaning & Imputasi
Langkah pembersihan data:
- Mengisi **Produk kosong** berdasarkan kecocokan `Harga_Per_Unit` dan `Tahun`
- Mengisi **Harga_Per_Unit kosong** berdasarkan produk dan rumus kenaikan harga tahunan
- Menghapus baris dengan:
  - `Produk` & `Harga_Per_Unit` kosong
  - `Unit_Terjual` kosong atau bernilai negatif
- Menghapus data duplikat

---

### 3️⃣ Feature Engineering
- Membuat kolom **`Pendapatan`**
- Membuat kolom **`Tanggal_Penjualan`** dalam format `datetime`

---

### 4️⃣ Analisis Data
- Total unit terjual dan pendapatan per produk
- Rata-rata unit terjual per hari per produk setiap tahun
- Produk terlaris per tahun
- Identifikasi **bulan dengan penjualan tertinggi dan terendah**
- Analisis tren penjualan bulanan (Line Chart)

---

## 📊 Visualisasi
- Grafik batang total penjualan per produk (2021–2023)
- Grafik tren penjualan bulanan
- Visualisasi pendukung untuk insight bisnis

---

## 📈 Insight Utama
- Penjualan cenderung **meningkat pada pertengahan tahun**, mengindikasikan faktor musiman atau promo.
- Produk minuman menunjukkan kontribusi pendapatan terbesar dibandingkan makanan.
- Beberapa bulan awal tahun konsisten menunjukkan penjualan lebih rendah.

---

## 💡 Rekomendasi Bisnis
1. **Fokus Promo di Bulan Rendah Penjualan**  
   Berikan diskon atau bundling produk pada bulan dengan penjualan terendah untuk menjaga cashflow.

2. **Optimasi Produk Terlaris**  
   Tingkatkan stok dan variasi pada produk dengan performa penjualan tertinggi untuk memaksimalkan pendapatan.

---

## 🚀 Cara Menjalankan
1. Clone repositori ini
   ```bash
   git clone https://github.com/username/nama-repo.git
