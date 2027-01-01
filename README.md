
[README.md](https://github.com/user-attachments/files/37071470/README.md)
# 📊 Budget Forecast Analysis Dashboard

![Power BI](https://img.shields.io/badge/Tool-Power%20BI-F2C811?logo=powerbi&logoColor=black)
![Excel](https://img.shields.io/badge/Data-Excel-217346?logo=microsoftexcel&logoColor=white)
![Period](https://img.shields.io/badge/Period-2024--2025-2563EB)
![Status](https://img.shields.io/badge/Project-Completed-16A34A)

## 📝 Project Overview

The **Budget Forecast Analysis Dashboard** is an interactive **Microsoft Power BI** report designed to analyse financial performance across departments for fiscal years **2024 and 2025**.

It brings together budget, forecast, and actual financial figures in one report. Users can compare performance, monitor budget utilisation, identify variances, and review forecast accuracy across departments and quarters.

## 🎯 Project Objectives

- Monitor actual spending against planned budgets.
- Compare forecast values with actual financial results.
- Identify departments that are over or under budget.
- Analyse financial performance by fiscal year, department, and quarter.
- Present key financial indicators through an interactive dashboard.

## 📁 Project Files

| File | Description |
|---|---|
| `budget_forecast.xlsx` | Excel source dataset containing the financial records used for the analysis. |
| `budget_forecast.pdf` | Exported dashboard report containing previews of all three report pages. |
| `README.md` | Project documentation and guide. |

> **Note:** The supplied files include the Excel dataset and PDF report. The editable Power BI Desktop (`.pbix`) file is not included in this file set.

## 🗂️ Dataset Details

The Excel workbook contains one worksheet (`Sheet1`) with **48 records** covering **2024 and 2025**, across six departments and four quarters per year.

### Dataset columns

| Column | Description |
|---|---|
| `FiscalYear` | Financial year of the record. |
| `Dept` | Department name. |
| `Quarter` | Quarter number (1–4). |
| `BudgetUSD` | Budget amount in USD. |
| `ForecastUSD` | Forecast amount in USD. |
| `ActualUSD` | Actual amount in USD. |
| `VarianceUSD` | Variance amount in USD. |
| `Notes` | Optional notes field. |

### Departments covered

Finance · HR · IT · Marketing · Operations · Sales

## 📈 Dashboard Pages

### 1. 🏠 Executive Overview

Provides a high-level view of financial performance.

- KPI cards for **Total Actual**, **Total Budget**, **Total Forecast**, **Total Variance**, and **Budget Utilization**.
- Forecast-versus-actual trend chart.
- Budget status distribution showing over-budget and under-budget categories.
- Department-wise budget-versus-actual comparison.
- Filters for fiscal year, department, and quarter.

### 2. 🏢 Department Analysis

Supports comparison of financial performance across departments.

- Department-wise table showing actual, budget, forecast, variance, and budget utilisation.
- Variance-by-department chart.
- Budget-versus-actual comparison chart.
- Summary cards for total budget, total actual, budget utilisation, and total variance.
- Fiscal year, department, and quarter filters.

### 3. 🔎 Forecast & Variance

Focuses on forecast performance and the difference between forecast and actual results.

- Forecast–actual difference by department.
- Forecast-versus-actual trend by quarter.
- Detailed table with fiscal year, department, quarter, total actual, total forecast, forecast difference, and forecast accuracy.
- Summary cards for total forecast, total actual, forecast difference, and forecast accuracy.
- Filters for fiscal year, quarter, and department.

## 🧮 Key Measures and Analysis

The report presents the following financial measures:

- **Total Actual** – total recorded actual amount.
- **Total Budget** – total planned budget.
- **Total Forecast** – total forecast amount.
- **Total Variance** – difference measure used to review budget performance.
- **Budget Utilization** – percentage of budget used.
- **Forecast Difference** – difference between actual and forecast values.
- **Forecast Accuracy** – forecast accuracy percentage shown in the report.

The dashboard PDF provides the visual results and report layout; measure definitions and calculations should be checked in the editable Power BI model if further technical detail is required.

## 🛠️ Tools & Features

- **Microsoft Power BI** – report design, data modelling, and visualisation.
- **Microsoft Excel** – source data storage.
- **KPI cards** – quick view of important financial indicators.
- **Charts and tables** – trend, comparison, distribution, and variance analysis.
- **Interactive slicers and filters** – explore data by fiscal year, department, and quarter.
- **Report navigation** – move between dashboard pages.
- **Reset Filters** – return the report to its default filter state.

## ▶️ How to Use the Files

1. Open `budget_forecast.xlsx` to review the source financial data.
2. Open `budget_forecast.pdf` to view the three dashboard pages.
3. To explore or modify the interactive report, open the original `.pbix` file in Power BI Desktop when it is available.

## 👤 Author

**Pranaya Vattimalla**

---

⭐ *A financial analysis project built to make budget tracking and forecasting easier to understand through interactive data visualisation.*
