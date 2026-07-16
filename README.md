# GLOBAL-BUDGET-ANALYSIS

# 🌍 Global Government Budget Analysis (1936–2026)

Exploratory Data Analysis, trend analysis, and Machine Learning forecasting on nearly **nine decades of government budget data** across **45 major economies** — built end-to-end in a single Google Colab notebook.

![Python](https://img.shields.io/badge/Python-3.10-blue?logo=python&logoColor=white)
![Colab](https://img.shields.io/badge/Google-Colab-F9AB00?logo=googlecolab&logoColor=white)
![Pandas](https://img.shields.io/badge/pandas-data%20analysis-150458?logo=pandas&logoColor=white)
![scikit--learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?logo=scikitlearn&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-interactive%20viz-3F4F75?logo=plotly&logoColor=white)


---

## 📖 About

This project analyzes the **Global Government Budget Dataset**, a historical panel of government spending covering **45 major economies (~85–90% of global GDP)** from **1936 to 2026**. Each record breaks down a country's yearly budget into nine sectors — Defense, Education, Health, Interest Payments, Infrastructure, Agriculture, State Transfers, Social Welfare, and Administration & Others — reported both as a **% share of budget** and an **absolute value in Billions USD**.

The notebook walks through the full analytics workflow: data cleaning → EDA → trend analysis → sector comparisons → correlation analysis → country rankings → time-series visualization → a machine learning model.

## 🗂️ Repository Contents

| File | Description |
|---|---|
| `Global_Budget_Analysis.ipynb` | Main Colab notebook — the full analysis pipeline |
| `Master_Global_Budgets_Historical.csv` | Source dataset (3,654 rows × 21 columns) |
| `Global_Budget_Analysis_Report.docx` | Written project report summarizing methodology & findings |
| `README.md` | This file |

## ✨ Key Features

- ✅ Clean, well-documented, section-by-section Colab notebook — no missing values, runs top to bottom
- 📊 Rich EDA: distributions, boxplots, data-coverage checks
- 📈 Global, regional, and country-level spending trend visualizations (static + interactive Plotly)
- 🏛️ Sector-wise comparisons across countries and decades (stacked area / stacked bar charts)
- 🔗 Correlation analysis surfacing sector trade-offs (e.g. Interest Payments vs. State Transfers)
- 🏆 Country rankings by total budget, sector priority, and long-term budget growth
- ⏳ Time-series techniques: YoY growth rate, rolling averages, faceted small multiples, animated bubble chart
- 🤖 Machine learning: Random Forest vs. Linear Regression to predict a sector's budget share, with feature importance and a forward-forecast function

## 📊 Dataset Overview

| Property | Value |
|---|---|
| Rows | 3,654 |
| Columns | 21 |
| Countries | 45 |
| Years covered | 1936 – 2026 |
| Missing values | 0 |
| Currency | Billions of USD (standardized) |

<details>
<summary>📍 Countries covered (click to expand)</summary>

Argentina, Australia, Bangladesh, Brazil, Canada, Chile, China, Colombia, Egypt, France, Germany, Greece, India, Indonesia, Iran, Ireland, Israel, Italy, Japan, Kazakhstan, Malaysia, Mexico, Netherlands, New Zealand, Nigeria, Pakistan, Peru, Philippines, Poland, Portugal, Romania, Russia, Saudi Arabia, Singapore, South Africa, South Korea, Spain, Sweden, Switzerland, Thailand, Turkey, UK, USA, United Arab Emirates, Vietnam

</details>

## 🧭 Notebook Structure

1. Setup & Data Loading
2. Data Cleaning & Preparation
3. Exploratory Data Analysis (EDA)
4. Government Spending Trends
5. Sector Comparisons
6. Correlation Analysis
7. Country Rankings
8. Time-Series Visualizations
9. Machine Learning: Sector Spending Prediction
10. Conclusions & Next Steps

## 🔍 Sample Findings

- Aggregate global government spending grew from **~$57B in 1936** to **~$43T in 2026** — a ~751x nominal increase.
- **Social Welfare (14.2%)** and **Infrastructure (13.4%)** receive the largest average share of government budgets globally; **Agriculture (7.2%)** the smallest.
- **Interest Payments** and **State Transfers** show the strongest negative correlation (**-0.65**), suggesting a fiscal trade-off between debt servicing and citizen transfers.
- The USA, China, Japan, Germany, and France have the highest average total budgets over the full time series.
- A Random Forest model predicts a country's Defense spending share with **R² = 0.986** using the other sector shares, year, and country/region as features.

## 🚀 Getting Started

### Run in Google Colab (recommended)
1. Open [Google Colab](https://colab.research.google.com) and upload `Global_Budget_Analysis.ipynb`.
2. Run the setup cell to install/import dependencies.
3. Upload `Master_Global_Budgets_Historical.csv` when prompted (or place it in the same Colab working directory / mount it from Google Drive).
4. Run all cells — the notebook executes end-to-end with no manual edits required.

### Run locally
```bash
git clone https://github.com/<your-username>/global-budget-analysis.git
cd global-budget-analysis
pip install pandas numpy matplotlib seaborn scikit-learn plotly jupyter
jupyter notebook Global_Budget_Analysis.ipynb
```

## 🛠️ Tech Stack

- **Python 3** — pandas, numpy
- **Visualization** — matplotlib, seaborn, plotly
- **Machine Learning** — scikit-learn (Linear Regression, Random Forest)
- **Environment** — Google Colab / Jupyter

## 🔮 Future Work

- Replace the cross-sectional regression with a per-country time-series model (ARIMA, Prophet, or LSTM)
- Cluster countries by sector-spending "fingerprint" using K-Means
- Enrich with external indicators (GDP, population, conflict indices) for causal analysis
- Deploy an interactive dashboard (Streamlit / Gradio)


## 🙌 Acknowledgments

Dataset: *Global Government Budget Dataset (1936–2026)*, covering 45 major economies contributing ~85–90% of global GDP.
