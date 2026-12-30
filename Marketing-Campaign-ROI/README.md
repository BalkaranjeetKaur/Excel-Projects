# Marketing Campaign ROI Dashboard

An Excel dashboard that compares Facebook ad campaigns by click rate, cost and return on investment (ROI).

**Tool:** Excel (SUMIFS, IFERROR, conditional formatting, charts)
**Data:** 1,143 Facebook ads from 3 campaigns of one anonymous company ([source](https://github.com/jiaxinyyy/marketing-mechanism/blob/main/KAG_conversion_data.csv))

## What is in the workbook

| Sheet | What it has |
|---|---|
| Dashboard | Overall results, tables by campaign, age group and gender, and 3 charts |
| Data | All 1,143 ads, with click rate and cost per click worked out by formulas |
| Notes | The data source and what each measure means |

Every number on the Dashboard is a formula. The data has no sales values, so the workbook uses an **assumption**: each approved conversion (a customer who bought) is worth **$100**. You can change this in the yellow cell, and every ROI updates.

![Dashboard](Images/marketing_dashboard.png)

## Key findings

- The company spent **$58,705** and got **1,079** approved conversions, so each one cost **$54.41**.
- **Campaign 916** is the cheapest: **$6.24** per approved conversion. Campaign 1178 costs **$63.83**, about 10 times more.
- People aged **30-34** are the cheapest to convert (**$30.88**). People aged **45-49** click the most, but cost the most to convert (**$99.76**).
- **Men** cost less to convert (**$41.44**) than women (**$69.70**).

## How to use

Open `Marketing_Campaign_ROI.xlsx` in Excel. Change the yellow cell on the Dashboard to test a different value per conversion.
