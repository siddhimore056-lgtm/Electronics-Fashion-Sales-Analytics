# Electronics-Fashion-Sales-Analytics
# Multi-Category Retail Sales Analytics System (Electronics & Fashion)

## 📊 Project Overview
This project is a comprehensive, end-to-end data analytics solution built entirely in Microsoft Excel. It integrates and analyzes fragmented retail performance data across two major consumer segments: **Electronics** and **Fashion**. The system manages data normalization, advanced formula-based 2D lookups, monthly trend tracking, and predictive forecasting to provide actionable business intelligence for inventory and revenue management.

---

## 🛠️ Key Features & Technical Skills Demonstrated

### 1. Interactive Executive Dashboard
* Built using **Pivot Tables**, **Pivot Charts**, and **Slicers** to allow dynamic cross-filtering by Region, Product Category, and Month.
* Designed with a clean, modern dark-mode user interface optimized for high-level corporate reporting and quick scannability.

### 2. Data Engineering & Integration (Power Query)
* Utilized **Power Query** to perform an inner join/merge between the raw `Sales Data` and `Product Master` datasets using `Product ID` as the primary key.
* Cleaned, transformed, and normalized the data to construct a unified, high-integrity `Master Data` source sheet.

### 3. Advanced Analytical Formulas
* **2D Dynamic Lookups:** Implemented nested `INDEX`, `MATCH`, and `XMATCH` functions on the `Lookups` sheet to dynamically retrieve specific product attributes based on real-time user selections.
* **Dependent Drop-downs:** Engineered conditional, cascading data validation lists to ensure user inputs seamlessly match the selected product categories.
* **Financial Metrics:** Handled volume-weighted pricing calculations using the `SUMPRODUCT` function to isolate the overall Weighted Average Selling Price ($₹39,646.32$).

### 4. Trend Analysis & Data Visualization
* **Conditional Formatting:** Applied formula-driven rules to automatically highlight high-growth months (>15% variance) and identify top-performing retail lines.
* **Sparklines:** Embedded micro-charts directly alongside the monthly summary tables for cell-level data density and immediate trend visualization.

### 5. Predictive Forecasting
* Leveraged Excel's native **Triple Exponential Smoothing (ETS)** algorithm to generate a 3-month forward sales projection (Months 13-15).
* Plotted **Upper Confidence Bounds** (Optimistic Revenue Target) and **Lower Confidence Bounds** (Conservative Floor) to build a robust risk-mitigation and supply-chain planning model.

---

## 📈 Key Insights from the Model
* **Revenue Vector:** Baseline cross-category retail sales are projected to grow by **23.37%** from Month 12 ($₹1.20$ Cr) to Month 15 ($₹1.49$ Cr).
* **Risk Envelope:** The statistical model establishes a performance ceiling near $₹1.99$ Cr and a baseline floor near $₹98.66$ Lakhs by Month 15 based on historical variance patterns in the Electronics and Fashion sectors.

---

## 📂 Repository Structure
* `PROJECT.xlsx` - The core interactive workbook containing all analytical sheets (Dashboard, Analysis, Lookups, Forecast).
* `README.md` - Technical project documentation and executive summary.
*
