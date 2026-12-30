# Sapphire-IQ---Internship---1-st-project---Amazon-India-Dashboard
# Amazon India Sales & Performance Dashboard (Excel)

An interactive, management-ready Excel dashboard built for the **SapphireIQ** business case study. Designed for non-technical stakeholders (submitted by Manoj to Ravi), it provides a clear overview of sales, profitability, category/product drivers, order fulfillment status, revenue loss, payment channels, and geographic performance across India[cite: 6].

## Project Overview

- **Objective:** Enable leadership to monitor business performance at a glance without requiring technical expertise[cite: 6].
- **Dataset:** `Amazon Sales Data India.xlsx` (10,000 orders | Jan 1, 2024 – Aug 30, 2026)
- **Deliverable:** `Amazon_India_Dashboard_SapphireIQ-v2.xlsx`
- **Tools Used:** Microsoft Excel (Dynamic formulas: `SUM`, `COUNTIF`, `SUMIF`, `COUNTIFS`, `SUMIFS`, embedded charts, and executive styling)

---

## Key Headline Metrics (Jan 2024 – Aug 2026)

| Metric | Value |
| :--- | :--- |
| **Total Sales** | ₹15,57,89,894 (~₹15.58 Crore) |
| **Total Profit** | ₹3,31,67,008 (~₹3.32 Crore) |
| **Total Orders** | 10,000 |
| **Total Units Sold** | 24,926 |
| **Average Order Value (AOV)** | ₹15,579 |
| **Profit Margin %** | 21.3% |
| **Delivered / Shipped Orders** | 8,147 Delivered \| 868 Shipped |
| **Cancelled / Returned Orders** | 500 Cancelled (5.0%) \| 485 Returned (4.9%) |

---

## Workbook Structure

1. **`Executive Dashboard`**
   - Top-level KPI cards (Total Sales, Total Profit, Total Orders, Profit Margin %, AOV, Return Rate %).
   - Visual summary with 4 charts: Monthly Sales & Profit Trend, Category Sales vs. Profit, Order Status Breakdown, and State-wise Sales.
2. **`1_Sales_Profit` (Overall Sales & Profit Performance)**
   - Summary KPI table and a 32-month **Sales & Profit Trend** table (Jan 2024 – Aug 2026) with a line chart[cite: 7].
3. **`2_Category_Product` (Category & Product Performance)**
   - Breakdown across all 5 categories (*Apparel & Fashion*, *Beauty & Personal Care*, *Electronics & Mobiles*, *Home & Kitchen*, *Pantry & Groceries*) with a clustered column chart[cite: 8].
   - **Top 10 Products by Sales** ranked dynamically[cite: 8].
4. **`3_Order_Status` (Order Status & Revenue Loss)**
   - Breakdown of Delivered, Shipped, Returned, and Cancelled orders with a doughnut chart[cite: 9].
   - Key loss indicators (**Return Rate %**, **Cancellation Rate %**, and **Lost Revenue**)[cite: 9].
   - Category-wise Returns & Cancellations table[cite: 9].
5. **`4_Payment_Fulfill_Geo` (Payment, Fulfillment & Geographic Performance)**
   - **Payment Methods:** UPI, Credit/Debit Card, Cash on Delivery (COD), Net Banking, and Amazon Pay Later[cite: 10].
   - **Fulfillment Channels:** Amazon (FBA), Seller Flex, and Merchant (FBM)[cite: 10].
   - **State-wise Performance:** Orders, Sales, Profit, Margin %, and % of Total Sales across 10 Indian states with a horizontal bar chart[cite: 10].
6. **`Raw_Data`**
   - Original 10,000 transaction rows with helper columns (`Year`, `Month_Num`, `Month_Name`, `YearMonth`) powering all live formulas across the workbook.

---

## How to Use

1. Download `Amazon_India_Dashboard_SapphireIQ-v2.xlsx` from this repository.
2. Open the file in Microsoft Excel (or Google Sheets).
3. Start on the **`Amazon Dashboard`** tab for the high-level summary, then explore tabs `1`–`4` for detailed tables and breakdowns.
4. To refresh the dashboard with new data, paste updated records into the **`Raw_Data`** sheet matching the existing column layout—all KPIs, tables, and charts update automatically.

---

## Repository Contents

```text
├── Amazon_India_Dashboard_SapphireIQ-v2.xlsx   # Final Excel Dashboard workbook
├── Amazon Sales Data India.xlsx                # Raw source dataset (10,000 orders)
├── Amazon India Dashboard Sapphire IQ.pdf      # Business requirements document
└── README.md                                   # Project documentation
