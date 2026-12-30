# Inventory Management System

An Excel workbook that tracks stock for a small office supplies shop. It shows when to reorder each product and flags products that are not selling.

**Tool:** Excel (SUMIFS, COUNTIFS, IF, drop-down lists, conditional formatting, charts)
**Data:** Sample data made up for this project: 25 products and 786 stock movements from January to March 2025.

## What is in the workbook

| Sheet | What it has |
|---|---|
| Dashboard | Total stock value, products to reorder, slow-moving products, and a table and chart by category |
| Inventory | Current stock for every product, worked out with formulas. Red rows need to be reordered. |
| Products | Product list with unit cost, opening stock and reorder level (inputs) |
| Transactions | Every delivery ("In") and sale ("Out"). New rows can be added at the bottom. |

![Dashboard](Images/inventory_dashboard.png)

## How the formulas work

- **Current stock** = opening stock + stock in - stock out (stock in and out use `SUMIFS`).
- **Status** shows "Reorder" when current stock is at or below the reorder level.
- **Days of stock left** = current stock / average units sold per day in the last 30 days.
- **Slow-moving** means the product sold nothing in the 30 days before the report date.

## Results on 31 March 2025

- Total stock value is **$9,862**.
- **5 products** need to be reordered. Laptop Stand and A4 Paper have only **3 days** and **1 day** of stock left.
- **2 products** (Desk Organiser and Laminating Pouches) did not sell in the last 30 days.

## How to use

Open `Inventory_Management.xlsx` in Excel. Add new deliveries or sales on the Transactions sheet, or change the report date (yellow cell) on the Dashboard. All numbers update.
