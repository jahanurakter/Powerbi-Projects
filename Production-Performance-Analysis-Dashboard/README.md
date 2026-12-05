# Factory Production Monitoring Dashboard

> Tracking output, efficiency and quality across machines, operators and shifts.

A 4-page Power BI dashboard that analyses one year (Jan–Dec 2026) of factory production data. It answers one question: **are we hitting our production targets, and where are we losing output?**

---

## Table of Contents
- [Project Overview](#project-overview)
- [Business Questions](#business-questions)
- [Dataset](#dataset)
- [Data Model](#data-model)
- [Dashboard Pages](#dashboard-pages)
- [KPIs and DAX Measures](#kpis-and-dax-measures)
- [Key Insights](#key-insights)
- [Recommendations](#recommendations)
- [How to Open the Project](#how-to-open-the-project)
- [Repository Structure](#repository-structure)
- [Tools Used](#tools-used)
- [Author](#author)

---

## Project Overview
A manufacturing plant runs 15 machines, 12 operators and 2 shifts to produce 24 products. Management needs a single view of production performance. This dashboard turns raw production and target data into KPIs, trends and root-cause views.

**Scope covered (Production Analysis):**

| # | Requirement | Where |
|---|---|---|
| a | Production Achievement % | Executive Overview |
| b | Daily Production Qty (with Value) | Executive Overview |
| c | Machine-wise Production | Machine & Operator |
| d | Operator-wise Production | Machine & Operator |
| e | Shift-wise Production | Shift & Product |
| f | Product-wise Production | Shift & Product |
| g | Machine Utilization % | Executive Overview, Machine & Operator |
| h | Output per Machine | Machine & Operator |
| i | Output per Operator | Machine & Operator |
| j | Overtime | Executive Overview, Machine & Operator |
| k | Rework Rate % | Machine & Operator, Shift & Product |

---

## Business Questions
1. How much did we produce versus target, and how large is the gap?
2. In which months, machines, operators and products are we falling short?
3. Is the plant relying on overtime to cover the gap?
4. Is quality (rework) a problem, or is it stable?
5. Do the shifts perform differently?

---

## Dataset
Seven CSV files (see the `CSV Files` folder).

| File | Description |
|---|---|
| `Production.csv` | Fact table, 3,000 rows. Date, machine, operator, product, shift, regular/overtime/good/defective quantity, working and available machine hours |
| `Targets.csv` | Target quantity per date, machine, operator and product |
| `Machines.csv` | 15 machines, with machine code and type (ARC, MIG, CNC, etc.) |
| `Operators.csv` | 12 operators |
| `Products.csv` | 24 products, with price and category |
| `Categories.csv` | Product categories |
| `Shifts.csv` | Morning and Evening shift, with start and end times |

**Period:** 1 Jan 2026 – 31 Dec 2026.
**Data check:** `Good Qty + Defective Qty = Regular Qty + Overtime Qty` holds for all 3,000 rows.

---

## Data Model
Star schema. Dimension tables filter the two fact tables (`Fact_Production` and `Targets`).

- `Dim_Date` → `Fact_Production[ProductionDate]` and `Targets[TargetDate]`
- `Dim_Machines` → `MachineID` (Production and Targets)
- `Dim_Operators` → `OperatorID` (Production and Targets)
- `DimProducts` → `ProductID` (Production and Targets)
- `Dim_Categories` → `DimProducts[CategoryID]`
- `Shifts` → `Fact_Production[ShiftID]`

**Design choice:** `Targets` has 6 duplicate rows on date + machine + operator + product, so Production and Targets are **not** joined directly. They are linked only through the shared dimensions, which keeps Achievement % accurate.

**Limitation:** `Targets` has no `ShiftID`, so Achievement % cannot be split by shift. Shift analysis uses production quantity, rework and output per hour instead.

---

## Dashboard Pages

### 1. Executive Overview
High-level health check: Total Production Qty, Production Value, Achievement %, Total Overtime, Machine Utilization %, a Key Insights panel, Monthly Actual vs Target and the Daily Production trend with value.

### 2. Machine & Operator
Output per Machine, Output per Operator, Total Overtime, Rework Rate %, Operator-wise production, Overtime vs Machine Utilization by month and machine-wise production.

### 3. Shift & Product
Production Value, Output per Hour and Rework Rate %. A Decomposition Tree breaks production down by Shift → Category → Product. Shift-wise production, rework by shift and rework by product.

### 4. Target Performance
Target Qty vs Actual, Target Gap by product, and the Bottom 5 machines and operators by Achievement % (with a 100% reference line).

**Navigation:** a page navigator on the left side of every page (Ctrl + Click in Power BI Desktop).
**Slicers (synced on all pages):** Month, Machine, Category, Operator.

---

## KPIs and DAX Measures

```DAX
Total Production Qty = SUM(Fact_Production[RegularQuantity]) + SUM(Fact_Production[OvertimeQuantity])

Total Target Qty = SUM(Targets[TargetQuantity])

Production Achivement % = DIVIDE([Total Production Qty], [Total Target Qty])

Target Gap = [Total Production Qty] - [Total Target Qty]

Daily Production Qty with Value =
SUMX(
    Fact_Production,
    (Fact_Production[RegularQuantity] + Fact_Production[OvertimeQuantity])
        * RELATED(DimProducts[Price])
)

Machine Utilization % =
DIVIDE(SUM(Fact_Production[MachineWorkingHours]), SUM(Fact_Production[MachineAvailableHours]))

Output per Machine = DIVIDE([Total Production Qty], DISTINCTCOUNT(Fact_Production[MachineID]))

Output per Operator = DIVIDE([Total Production Qty], DISTINCTCOUNT(Fact_Production[OperatorID]))

Output per Hour = DIVIDE([Total Production Qty], SUM(Fact_Production[MachineWorkingHours]))

Total Overtime = SUM(Fact_Production[OvertimeQuantity])

Overtime % = DIVIDE([Total Overtime], [Total Production Qty])

Rework Rate % = DIVIDE(SUM(Fact_Production[DefectiveQuantity]), [Total Production Qty])

Months Below Target =
COUNTROWS(FILTER(VALUES(Dim_Date[Month Name]), [Production Achivement %] < 1))

Machines Below Target =
COUNTROWS(FILTER(VALUES(Dim_Machines[MachineCode]), [Production Achivement %] < 1))
```

**Definitions**
- *Production Qty* = Regular + Overtime quantity.
- *Rework Rate %* = Defective quantity ÷ total production.
- *Machine Utilization %* above 100% means machines ran longer than the available hours (overtime).

---

## Key Insights

| Metric | Result |
|---|---|
| Total production | **3.21M** units vs **3.27M** target |
| Production Achievement | **98.1%** (about 60.7K units short) |
| Months below target | **7 of 12** (weakest: Sep 87.0%, Jun 87.7%, Oct 89.3%) |
| Machines below target | **10 of 15** (lowest: MIG-3 88%, CNC-3 90%, ARC-4 90%) |
| Operators | Highest Md Rahim 111.7%, lowest Md Rakib 86.5% |
| Products below target | **13 of 24** (largest gap: Capsule Punch Back Panel, about −26.5K) |
| Rework Rate | **2.93%**, stable across machines (2.85–3.06%) and shifts (about 2.9%) |
| Machine Utilization | **~101%**, machines ran above available hours |
| Overtime | **322K units**, about 10% of output |
| Shift split | Evening 50.6%, Morning 49.4% |

**Story:** quality is stable, but the plant misses its production target in most months and on most machines, and overtime is being used to cover the gap. The problem is **output shortfall**, not quality.

---

## Recommendations
1. Review the three weakest machines (MIG-3, CNC-3, ARC-4) for downtime and maintenance issues.
2. Investigate the weakest months (Jun, Sep, Oct) for the causes of the shortfall: material, staffing or machine downtime.
3. Look at workload and training support for operators below 90% of target, and share practices from the top performers.
4. Reset targets or capacity for products with large persistent gaps.
5. Reduce reliance on overtime. A 10% overtime share still did not close the gap.

---

## How to Open the Project
1. Install **Power BI Desktop** (free, Windows).
2. Download or clone this repository.
3. Open `Factory-Production-Analysis.pbix`.
4. If Power BI shows a data-source error, go to **Home → Transform data → Data source settings** and point each source to the CSV files in the `CSV Files` folder, then click **Refresh**.
5. Use **Ctrl + Click** on the page navigator to move between pages.

---

## Repository Structure
```
Factory-Production-Monitoring-Dashboard/
├── CSV Files/
│   ├── Production.csv
│   ├── Targets.csv
│   ├── Machines.csv
│   ├── Operators.csv
│   ├── Products.csv
│   ├── Categories.csv
│   └── Shifts.csv
├── Factory-Production-Analysis.pbix
├── Screenshots/
│   ├── 1_Executive_Overview.png
│   ├── 2_Machine_Operator.png
│   ├── 3_Shift_Product.png
│   └── 4_Target_Performance.png
└── README.md
```

---

## Tools Used
- **Power BI Desktop**: data modelling, DAX, visuals
- **DAX**: measures and KPIs
- **CSV**: source data

---

## Author
**Jahanur Akter**

Course: Data Analyst

Contact: jahanurakter02@gmail.com
