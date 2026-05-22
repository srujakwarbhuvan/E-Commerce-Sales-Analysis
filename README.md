# Superstore E-Commerce Sales Analysis

End-to-end Excel analysis project covering data cleaning, 
pivot table analysis, and business insights on the Tableau 
Sample Superstore dataset (~9,995 rows).

## Dataset
Source: Tableau Sample Superstore on Kaggle
9,995 rows across Orders, People, and Returns sheets

## Project Structure
ecommerce-excel-analysis/

├── data/

    └── superstore_raw.csv

├── excel/

    └── ecommerce_analysis.xlsx

├── screenshots/

    ├── dashboard.png

     └── cleaning_log.png

└── README.md

## What Each Sheet Does
Orders / People / Returns - Original raw data, untouched
CLEANED DATA - Cleaned dataset with helper columns:
Ship Duration, Returned flag, Profit Margin %
ANALYSIS - 5 pivot tables covering category, 
trend, regional, segment, and shipping analysis
DASHBOARD - Visual summary with KPIs and charts
INSIGHTS - Plain English business findings

## Key Business Insights
1. Technology drives 36% of revenue with the highest 
   profit margin at 17.40% vs company average of 12.47%
2. Tables sub-category has -8.56% profit margin despite 
   strong sales, over-discounting destroying margin
3. Q4 (Oct–Dec) consistently shows highest sales spikes 
   every year, seasonal demand needs advance planning
4. Same Day shipping has lower margin (12.38%) than 
   First Class (13.93%), speed does not equal profit
5. Home Office has highest margin (14.03%) despite lowest 
   revenue, Consumer segment is over-discounted at 11.55%

## Tools Used
Microsoft Excel Online
Pivot Tables, VLOOKUP, MATCH, IFERROR, TEXT, DAYS formulas

## Dashboard Preview
 <img width="1162" height="617" alt="Screenshot 2026-05-22 135343" src="https://github.com/user-attachments/assets/93f180a9-f812-4d22-a456-742ef4961cba" />
