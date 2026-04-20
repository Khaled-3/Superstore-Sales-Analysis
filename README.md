# 🛒 Superstore Sales Analysis

> **Business Intelligence project** analyzing 9,994 sales transactions to uncover profit drivers, loss areas, and actionable recommendations.

---

## 📌 Project Overview

This project performs a full exploratory data analysis (EDA) on the Superstore dataset to answer key business questions:

- Which categories and regions are most profitable?
- What products are losing money despite high sales?
- Is discounting hurting our margins?
- Who are our best and worst customers?

---

## 📊 Key Findings

| Metric | Value |
|--------|-------|
| Total Sales | $2.30M |
| Total Profit | $286.40K |
| Total Orders | 5,009 |
| Total Customers | 793 |
| Top Category | Technology |
| Top Segment | Home Office |
| Best Sales Month | July 2017 |

### 🔴 Loss-Making Sub-Categories

| Sub-Category | Root Cause |
|---|---|
| Tables | High discounts (>20%) wiping out margins |
| Bookcases | High discounts (>20%) wiping out margins |
| Supplies | Low profit margin (-2.55%), worst in East Region |

---

## 💡 Business Recommendations

1. **Cap discounts** on Tables & Bookcases at 15% maximum
2. **Review Supplies pricing** strategy in the East Region
3. **Focus marketing budget** on Technology products — highest ROI
4. **Target Home Office segment** — highest profit margin among all segments

---

## 📈 Power BI Dashboard

An interactive 4-page dashboard built on the same dataset.

### Page 1 — Overview
![Overview](page1_overview.png)
> KPI cards + Profit by Region + Profit & Sales by Category + Monthly Trend

### Page 2 — Product Analysis
![Products](page2_products.png)
> Sales by Segment + Discount vs Profit scatter + Profit by Sub-Category

### Page 3 — Time Analysis
![Time](page3_time.png)
> Sales by Year + Profit by Quarter + Monthly Sales Trend by Year

### Page 4 — Customer Analysis
![Customers](page4_customers.png)
> Top 10 most profitable customers vs Worst 10 loss-making customers

---

## 🛠️ Tools & Technologies

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Pandas](https://img.shields.io/badge/Pandas-2.x-lightblue)
![Seaborn](https://img.shields.io/badge/Seaborn-0.12-green)
![PowerBI](https://img.shields.io/badge/Power%20BI-Dashboard-yellow)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange)

- **Python** — Data cleaning & analysis
- **Pandas** — Data manipulation
- **Matplotlib / Seaborn** — Visualizations
- **Power BI** — Interactive dashboard
- **Jupyter Notebook** — Development environment

---

## 📁 Project Structure

```
superstore-analysis/
│
├── data/
│   └── Sample - Superstore.csv
│
├── Superstore_Analysis.ipynb   ← Python EDA notebook
├── Superstore_Dashboard.pbix   ← Power BI Dashboard
├── page1_overview.png
├── page2_products.png
├── page3_time.png
├── page4_customers.png
└── README.md
```

---

## 🚀 How to Run

```bash
# 1. Clone the repo
git clone https://github.com/Khaled-3/superstore-analysis

# 2. Install dependencies
pip install pandas matplotlib seaborn jupyter

# 3. Launch Jupyter
jupyter notebook Superstore_Analysis.ipynb
```

For the Power BI Dashboard, open `Superstore_Dashboard.pbix` in Power BI Desktop.

---

## 📂 Data Source

[Superstore Dataset — Kaggle](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)

---

## 👤 Author

**Khaled Waleed** — Junior Data Analyst
📧 khaledwaleed509@gmail.com
🔗 [LinkedIn](https://www.linkedin.com/khaledwaleed0) | [GitHub](https://www.github.com/Khaled-3)
