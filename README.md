# E-Commerce Sales Performance Dashboard 📊

![Power BI](https://img.shields.io/badge/power_bi-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Status](https://img.shields.io/badge/status-completed-success?style=for-the-badge)

## 📖 Project Overview
Dashboard ini dibuat untuk menganalisis performa penjualan e-commerce, mengidentifikasi tren produk terlaris, serta memahami perilaku pelanggan (Customer Behavior) berdasarkan data transaksi historis.

Proyek ini mensimulasikan proses *End-to-End Data Analysis* mulai dari pembersihan data mentah hingga visualisasi interaktif.

---

## 📸 Dashboard Preview

### The Final Result (After)
![Dashboard Preview](assets/dashboard-final.png)

### Data Modeling (Star Schema)
![Data Model](assets/data-model.png)

---

## 🛠️ Process & Workflow

### 1. Data Cleaning (Power Query) 🧹
Mengubah data mentah menjadi data siap analisis:
- Memperbaiki tipe data (Date, Text, Whole Number).
- Standardisasi format tanggal (mengatasi isu format US vs UK).
- Membersihkan *white spaces* dan karakter sampah.
- Membuat kolom turunan (Month, Year) untuk Time Intelligence.

### 2. Data Modeling 🔗
- Membuat tabel dimensi (`Dim_Product`) dari tabel transaksi untuk efisiensi.
- Membangun relasi **One-to-Many** (Star Schema).
- Membuat tabel kalender (Date Table) otomatis.

### 3. Visualization & DAX 🎨
- **Theme:** Custom Dark Mode (SaaS/App-like Style).
- **DAX Measures:**
  - `Total Quantity` (Aggregation)
  - `MoM Growth` (Time Intelligence)
  - `Total Transactions` & `Total Customers`
- **Features:**
  - Conditional Formatting (Gradient colors).
  - Dynamic Slicers (Date, Category, Area).
  - KPI Cards dengan indikator pertumbuhan.

---

## 📂 Dataset
Data yang digunakan adalah data publik transaksi e-commerce.
- **Source:** [(https://data.mendeley.com/datasets/hwvz4kv232/1)]
- **File:** Tersedia di folder `data/` dalam repository ini.

---

## 🚀 How to Use
1. Clone repository ini.
2. Buka file `ecommerce-dashboard.pbix` menggunakan Power BI Desktop.
3. Jika data tidak muncul, ubah *Data Source Setting* ke lokasi file Excel di komputer Anda.

<!-- --- -->

<!-- ## 👤 Author
**[Nama Kamu]**
- LinkedIn: [Link LinkedIn Kamu]
- Portfolio: [Link Portfolio Lain/NovyPro jika ada]

Feel free to star ⭐ this repository if you find it helpful! -->