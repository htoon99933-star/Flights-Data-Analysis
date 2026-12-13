# 💻 Code Walkthrough — `src/flights_analysis.py`

<p align="center">
  <img src="https://img.shields.io/badge/Script-flights__analysis.py-2563eb?style=for-the-badge&logo=python&logoColor=white" alt="Script">
  <img src="https://img.shields.io/badge/Libraries-Pandas%20%7C%20NumPy%20%7C%20Matplotlib-735373?style=for-the-badge" alt="Libraries">
</p>

> [!IMPORTANT]
> **📌 Purpose**
> Detailed step-by-step explanation of `src/flights_analysis.py`, covering data loading, cleaning, statistical summaries, grouping operations, and chart generation.

---

## 🧩 Pipeline Breakdown (13 Sections)

| Section | Code Block | What It Does |
| :---: | :--- | :--- |
| **1–2** | **Import & Load Dataset** | Imports `pandas`, `numpy`, and `matplotlib.pyplot`, then loads `flights.csv` from the source URL into a DataFrame (`df`). |
| **3–4** | **Exploration & Missing Values** | Prints `df.head(10)`, `df.shape`, `df.columns`, `df.info()`, and counts missing values per column using `df.isnull().sum()`. |
| **5** | **Data Cleaning (`df_clean`)** | Replaces `NaN` values in `dep_delay` and `arr_delay` with `0`, then drops rows with missing `air_time` using `dropna(subset=['air_time'])`. |
| **6** | **Descriptive Statistics** | Computes **mean**, **median**, and **standard deviation** for `dep_delay` and `arr_delay`, and finds the longest and shortest flights using `idxmax()` and `idxmin()`. |
| **7** | **Grouping Analysis** | Groups by `carrier` to compute average departure/arrival delays, and groups by `origin` to compute total flights (`count`) and total distance (`sum`). |
| **8–13** | **Styling & Plotting** | Applies `seaborn-v0_8` style and generates 4 plots styled in `#735373`, saving each figure directly as a `.png` file. |

---

## ⚙️ Key Cleaning & Aggregation Logic

> [!NOTE]
> **🧹 Cleaning Rules Applied**
> - `df['dep_delay'] = df['dep_delay'].fillna(0)` — Treats missing departure delay entries as zero delay.
> - `df['arr_delay'] = df['arr_delay'].fillna(0)` — Treats missing arrival delay entries as zero delay.
> - `df_clean = df.dropna(subset=['air_time'])` — Excludes cancelled or incomplete flights lacking recorded air time before statistical analysis and plotting.
