# Business Understanding

## Background
The business sells electronics (headphones, laptops, monitors, phones and tablets) and runs paid and owned marketing campaigns across four channels: Email, Facebook, Google Ads and Instagram. Marketing budget is limited, so leadership wants to know which campaigns and channels give the best return, and how sales are performing across products, months, regions and customers.

## Problem statement
Marketing spend is spread across 30 campaigns and 4 channels without a clear view of which ones pay back. At the same time, sales performance by product, region and customer is not being tracked in one place. The business needs a single, trustworthy view of campaign return and sales performance to decide where to put the next marketing dollar.

## Stakeholders
- **Marketing manager**: decides budget allocation across channels and campaigns.
- **Sales / commercial lead**: tracks product, regional and customer performance.
- **Leadership**: wants a one-page view of spend, return and revenue.

## Business questions
1. How much did we spend on marketing, and how much revenue did campaigns bring in?
2. Which channels deliver the highest ROI and the lowest cost per conversion?
3. Which individual campaigns perform best and worst, and are any losing money?
4. How efficiently do leads turn into conversions in each channel?
5. Which products drive the most sales revenue?
6. How do sales trend month to month?
7. Which regions and customers contribute the most revenue?
8. Is the data reliable enough to act on? What should be checked with the data owners?

## KPIs
| KPI | Formula | Why it matters |
|---|---|---|
| Marketing Spend | Sum of Spend_USD | Total investment |
| Campaign Revenue | Sum of Revenue_USD | Return attributed to campaigns |
| Profit | Revenue − Spend | Money made after marketing cost |
| ROI | (Revenue − Spend) ÷ Spend | Return per dollar spent, net of cost |
| ROAS | Revenue ÷ Spend | Revenue per dollar spent |
| Cost per Lead | Spend ÷ Leads | Cost to generate interest |
| Cost per Conversion | Spend ÷ Conversions | Cost to win a customer |
| Lead-to-Conversion rate | Conversions ÷ Leads | Funnel efficiency |
| Sales Revenue | Sum of Revenue in sales transactions | Actual product sales |
| Average Order Value | Sales Revenue ÷ Orders | Size of a typical order |
| Revenue share | Segment revenue ÷ total revenue | Concentration by product, region, customer |

## Data available
| File | Rows | Grain | Key fields |
|---|---|---|---|
| marketing_campaigns.xlsx | 30 | One row per campaign | Campaign, Channel, Spend_USD, Leads, Conversions, Revenue_USD |
| sales_transactions.xlsx | 100 | One row per order (1 Jan to 9 Apr 2024) | Order_ID, Order_Date, Customer_ID, Product, Quantity, Unit_Price, Revenue |
| customer_master.xlsx | 60 | One row per customer | Customer_ID, Region, Signup_Date, Total_Orders, Total_Spend |

Sales and customers join on `Customer_ID`. The campaign file has no customer, order or date field, so campaign results cannot be joined to individual sales. They are reported side by side.

## Success criteria
- A cleaned, documented copy of each dataset with data-quality issues flagged, not silently removed.
- An analysis workbook that answers each business question with live Excel formulas.
- A one-page dashboard leadership can read in under a minute.
- Clear, actionable recommendations.

## Assumptions and limits
- Campaign revenue is taken as reported (attribution method unknown).
- Sales cover only Jan to early Apr 2024; April is a partial month.
- Customer `Total_Orders` and `Total_Spend` look like lifetime figures and do not match the 2024 sales file.
