# 🍔 Food Delivery – Sales Analysis 2026

End-to-end data analysis of 1 540 food delivery orders (Uber Eats, Deliveroo, Just Eat) across 6 French cities, from raw data to an interactive dashboard.

> ⚠️ The dataset is **fictional** and was generated for practice purposes.

## 🔗 Dashboard
👉 👉 [View the interactive dashboard on Tableau Public](https://public.tableau.com/app/profile/jamila.el.toblehy/viz/food_delivery_dashboard/FOODDELIVERYSALESANALYSIS2026)

![Dashboard](DASHBOARD.png)

## 🛠️ Pipeline
| Step | Tool | What I did |
|---|---|---|
| 1. Cleaning | Python (Pandas) | Removed 40 duplicates, handled missing values, standardised app and city names, converted amounts and dates |
| 2. Analysis | SQL (BigQuery) | Sales, market share and average basket by app, city and cuisine; monthly trend |
| 3. Visualisation | Tableau | Interactive dashboard with KPIs, filters by city and app |

## 📊 Key insights
- **Uber Eats leads the market** with 42.8% of sales, ahead of Deliveroo (37.2%) and Just Eat (20.1%).
- **Paris represents ~40% of total sales**; the other 5 cities each weigh 9–14%.
- **The average basket is almost identical across apps** (≈ 36–37 €): competition is about order volume, not basket size.
- **Sales peak in summer** (June–August).

## 📁 Files
- `food_orders_raw.csv` – raw data
- `food_orders_clean.csv` – cleaned data
- `DATA_CLEANING.ipynb` – Python cleaning notebook
- `analyses.sql` – BigQuery queries
- `food_delivery_dashboard.twbx` – Tableau workbook
