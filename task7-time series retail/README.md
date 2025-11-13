# 🧠 Walmart Sales Time Series & Revenue Breakdown

## 📌 Project Overview
This project performs a comprehensive **time series analysis** of Walmart’s retail sales data to uncover **trends, seasonality, product-wise and region-wise patterns**, and to provide **simple sales forecasting**.  
The analysis is implemented in **Python** using `pandas`, `matplotlib`, and `statsmodels` for visual analytics and forecasting.

---

## 📂 Dataset
**Dataset Used:** `Walmart_Store_sales.csv`  
**Recommended Source:** [Walmart Sales Forecasting – Kaggle](https://www.kaggle.com/datasets)

| Column Name | Description |
|--------------|-------------|
| Store | Store ID number |
| Date | Date of the sales record |
| Weekly_Sales | Total sales for that week |
| Holiday_Flag | Indicates if the week includes a holiday |
| Temperature | Average temperature for the week |
| Fuel_Price | Average fuel price for the week |
| CPI | Consumer Price Index |
| Unemployment | Unemployment rate |

---

## 🧩 Key Objectives
- Analyze **sales trends**, **moving averages**, and **seasonal patterns**
- Perform **time series decomposition** to identify trend and seasonality
- Break down **revenue by product (Dept)** and **region (Store/Region)**
- Build simple **forecasting models** using Rolling Mean and Exponential Smoothing
- Visualize insights using **clear and interpretable charts**

---

## 🛠️ Tools & Libraries

| Library | Purpose |
|----------|----------|
| pandas | Data cleaning and time-based aggregation |
| numpy | Numerical computation |
| matplotlib | Static visualizations |
| statsmodels | Time series decomposition and forecasting |

---

## 📊 Visualizations & Insights

| No. | Visualization | Description |
|-----|----------------|-------------|
| 1️⃣ | Total Monthly Sales | Shows aggregated monthly sales over time |
| 2️⃣ | Rolling Averages | Highlights 3-month and 12-month moving averages |
| 3️⃣ | Seasonal Pattern | Displays recurring month-to-month patterns in sales |
| 4️⃣ | Top Stores Breakdown | Compares monthly performance of the top 6 stores |
| 5️⃣ | Forecasting | Predicts next 6 months using Rolling Mean & Exponential Smoothing |
| 6️⃣ | Time Series Decomposition | Splits data into Trend, Seasonality, and Residuals |
| 7️⃣ | Product Breakdown | Tracks monthly sales by top product categories |
| 8️⃣ | Regional Breakdown | Shows total sales trends by region |
| 9️⃣ | Product vs Region Heatmap | Compares sales intensity across products and regions |

---

## ⚙️ Features
✅ Automatically handles missing columns  
✅ Creates synthetic product categories (if `Dept` not found)  
✅ Creates synthetic regions (if no `Region` column exists)  
✅ Modular structure with clearly marked analysis steps  
✅ Optimized for **Google Colab** — all plots render inline  
✅ Includes **trend-based** and **smoothing-based** forecasting  

---

## 🚀 How to Run

1. **Upload Dataset:**  
   Upload `Walmart_Store_sales.csv` to your Google Colab session or working directory.

2. **Install Required Libraries:**
   ```bash
   pip install pandas numpy matplotlib statsmodels

---
## 📈 Sample Output Highlights

- 📊 Strong upward/downward **sales trends** identified  
- 🎄 Clear **seasonal peaks** during holiday months  
- 🧩 Synthetic regions and departments show **realistic segmentation**  
- 🔁 Forecasts align closely with **rolling average trends**

---

## 🔮 Possible Enhancements

- 📈 Integrate **ARIMA** or **Prophet** models for advanced forecasting  
- 💡 Add **interactive visualizations** using Plotly  
- 🔍 Perform **correlation analysis** with external factors such as CPI and Unemployment  
- 📊 Export insights to **Power BI** or **Tableau** for advanced dashboards  

---

## 🧾 Author & Credits

**Developed by:** Raahim Muzaffar Ishtiaq  
**Guided by:** [Elevvo Pathways]  
**Course:** Elevvo Data Analytics Internship  
**Tools Used:** Python, Google Colab, Pandas, Matplotlib, Statsmodels  

---

## 🏁 Conclusion

This notebook provides a **complete time-series-based retail sales breakdown and forecasting pipeline**.  
It demonstrates key data analytics skills including **data cleaning, visualization, forecasting, and business insight generation**.  
Overall, it serves as a **strong portfolio project** for roles in **Data Analytics, Business Intelligence, and Data Science**.