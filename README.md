# 🛍️ Analisis Penjualan & Profitabilitas — Superstore

[![Superstore Dashboard](docs/images/superstore_dashboard.png)](https://public.tableau.com/app/profile/reisya.junita/viz/SuperstoreDashboard_17948848132420/SuperstoreDashboard)

## 📌 Project Overview

Project ini bertujuan untuk menganalisis kinerja penjualan dan profitabilitas pada data transaksi retail Superstore periode 2014–2017. Fokus analisis adalah mengidentifikasi segmen pelanggan yang memberikan kontribusi profit terbesar, wilayah dengan performa penjualan dan profit yang berbeda, serta subkategori dan tingkat diskon yang berkaitan dengan kerugian.

Analisis dilakukan secara deskriptif menggunakan **MySQL** untuk data preparation dan business analysis, **Python** untuk Exploratory Data Analysis (EDA) dan visualisasi, serta **Tableau** untuk membangun dashboard interaktif.

## 📌 Business Questions

1. Segmen pelanggan apa yang memberikan kontribusi profit paling tinggi?
2. Kategori dan subkategori apa saja yang paling banyak menghasilkan kerugian (profit negatif) akibat strategi pemberian diskon?
3. Apakah wilayah geografis dengan jumlah penjualan tertinggi selalu menghasilkan profit yang lebih tinggi?
4. Berapa batas persentase diskon maksimal (threshold) yang masih menghasilkan profit positif berdasarkan data?
5. Apakah terdapat perbedaan profitabilitas antar metode pengiriman?

## 🔍 Key Findings

1. **Customer Segment:** Segmen **Consumer** menghasilkan total profit tertinggi sebesar **134,119.21**, sejalan dengan jumlah pesanannya yang paling banyak (**2,586 pesanan**). Namun, segmen **Home Office** memiliki profit margin tertinggi sebesar **14.05%**, diikuti Corporate (**13.03%**) dan Consumer (**11.55%**).

2. **Category & Discount:** Kerugian terkonsentrasi pada subkategori tertentu yang menerima diskon tinggi, terutama pada tingkat diskon 70%–80%. **Binders** pada diskon 80% mencatat kerugian nominal terbesar sebesar **-21,909.40** (profit margin **-161.32%**), sedangkan **Appliances** pada diskon 80% memiliki profit margin terendah sebesar **-255.12%** (nominal kerugian **-8,629.64**). **Machines** pada diskon 70% juga mencatat kerugian besar sebesar **-19,579.32**. Meskipun demikian, kategori **Office Supplies** secara keseluruhan tetap menghasilkan total profit positif sebesar **122,490.80**.

3. **Regional Performance:** Region **West** mencatat total sales dan profit tertinggi, masing-masing sebesar **725,457.82** dan **108,418.45**. Sementara itu, peringkat sales dan profit tidak selalu sejalan di seluruh region: **Central** memiliki total sales lebih tinggi daripada South (**501,239.89** vs **391,721.91**), tetapi total profit-nya lebih rendah (**39,706.36** vs **46,749.43**).

4. **Discount Threshold:** Diskon **20%** merupakan tingkat diskon tertinggi yang masih menunjukkan rata-rata profit positif sebesar **24.70** (total profit **90,337.31** dan persentase baris rugi **13.73%**). Pada diskon **30%**, rata-rata profit menjadi negatif sebesar **-45.83**, dengan **91.59%** baris transaksi mengalami kerugian. Karena tidak terdapat data transaksi pada rentang diskon antara 20% dan 30%, batas threshold perubahan profitabilitas yang tepat belum dapat ditentukan.

5. **Shipping Mode:** Profit margin antar metode pengiriman relatif serupa pada rentang **12.08%–13.93%** (rata-rata profit **27.50–31.84**). **First Class** memiliki profit margin tertinggi sebesar **13.93%**, sedangkan **Standard Class** menghasilkan total profit terbesar sebesar **164,100.85** karena memiliki jumlah baris transaksi paling banyak (**5,967 baris**).

## 💡 Business Recommendations

1. **Evaluasi Pemberian Diskon di Atas 20%:** Gunakan diskon **20%** sebagai acuan awal evaluasi karena pada data yang tersedia tingkat diskon **30%** sudah menunjukkan rata-rata profit negatif dan persentase baris rugi yang tinggi (**91.59%**), dengan tetap mempertimbangkan bahwa angka 20% bukan batas aman universal.
2. **Evaluasi Diskon Tinggi pada Subkategori Tertentu:** Prioritaskan pemeriksaan terhadap subkategori yang menunjukkan kerugian terbesar—terutama **Binders** (diskon 70% dan 80%), **Machines** (diskon 70%), dan **Appliances** (diskon 80%)—pada tingkat produk dan transaksi sebelum mengubah kebijakan diskon secara menyeluruh.
3. **Evaluasi Metode Pengiriman Berdasarkan Metrik Profitabilitas:** Jangan menjadikan total profit **Standard Class** sebagai satu-satunya dasar penentuan metode pengiriman paling menguntungkan. Bandingkan profit margin dan rata-rata profit antar metode pengiriman serta pertimbangkan faktor operasional lainnya sebelum mengubah strategi pengiriman.

## 🛠️ Tools & Technologies

**Database & SQL**
- **MySQL:** Data staging, pembuatan data mart, dan business analysis.

**Python (Jupyter Notebook)**
- `pandas` & `numpy`: Data profiling dan manipulasi data.
- `sqlalchemy` & `pymysql`: Koneksi database MySQL.
- `python-dotenv`: Manajemen environment variables.
- `matplotlib` & `seaborn`: Pembuatan visualisasi statis.

**Data Visualization**
- **Tableau Public:** Pembangunan dashboard interaktif.

## 📁 Project Structure

```text
superstore-analysis/
│
├── data/                         # Ignored via .gitignore
│   ├── raw/
│   │   └── superstore.csv
│   │
│   └── processed/
│       ├── bq1_customer_segment.csv
│       ├── bq2_category_loss.csv
│       ├── bq3_region_performance.csv
│       ├── bq4_discount_threshold.csv
│       └── bq5_ship_mode_profit.csv
│
├── docs/
│   ├── images/
│   │   ├── grafik_bq1.png
│   │   ├── grafik_bq2.png
│   │   ├── grafik_bq3.png
│   │   ├── grafik_bq4.png
│   │   ├── grafik_bq5.png
│   │   └── superstore_dashboard.png
│   │
│   ├── business_report.md
│   └── data_dictionary.md
│
├── notebooks/
│   ├── 01_eda.ipynb
│   └── 02_visualization.ipynb
│
├── sql/
│   ├── 01_setup/
│   │   ├── 00_database_setup.sql
│   │   └── 01_load_raw_data.sql
│   │
│   ├── 02_staging/
│   │   └── 02_stg_superstore.sql
│   │
│   └── 03_analysis/
│       ├── 03_BQ1_customer_segment.sql
│       ├── 04_BQ2_category_loss.sql
│       ├── 05_BQ3_region_performance.sql
│       ├── 06_BQ4_discount_threshold.sql
│       └── 07_BQ5_ship_mode_profit.sql
│
├── .env                          # Ignored via .gitignore
├── .gitignore
├── README.md
└── requirements.txt
```

## ⚙️ Cara Menjalankan Project

### 1. Clone Repository

```bash
git clone https://github.com/reisyajunita/superstore-analysis.git
cd superstore-analysis
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Konfigurasi Environment Variables

Buat file `.env` di root folder project dan isi dengan konfigurasi koneksi MySQL:

```env
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_password
DB_PORT=3306
DB_NAME=superstore_db
```

Sesuaikan nilai konfigurasi dengan pengaturan MySQL pada komputer masing-masing.

### 4. Siapkan Dataset

Unduh dataset dari Kaggle dan letakkan file `superstore.csv` di dalam folder lokal `data/raw/` (folder `data/` dikecualikan dari repositori via `.gitignore`). Sesuaikan lokasi file CSV pada script `sql/01_setup/01_load_raw_data.sql` dengan lokasi file di komputer masing-masing.

### 5. Jalankan SQL Scripts

Jalankan file SQL secara berurutan sesuai tahapan berikut:

1. `sql/01_setup/00_database_setup.sql` — Membuat database dan struktur awal.
2. `sql/01_setup/01_load_raw_data.sql` — Memuat data mentah ke database.
3. `sql/02_staging/02_stg_superstore.sql` — Melakukan data cleaning dan membangun tabel staging.
4. `sql/03_analysis/` — Menjalankan query analisis untuk BQ1 sampai BQ5 secara berurutan (`03` hingga `07`).

### 6. Jalankan Jupyter Notebook

Buka notebook sesuai urutan:

- `notebooks/01_eda.ipynb` — Exploratory Data Analysis dan pemeriksaan karakteristik data.
- `notebooks/02_visualization.ipynb` — Visualisasi hasil analisis dan penyusunan insight berdasarkan Business Questions.

## 📄 Project Documentation & Dashboard

- [Business Report](docs/business_report.md)
- [Data Dictionary](docs/data_dictionary.md)
- [Tableau Public Dashboard](https://public.tableau.com/app/profile/reisya.junita/viz/SuperstoreDashboard_17948848132420/SuperstoreDashboard)

## 📊 Dataset

Dataset yang digunakan dalam project ini adalah Superstore Dataset dengan periode transaksi 2014–2017.

- [Superstore Dataset — Kaggle](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)