# Manufacturing Production & Order Analysis Dashboard

> Tracking orders, rejections, machine use and shipments for a garment manufacturer.

A 4-page Power BI report on a garment manufacturer's production and order data. It covers order and cancellation trends, rejection patterns, machine utilization, work-in-progress and shipments by country.

---

## Table of Contents
- [Project Overview](#project-overview)
- [Business Questions](#business-questions)
- [Dataset](#dataset)
- [Data Quality](#data-quality)
- [Data Model](#data-model)
- [Dashboard Pages](#dashboard-pages)
- [KPIs](#kpis)
- [Key Insights](#key-insights)
- [Recommendations](#recommendations)
- [Dashboard Preview](#dashboard-preview)
- [How to Open the Project](#how-to-open-the-project)
- [Repository Structure](#repository-structure)
- [Tools Used](#tools-used)
- [Author](#author)

---

## Project Overview
A garment manufacturer receives orders from global buyers (Nike, Zara, H&M, Adidas and others), cuts, sews, finishes and packs them, and ships them to 15 countries. This project joins production, machine, order, work-in-progress and shipment data into one dashboard so that management can see **where output, quality and time are being lost**.

This is a learning project built during my Data Analysis course.

---

## Business Questions
1. How do orders and cancellations change month to month?
2. Where do rejections come from: fabric type, shift or supplier?
3. How well are machines used, and how much time do they sit idle?
4. Which buyers and countries drive order and shipment volume?
5. At which production stage do orders pile up?

---

## Dataset
Nine CSV files (see the `CSV Files` folder).

| File | Type | Description |
|---|---|---|
| `FactProduction.csv` | Fact | Input, output and reject quantity by order, fabric, machine, date and shift (52,500 rows) |
| `FactMachineUtilization.csv` | Fact | Running and idle hours per machine per day (21,000 rows) |
| `FactWIP.csv` | Fact | Quantity in each production stage and its aging in days (10,500 rows) |
| `FactTimeline.csv` | Fact | Start and end dates per order stage (26,250 rows) |
| `DimOrder.csv` | Dimension | Order date, buyer, delivery date, quantity, priority, status |
| `DimFabric.csv` | Dimension | Fabric type, colour, supplier, unit price, lead time in days |
| `DimMachine.csv` | Dimension | Machine type, capacity per day, installation date, status, floor |
| `DimGeography.csv` | Dimension | 23 cities with country, region and coordinates |
| `OrderGeography-.csv` | Bridge | Shipments per order, country, quantity and ship mode (8,197 rows) |

**Period:** 2024.

---

## Data Quality
The raw files are deliberately messy, so cleaning was a key part of this project.

| Issue found in the raw data | Example |
|---|---|
| Missing keys | 52 orders with no OrderID, 52 machines with no MachineID |
| Duplicate rows | 297 duplicate order rows, 2,984 duplicate production rows, 1,192 duplicate utilization rows |
| Inconsistent text | `Night`, `NIGHT`, ` Night `, `night` in Shift. The same in Status, Priority, Machine Type and Stage |
| Placeholder values | `-` and `?` instead of real values |
| Mixed date formats | `20240322`, `29/02/2024`, `Nov 23, 2024`, `22-Dec-2024` |
| Invalid numbers | 6,757 negative reject quantities, reject quantity up to 99,999, running hours up to 28 per day, negative idle hours |

**Cleaning steps (Power Query):** `[list the steps you applied, e.g. removed rows with no ID, removed duplicates, trimmed and standardised text, converted dates, handled negative values]`

---

## Data Model
Star schema with **four fact tables** (production, machine utilization, work in progress, timeline) that share the date, fabric, machine, order and geography dimensions. Shipments link orders to countries through a bridge table.

- A `DimDate` table filters all facts by year and month.
- A `Comparison` table supplies the goal (previous month) for each KPI card.
- A `Measure` table holds all KPI measures.

See `Visualization(Screenshots)/data-model.png`.

---

## Dashboard Pages

### 1. Dashboard Overview
Five KPI cards, four month-over-month KPI comparisons (orders, rejection, cancellation, machine utilization), rejection rate by fabric type, orders by top buyers, orders and cancellation rate by month, and a monthly production table with MoM growth.

### 2. Production Overview
Input vs output by month, reject quantity by shift, input quantity by supplier, production by machine type and order status split.

### 3. Machine Overview
Idle vs running hours by machine type, a machine utilization gauge, and a table of shipped quantity, quantity in stage and orders by country, buyer and ship mode.

### 4. Regional Performance
Map of shipped quantity by country, orders by work-in-progress stage and orders by country.

**Navigation:** icon buttons in the filter panel on the right.
**Slicers:** Year and Month.

---

## KPIs

| KPI | Meaning |
|---|---|
| Total Order | Number of orders |
| Cancellation Rate % | Cancelled orders ÷ total orders |
| Rejection Rate % | Rejected quantity ÷ input quantity |
| Machine Utilization Rate % | Share of machine hours spent running |
| Avg Lead Time Days | Average fabric lead time |
| MoM Production Growth | Change in production against the previous month |

---

## Key Insights

| Metric | Result |
|---|---|
| Total orders | **4,273** |
| Rejection rate | **5.18%** |
| Cancellation rate | **20.01%**, about 1 in every 5 orders |
| Average lead time | **25.35 days** |
| Rejection by fabric | Linen 5.34%, Wool 5.27%, Spandex 5.23%, Polyester 5.19% |
| Rejection by shift | Night 1.802M, Evening 1.799M, Morning 1.786M |
| Top buyers | Calvin Klein 452, Nike 439, Adidas 438 orders (each about a third) |
| Monthly production | Weakest: June (−20%), April (−13%), February (−13%). Strongest: December (+12%), May (+9%) |
| Biggest markets | United States (1,634 orders), United Kingdom (659), Netherlands (583), Japan (567), Germany (552) |
| Total shipped quantity | **43.99M** units across 15 countries |

**Story:** rejections are almost equal across fabrics and shifts, so there is no single quality culprit. The bigger problems are the **20% cancellation rate**, the **steep drops in production in some months**, and the **low machine utilization**.

---

## Recommendations
1. Investigate why 1 in 5 orders is cancelled (late delivery, quality or buyer changes) and set a target to reduce it.
2. Because rejections are spread evenly, tighten quality checks across all fabrics and shifts rather than in one place.
3. Look at the months with the sharpest production drops (June, April, February) for machine downtime or material delays.
4. Rebalance work or plan maintenance for machines with high idle hours.
5. Prioritise service for the United States, United Kingdom, Netherlands and Japan, which lead order and shipment volume.

---

## Dashboard Preview

### Data Model
![Data Model](Visualization%28Screenshots%29/data-model.png)

### Dashboard Overview
![Dashboard Overview](Visualization%28Screenshots%29/01.dashboard-overview.png)

### Production Overview
![Production Overview](Visualization%28Screenshots%29/02.production-overview.png)

### Machine Overview
![Machine Overview](Visualization%28Screenshots%29/03.machine-overview.png)

### Regional Performance
![Regional Performance](Visualization%28Screenshots%29/04.regional-performance.png)

---

## How to Open the Project
1. Install **Power BI Desktop** (free, Windows).
2. Download or clone this repository.
3. Open `Pbix File/Manufacturing-Production-&-Order-Analysis.pbix`.
4. If Power BI shows a data-source error, go to **Home → Transform data → Data source settings**, point each source to the files in the `CSV Files` folder, then click **Refresh**.

---

## Repository Structure
```
Manufacturing-Production-Order-Analysis/
├── CSV Files/
│   ├── DimFabric.csv
│   ├── DimGeography.csv
│   ├── DimMachine.csv
│   ├── DimOrder.csv
│   ├── FactMachineUtilization.csv
│   ├── FactProduction.csv
│   ├── FactTimeline.csv
│   ├── FactWIP.csv
│   └── OrderGeography-.csv
├── Pbix File/
│   └── Manufacturing-Production-&-Order-Analysis.pbix
├── Visualization(Screenshots)/
│   ├── 01.dashboard-overview.png
│   ├── 02.production-overview.png
│   ├── 03.machine-overview.png
│   ├── 04.regional-performance.png
│   └── data-model.png
└── README.md
```

---

## Tools Used
- **Power BI Desktop**: data modelling and visuals
- **Power Query**: data cleaning
- **DAX**: measures, KPI comparisons, MoM growth
- **CSV**: course-provided data

---

## Author
**Jahanur Akter**
Course: Data Analysis
Contact: `jahanurakter02@gmail.com` | LinkedIn: `https://www.linkedin.com/in/jahanur/`
