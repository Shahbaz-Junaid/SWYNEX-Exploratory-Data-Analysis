# SWYNEX – Exploratory Data Analysis

Task 2 of the SWYNEX Technologies Data Analyst Internship.

## Dataset
Adidas US Sales Dataset (cleaned in Task 1): 9,648 transactions, 2020-2021.

## Contents
- `SWYNEX-Exploratory-Data-Analysis.ipynb` – full analysis with outputs
- `cleaned_dataset.csv` – input data (output of Task 1)
- `eda_summary_tables.xlsx` – summary tables
- `images/` – all charts

## Key insights
1. $899.9M sales, $332.1M operating profit, 36.9% overall margin.
2. West Gear and Foot Locker generate ~51% of sales.
3. West is the largest region but has the lowest margin (33.2%); South has the highest (42.3%).
4. Online has the most transactions and best margin (39.0%); In-store has the highest sales.
5. Men's Street Footwear is the top product; Men's Athletic Footwear has the lowest margin.
6. NY, CA, FL and TX lead; Nebraska, Minnesota and Iowa trail.
7. 2021 sales were 3.9x 2020, driven mainly by 6.4x more transactions.
8. Larger sales carry lower margins (correlation about -0.36).

## Anomalies
- 3,886 rows (40.3%) have Total Sales = 10x Price x Units (all In-store rows).
- 653 high-value outliers (IQR), 4 zero-unit transactions.

## Tools
Python, Pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook
