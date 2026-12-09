# BikeStore sales and profitability | Power BI

This two-page report explores internet sales across products and sales territories. It answers three questions: How does revenue compare with the previous year? How much revenue comes from returning customers? Which product subcategories contribute the most gross profit?

[Download the Power BI report](https://github.com/helenaporras940-crypto/Power_BI_BikeStore_Dashboard/raw/refs/heads/main/Lab5_DataWarehousing.pbix) and open it in Power BI Desktop. Both pages include calendar year and sales territory filters.

## Report pages

| Page | What you can explore |
| --- | --- |
| Executive overview | Compare monthly sales revenue with the previous year. Three KPI cards show year-over-year sales growth, year-over-year change in gross margin, and repeat customer rate. A donut chart breaks revenue down by new and returning customers. |
| Product & Territory analysis | Compare gross profit across product subcategories, explore how revenue relates to profit in a scatter plot, and compare each territory’s sales revenue with its previous-year revenue. |

## Dashboard previews

### Executive overview

![Executive overview with sales growth, gross margin change, repeat customer rate, customer revenue split, and monthly sales trends](images/executive-overview.png)

### Product & Territory analysis

![Product and territory analysis with regional sales comparisons, product profitability, and gross profit by subcategory](images/product-territory-analysis.png)

## Try the report

1. On **Executive overview**, select a calendar year and a territory. Use the monthly revenue lines to find when sales pulled ahead of or fell behind the previous year.
2. Compare the repeat customer rate with the new-versus-returning revenue split. The card measures a share of customers, while the chart measures a share of revenue.
3. On **Product & Territory analysis**, select the same year and territory. Use the gross profit bars and the scatter plot together to see whether the highest-revenue subcategories also generate the most gross profit.

## Data model

The visuals use measures from `FactInternetSales` and slice those measures by calendar date (`DimDate`), sales territory (`DimSalesTerritory`), and product subcategory (`DimProductSubcategory`).

