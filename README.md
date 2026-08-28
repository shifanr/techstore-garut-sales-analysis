
# TechStore Garut — Sales Analysis

Project analisis penjualan yang mencakup proses **data preparation menggunakan Microsoft Excel**, **dashboard visualisasi menggunakan Power BI**, serta **analisis dan rekomendasi bisnis** berdasarkan hasil visualisasi.

Project ini dibuat untuk mengolah data penjualan dan menghasilkan informasi yang dapat digunakan untuk memahami performa penjualan, profitabilitas, tren transaksi, performa produk, metode pembayaran, serta distribusi penjualan berdasarkan wilayah.

---

## Project Overview

Project ini terdiri dari beberapa tahapan yang saling berkaitan, tetapi menggunakan **sumber data yang berbeda untuk kebutuhan pengolahan Excel dan dashboard Power BI**.

Secara umum, project terdiri dari:

1. Data preparation dan cleaning menggunakan Microsoft Excel
2. Integrasi Data Transaksi dengan Data Master Produk
3. Feature engineering dan pembuatan Pivot Dashboard
4. Pembuatan dashboard penjualan menggunakan Power BI
5. Analisis hasil visualisasi
6. Penyusunan insight dan rekomendasi bisnis

---

# 1. Data Processing — Microsoft Excel

Tahap pertama berfokus pada pengolahan data transaksi menggunakan Microsoft Excel.

Data yang digunakan pada tahap ini terdiri dari:

- **Data Transaksi.csv**
- **Data Master Produk.csv**

Data Transaksi digunakan sebagai data utama, sedangkan Data Master Produk digunakan sebagai data referensi untuk melengkapi informasi transaksi.

### Data Integration

Data Transaksi diintegrasikan dengan Data Master Produk menggunakan proses **lookup**.

Proses ini digunakan untuk mengambil informasi yang dibutuhkan dari data master dan menggabungkannya dengan data transaksi sehingga menghasilkan dataset yang lebih lengkap untuk kebutuhan analisis.

### Tahapan Pengolahan Excel

Pengolahan data dilakukan melalui beberapa tahap:

1. **Data Transaksi (Import)**
2. **Data Validasi**
3. **Data Cleaning**
4. **Data Integrasi**
5. **Feature Engineering**
6. **Dashboard Pivot**

### Data Validasi

Tahap validasi dilakukan untuk memastikan data dapat digunakan untuk proses analisis.

Pemeriksaan dilakukan terhadap struktur dan kualitas data sebelum memasuki tahap pengolahan berikutnya.

### Data Cleaning

Tahap cleaning dilakukan untuk mempersiapkan data agar lebih konsisten dan dapat digunakan dalam proses analisis.

Proses pengolahan mencakup pemeriksaan serta penyesuaian data yang diperlukan berdasarkan kondisi dataset.

### Data Integrasi

Pada tahap ini, Data Transaksi dihubungkan dengan Data Master Produk menggunakan lookup.

Hasil integrasi digunakan untuk melengkapi informasi produk pada data transaksi.

### Feature Engineering

Tahap feature engineering digunakan untuk menghasilkan field tambahan yang dibutuhkan dalam analisis penjualan dan profitabilitas.

### Pivot Dashboard

Setelah proses pengolahan selesai, data digunakan untuk membuat dashboard berbasis **Pivot Table dan Pivot Chart** di Microsoft Excel.

Dashboard ini digunakan sebagai salah satu output dari proses pengolahan data Excel.

---

# 2. Sales Dashboard — Power BI

Selain proses pengolahan Excel, project ini memiliki alur terpisah untuk pembuatan dashboard menggunakan Power BI.

Dashboard Power BI menggunakan dataset:

**Data_Mentah_Retail_Tugas_Hari_2_bersih.csv**

Dataset tersebut merupakan dataset retail yang **sudah berada dalam kondisi bersih** dan digunakan sebagai sumber data untuk pembuatan dashboard Power BI.

> **Catatan:** `Data_Mentah_Retail_Tugas_Hari_2_bersih.csv` bukan merupakan hasil dari proses cleaning pada file Excel. Dataset tersebut merupakan sumber data terpisah yang sudah bersih dan digunakan secara langsung untuk membangun dashboard Power BI.

### Alur Power BI

```text
Data_Mentah_Retail_Tugas_Hari_2_bersih.csv
                  │
                  ▼
               Power BI
                  │
                  ▼
          Data Visualization
                  │
                  ▼
           Sales Dashboard
                  │
                  ▼
          Analysis & Insights
```
