# 📈 Prediksi Harga Saham PT Bank Central Asia Tbk (BBCA) 1 Hari ke Depan via Machine Learning

![Python](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Machine%20Learning-F7931E?logo=scikit-learn&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-success)

# Predicting BBCA.JK Stock Price (1-Day Forward Forecasting)

Proyek ini bertujuan untuk memprediksi harga penutupan (*Close price*) saham **PT Bank Central Asia Tbk (`BBCA.JK`)** untuk 1 hari ke depan—tepatnya pada **2 Desember 2026 (pukul 16.00 WIB)**—menggunakan pendekatan *time series forecasting* dengan model **ARIMA**.

---

## 📌 Project Overview

* **Objek Analisis:** Harga penutupan harian (*Close*) saham `BBCA.JK`.
* **Sumber Data:** Data historis langsung dari **Yahoo Finance** menggunakan library `yfinance` dengan rentang waktu **6 tahun terakhir** (1 Desember 2020 – 30 November 2026), menghasilkan total **1.444 baris data**.
* **Catatan Preprocessing Data:** Karena analisis dilakukan pada 1 Desember 2026 pukul 11.00 WIB saat sesi perdagangan pasar masih berlangsung. Data tanggal 1 Desember 2026 belum final sehingga data penutupan **30 November 2026** (harga *Close*: **Rp 5.950**) digunakan sebagai titik data terakhir yang valid.

---

## 🛠️ Tech Stack & Libraries

* **Data Acquisition & Manipulation:** `yfinance`, `pandas`
* **Statistical & Time Series Modeling:** `statsmodels` (`seasonal_decompose`, `adfuller`, `plot_acf`, `plot_pacf`, `ARIMA`)
* **Evaluation Metrics:** `scikit-learn` (`mean_absolute_error`)
* **Visualization:** `matplotlib`

---

## 🔍 Methodology & Workflow

1. **Data Loading & Preprocessing**
   * Mengambil data historis saham `BBCA.JK` periode 6 tahun (`auto_adjust=True`).
   * Memilih kolom target `Close` dan mengonversi index tanggal ke format tanggal standar (zona waktu `Asia/Jakarta`).
   * Memfilter data hingga 30 November 2026 agar hanya menggunakan harga penutupan pasar yang sudah selesai (*market closed*).

2. **Exploratory Data Analysis (EDA) & Time Series Decomposition**
   * Visualisasi tren historis harga penutupan saham `BBCA.JK` dari akhir 2020 hingga 2026.
   * Melakukan *Time Series Decomposition* untuk mengevaluasi komponen *Trend*, *Seasonal*, dan *Residual* pada model **Multiplicative** dan **Additive** dengan menggunakan referensi hari bursa (5 hari perdagangan per minggu):
     * **65 hari** (siklus kuartalan / *quarterly*)
     * **130 hari** (siklus semesteran / *semesterly*)
     * **260 hari** (siklus tahunan / *yearly*)

3. **Stationarity Check & Parameter Identification**
   * Menguji stasioneritas data menggunakan **Augmented Dickey-Fuller (ADF) Test**.
   * Menganalisis plot **ACF (Autocorrelation Function)** dan **PACF (Partial Autocorrelation Function)** untuk menentukan orde parameter model $(p, d, q)$.

4. **Model Training, Evaluation & Forecasting**
   * Membangun model **ARIMA** pada data deret waktu harga `Close`.
   * Mengevaluasi akurasi prediksi menggunakan metrik **Mean Absolute Error (MAE)**.
   * Melakukan *forecasting* 1 langkah ke depan (*1-day forward*) untuk memprediksi harga penutupan `BBCA.JK` pada **2 Desember 2026**.

---

## 📁 Repository Structure

```text
├── Predicting BBCA stock on 2nd December 2026.ipynb   # Jupyter Notebook lengkap (Data Loading, EDA, Decomposition, ARIMA Modeling)
└── README.md                                          # Dokumentasi proyek
```

## 👤 Author

**Guntur Rizkiyana Muhammad**  
**Hacktiv8 Graduate - CODA RMT 023**

*Aspiring Data Analyst & Data Engineer Enthusiast | Python • SQL • Machine Learning • Data Visualization*  
* 🔗 LinkedIn: [Guntur Rizkiyana Muhammad](https://linkedin.com)
* 💻 GitHub: [gunrizk](https://github.com/gunrizk?tab=repositories)
* 📧 Email: gunturrizkiyana@gmail.com