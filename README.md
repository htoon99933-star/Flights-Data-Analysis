# ✈️📊 Flights Data Analysis

<p align="center">
  <img src="https://img.shields.io/badge/Language-Python-2563eb?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Data-Pandas%20%26%20NumPy-0284c7?style=for-the-badge" alt="Pandas & NumPy">
  <img src="https://img.shields.io/badge/Charts-Matplotlib-735373?style=for-the-badge" alt="Matplotlib">
  <img src="https://img.shields.io/badge/Domain-Flight%20Analytics-0ea5e9?style=for-the-badge" alt="Flight Analytics">
</p>

> [!IMPORTANT]
> **🛫 Project Overview**
> Exploratory data analysis and visualization of flight data in **Python** using `pandas`, `numpy`, and `matplotlib`, covering data inspection, missing value handling, cleaning, descriptive statistics, carrier/origin groupings, and visual plots.

---

## 🛠️ Analysis Pipeline

> [!NOTE]
> **📋 What `src/flights_analysis.py` Covers**
> - **Data Loading & Exploration:** Loads the flights dataset (`flights.csv`), displays top rows, shape, columns, and info.
> - **Cleaning & Missing Values:** Checks missing values, fills missing `dep_delay` and `arr_delay` with `0`, and removes rows with missing `air_time` into `df_clean`.
> - **Descriptive Statistics:** Computes mean, median, and standard deviation for departure and arrival delays, plus longest and shortest distance flights.
> - **Grouping & Visualizations:** Aggregates average delays by carrier, flight counts and distance by origin, and generates four charts saved as PNG images.

---

## 📁 Project Structure

```text
flights-data-analysis/
├── README.md
├── src/
│   └── flights_analysis.py
└── visualizations/
    ├── average_delay_by_airline.png
    ├── flights_per_month.png
    ├── departure_delay_distribution.png
    └── distance_vs_delay.png
