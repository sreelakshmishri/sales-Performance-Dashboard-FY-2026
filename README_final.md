# Sales Dashboard (Excel)

An interactive Excel dashboard that analyses European sales data across regions, countries, product categories and sales channels.

## Files

| File | Description |
|------|-------------|
| `Excel__Sales_dashbard.xlsx` | The dashboard workbook (download and open in Excel) |

## Workbook structure

| Sheet | Purpose |
|-------|---------|
| **DashBoard** | Final dashboard with charts and slicers |
| **Data** | Raw sales data: 1,500 orders, 25 columns |
| **Analysis** | Pivot tables that feed the dashboard charts |

## Dataset

- **Period:** Jan 2025 to Dec 2026
- **Orders:** 1,500
- **Regions:** Eastern, Northern, Southern and Western Europe
- **Sales channels:** Online, Retail, Partner
- **Customer types:** New, Returning, Business
- **Product categories:** Technology, Office Supplies, Services, Consumer Goods, Accessories

**Columns:** Order ID, Order Date, Month, Month Name, Quarter, Year, Customer Type, Region, Country, Sales Channel, Product Category, Product, Units Sold, Unit Price, Gross Sales, Discount %, Discount Amount, Revenue, Gross Profit, Net Revenue, Net Profit, Order Status, Return Rate, Payment Method, Sales Rep.

## Key figures

| Metric | Value |
|--------|-------|
| Total revenue | 781,131 |
| Gross profit | 255,374 |
| Units sold | 4,593 |
| Top country by revenue | Spain (84,829) |
| Top category by revenue | Technology (379,744) |

## Skills used

- Pivot tables and GETPIVOTDATA
- Charts and slicers for interactive filtering
- Data cleaning and calculated columns (Revenue, Gross Profit, Net Profit)

## How to use

1. Download `Excel__Sales_dashbard.xlsx`.
2. Open it in Microsoft Excel (slicers need Excel 2013 or later).
3. Go to the **DashBoard** sheet and use the slicers to filter.
4. If the charts look stale, go to **Data → Refresh All**.
