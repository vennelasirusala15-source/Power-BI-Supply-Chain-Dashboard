# Supply Chain KPI Dashboard

A Power BI dashboard analyzing supply chain performance across four European distribution centers, built on a synthetic dataset of ~9,800 orders spanning 12 months.

![Dashboard overview](screenshots/dashboard_overview.png)

## Overview

This dashboard tracks core supply chain KPIs across warehouses, product categories, and suppliers to surface delivery performance, fulfilment reliability, and inventory efficiency trends.

**Key metrics:**
- **On-Time Delivery %** — share of orders delivered within the promised lead time
- **Order Fulfilment Rate** — share of orders successfully fulfilled
- **Avg Lead Time (Days)** — average actual lead time across all orders
- **Total Order Value (€)** — total order value across the period
- **Defect Rate %** — share of units flagged as defective
- **Inventory Turnover** — COGS relative to average inventory, by warehouse and category

## Data model

Star schema with two fact tables and two dimension tables:

| Table | Type | Description |
|---|---|---|
| `fact_orders` | Fact | ~9,800 order-level records: quantities, costs, lead times, delivery/fulfilment flags |
| `fact_inventory_monthly` | Fact | Monthly inventory snapshots per warehouse/category, used for turnover calculation |
| `dim_warehouses` | Dimension | 4 distribution centers (Rotterdam, Hamburg, Antwerp, Lyon) with region |
| `dim_suppliers` | Dimension | 10 suppliers with country of origin |

Relationships: `fact_orders` and `fact_inventory_monthly` both link to `dim_warehouses` on `WarehouseID`; `fact_orders` links to `dim_suppliers` on `SupplierID`.

## Dashboard layout

- **KPI cards** — On-Time Delivery %, Avg Lead Time, Order Fulfilment Rate, Total Order Value
- **Line chart** — On-Time Delivery % trend by warehouse over time
- **Bar chart** — Total Order Value by product category
- **Table** — Inventory turnover by warehouse and product category

## Tools

- Power BI Desktop (data model, DAX measures, report)
- Python (pandas, numpy) — synthetic dataset generation

## Files

```
supply-chain-kpi-dashboard/
├── power_bi_kpi_dashboard.pbix    # Power BI report file
├── data/
│   ├── fact_orders.csv
│   ├── fact_inventory_monthly.csv
│   ├── dim_warehouses.csv
│   └── dim_suppliers.csv
└── screenshots/
    └── dashboard_overview.png
```

## Note on data

All data in this project is synthetically generated for portfolio demonstration purposes and does not represent any real company or transactions.
