# Marketing Campaign Analysis (Excel)

An end-to-end Excel analytics project: business understanding, data cleaning, analysis and a dashboard, looking at the return on 30 marketing campaigns and at 100 sales orders from 60 customers.

![Tools](https://img.shields.io/badge/Tool-Microsoft%20Excel-217346)

## Project workflow
1. **Business understanding**: problem statement, stakeholders, business questions and KPIs. See [BUSINESS_UNDERSTANDING.md](BUSINESS_UNDERSTANDING.md).
2. **Data cleaning**: raw files in `Raw Data/`, cleaned files in `Cleaned Data/`.
3. **Analysis**: `Analysis/marketing_campaign_analysis.xlsx`.
4. **Dashboard**: `Dashboards/marketing_dashboard.xlsx`.
5. **Insights and recommendations**: below.

## Repository structure
```
Marketing campaign analysis/
├── README.md
├── BUSINESS_UNDERSTANDING.md
├── Raw Data/          original files, untouched
├── Cleaned Data/      cleaned and flagged files
├── Analysis/          marketing_campaign_analysis.xlsx
└── Dashboards/        marketing_dashboard.xlsx
```

## Data cleaning
| Check | Result | Action |
|---|---|---|
| Blank cells | 0 in all three files | None needed |
| Duplicate rows / IDs | 0 | None needed |
| Text trimmed, number and date types confirmed | Done | Standardised |
| Revenue = Quantity × Unit_Price (sales) | 0 mismatches | None needed |
| Orders with unknown Customer_ID | 0 | None needed |
| Campaigns with more conversions than leads | 4 (Campaign_3, 16, 27, 28) | Kept and flagged in `Data_Quality_Flag` |
| Orders dated before the customer's signup date | 50 | Kept and flagged (`Before_Signup`) |
| Customer Total_Orders vs orders in sales file | 54 differ | Documented: lifetime totals vs a Jan to Apr 2024 extract |

Nothing was deleted. Questionable rows are flagged so they can be confirmed with the data owner. All checks are live formulas on the `Data_Checks` sheet.

## Analysis workbook
Every summary is a live Excel formula (`SUMIFS`, `COUNTIFS`, `INDEX/MATCH`, `IFERROR`, `SUMPRODUCT`), so it updates if the data changes.

| Sheet | Answers |
|---|---|
| Channel_Summary | Spend, revenue, profit, ROI, ROAS, cost per lead/conversion and conversion rate by channel |
| Campaign_Ranking | All 30 campaigns ranked by ROI, with flags |
| Sales_by_Product | Orders, units, revenue, share and average order value by product |
| Sales_by_Month | Monthly sales trend |
| Sales_by_Region | Customers, orders and revenue by region |
| Top_Customers | Top 10 customers by revenue |
| Data_Checks | Data-quality checks |
| Campaigns / Sales / Customers | Cleaned data with helper columns (ROI, Month, Region, flags) |

## Dashboard
`Dashboards/marketing_dashboard.xlsx` has a one-page **Dashboard** sheet with 8 KPI tiles and 6 charts: spend vs revenue by channel, ROI by channel, sales by month, sales by product, sales by region and the top 10 campaigns by ROI.

## Key findings
**Marketing**
- **$160,257** spent across 30 campaigns returned **$1,437,711** in campaign revenue: an overall **ROI of 797%** (ROAS 8.97x) and **$19.57** per conversion.
- **Google Ads** has the highest ROI (999%) and brought in the most revenue ($481K). **Instagram** (975%) and **Facebook** (900%) follow closely.
- **Email** has the lowest ROI (519%) and the highest cost per conversion ($26.12), even though it got the largest budget ($62.9K, 39% of spend).
- **Instagram** converts leads best (32.6%); Facebook converts worst (15.6%).
- Best campaign: **Campaign_4** (Facebook), with an ROI of 6,933% on $1,367 of spend.
- **3 campaigns lost money**: Campaign_18 (Facebook), Campaign_1 and Campaign_2 (both Email).

**Sales**
- **$218,744** from 100 orders, an average order value of **$2,187**.
- **Laptops** are the top product (29% of revenue); **Phones** are the smallest (13%).
- Monthly revenue was steady at about $61K to $69K for January to March. April is a partial month (to 9 April).
- **East** and **North** lead on revenue (27% each); **South** trails at 19% and has the lowest revenue per customer.
- The top 10 customers bring in 47% of revenue; Customer_60 alone brings in 7.5%.
- 8 of 60 customers placed no orders in this period.

## Recommendations
1. **Shift budget from Email to Google Ads and Instagram.** They return roughly $10–11 per dollar against about $6 for Email.
2. **Pause or rework the loss-making campaigns** (Campaign_1, Campaign_2 and Campaign_18) and study what Campaign_4, Campaign_25 and Campaign_27 did differently.
3. **Improve Facebook's lead-to-conversion rate.** It produces cheap leads ($2.58 each) but converts the fewest.
4. **Fix tracking before the next budget cycle.** Four campaigns report more conversions than leads, which suggests inconsistent attribution.
5. **Grow the South region** with targeted campaigns, and re-engage the 8 inactive customers.
6. **Protect top customers** with loyalty offers, since revenue is concentrated in a small group.

## Limitations
- Campaign data has no date or customer field, so it cannot be linked to individual sales.
- Sales cover about three months of 2024.
- The data is a practice dataset; flagged rows should be confirmed before real decisions are made.

## Tools
Microsoft Excel: SUMIFS, COUNTIFS, INDEX/MATCH, IFERROR, SUMPRODUCT, RANK, conditional formatting, Excel tables, charts.

## Author
Patience ([@PatienceAnono](https://github.com/PatienceAnono))
