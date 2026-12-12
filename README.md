# Inventory Planning Excel Template & Reorder Point (ROP) Calculator for Ecommerce, Shopify & Amazon FBA

An **Inventory Planning Excel Template, Demand-Adaptive Reorder Point (ROP) Calculator, and Statistical Safety Stock Workbook (`.xlsx`)** built for DTC ecommerce brands, Shopify merchants, Amazon FBA sellers, inventory planners, and supply chain managers. It connects 30/90-day sales momentum forecasting, promotional multipliers, statistical safety stock, vendor-specific lead times, Minimum Order Quantity (MOQ) constraints, and working-capital purchase commitments inside one structured offline workbook.

**Try the workflow:** [Open the Interactive Browser Trial Experience](https://hyvoid.github.io/inventory-planning-reorder-point-excel/) — Explore a representative demand-adaptive ROP and replenishment workflow in your browser to see how sales velocity, lead times, safety stock, and cash exposure interact. This browser trial demonstrates the problem-solving process; it does not include the full seven-worksheet Excel architecture, bulk historical sales ingestion, dynamic SKU spill automation, or offline weekly procurement archiving.

**Use the Excel workbench:** [Get the Inventory Planning & Reorder Point Excel Workbook (`.xlsx`)](https://www.theseusworkshop.com/l/rklhag?utm_source=github&utm_medium=GitHub%20README&utm_campaign=readme%20new%20launch&utm_content=demand-adaptive-inventory) — Run recurring weekly restock reviews locally on your own Shopify, Amazon FBA, or ERP sales exports while keeping supplier costs, inventory balances, and purchasing commitments offline.

---

## Browser Demo vs. Excel Workbook at a Glance

The **Browser Demo** (hosted via GitHub Pages) is a lightweight trial experience designed to walk through the core replenishment and reorder-point math before you adopt the spreadsheet. The **Excel Workbook (`.xlsx`)** is the complete offline operational tool spanning seven coordinated worksheets (`Setup_Config`, `Sales_Import`, `Inventory_Status`, `Forecast_Engine`, `Inventory_Planner`, `Cash_Flow_Impact`, and `Dashboard`).

| Capability / Component | Browser Demo (Trial Experience) | Excel Workbook (`.xlsx`) |
| :--- | :---: | :---: |
| **Best For** | Exploring how 30/90-day velocity, lead times, and MOQs affect reorder triggers | Running recurring weekly restock planning, safety stock updates, and PO cash reviews on real store data |
| **Access & Format** | Free browser walkthrough (no installation or signup required) | Local Microsoft Excel `.xlsx` workbook (available via [Theseus Workshop](https://www.theseusworkshop.com/l/rklhag?utm_source=github&utm_medium=GitHub%20README&utm_campaign=readme%20new%20launch&utm_content=demand-adaptive-inventory)) |
| **Privacy & Offline Use** | Runs in a web browser; use synthetic test figures only | Runs fully offline on your local computer; SKU unit costs, sales history, and PO budgets stay in your own files |
| **Save & Weekly Procurement Archiving** | Session-based trial only | Save unlimited local snapshots and reuse across weekly or monthly restock cycles |
| **Centralized SKU & Supplier Master** | Representative sample inputs | Dedicated `Setup_Config` sheet driving dynamic SKU spill expansion across all downstream sheets |
| **30/90-Day Sales Momentum & Promo Forecast** | Simplified interactive preview | Automated `Sales_Import` and `Forecast_Engine` calculating 30-day vs. 90-day trend factors and campaign multipliers |
| **Statistical Safety Stock & Dynamic ROP** | Representative calculation | Full `Inventory_Planner` computing daily demand standard deviation ($\sigma$), $Z$-score service levels, safety stock, and lead-time ROP |
| **On-Hand + In-Transit Netting & MOQ Sizing** | Basic reorder illustration | Dedicated `Inventory_Status` and `Inventory_Planner` netting in-transit POs and rounding deficits to MOQ and lot multiples |
| **Working Capital & Turnover Analysis** | Basic summary view | Dedicated `Cash_Flow_Impact` calculating inventory valuation, total PO cash commitment, and inventory turns |
| **Dynamic `ORDER NOW` Action List & Formulas** | Fixed web interface | Automated `Dashboard` action queue with inspectable native Excel formulas (`MAP`, `LAMBDA`, `LET`, `FILTER`, `HSTACK`, `XLOOKUP`) |

*Note: Current pricing, licensing, and delivery details for the Excel workbook are listed on the [official product page](https://www.theseusworkshop.com/l/rklhag?utm_source=github&utm_medium=GitHub%20README&utm_campaign=readme%20new%20launch&utm_content=demand-adaptive-inventory).*

---

## What It Helps You Track

Static reorder spreadsheets fail modern DTC, Shopify, and Amazon FBA operations because sales velocity shifts quickly during paid ad scaling and overseas transit lead times span months. This workbook resolves six recurring inventory replenishment and capital-allocation questions:

| User Question / Inventory Pain Point | What the Workbook Handles | Result or Decision Supported |
| :--- | :--- | :--- |
| **When should we reorder each SKU to prevent stockouts during lead time?** | Combines 30-day vs. 90-day trend-adjusted daily demand with SKU-specific supplier lead times and statistical safety stock in `Forecast_Engine` and `Inventory_Planner`. | Calculates a dynamic **Reorder Point (ROP)** that triggers `ORDER NOW` alerts while warehouse stock still looks healthy on the surface. |
| **How much safety stock does each SKU actually need?** | Computes historical daily sales standard deviation (`STDEV.S`) and converts your target service level into a statistical $Z$-score (`NORM.S.INV`) scaled by $\sqrt{\text{Lead Time}}$. | Sizes **statistical Safety Stock** per SKU based on actual demand volatility rather than blanket guesses. |
| **Are we accidentally double-ordering stock that is already in transit?** | Sums current warehouse on-hand stock with open in-transit PO quantities in `Inventory_Status` before testing against ROP. | Evaluates true **Available Inventory (`On-Hand + In-Transit`)** so open overseas shipments are counted before placing new orders. |
| **How much should we order given supplier MOQs and lot rounding?** | Evaluates target replenishment coverage plus safety stock against available inventory, then applies vendor MOQ bounds and upward lot rounding (`CEILING`). | Outputs operationally valid **Suggested Purchase Quantities** ready for supplier PO drafting. |
| **How much working capital is required to fund this week's purchase orders?** | Multiplies each suggested PO quantity by `Unit Cost` and computes total inventory valuation and inventory turnover in `Cash_Flow_Impact`. | Gives founders and CFOs immediate visibility into **Total Purchase Commitment** and **Open-to-Buy (OTB)** cash exposure before approving vendor deposits. |
| **Which SKUs need immediate action this Monday morning?** | Filters every SKU flagged `ORDER NOW` dynamically into a clean purchasing table on `Dashboard`. | Consolidates SKU, Product Name, Suggested Quantity, and Estimated Purchasing Cost into one prioritized **PO Action List**. |

---

## Quick Start Workflow

The workbook uses a clean one-way data pipeline—**Configuration -> Operational Data -> Forecasting -> Replenishment Planning -> Cash Flow & Executive Dashboard**—so you can run weekly restock cycles in four steps:

### Step 1: Configure SKU Master Data, Lead Times & Service Levels (`Setup_Config`)
Enter your catalog's authoritative planning parameters once in `Setup_Config`:
- **Product & Vendor Mapping:** Unique SKU code, Product Name, and Supplier.
- **Replenishment Rules:** Supplier Lead Time (days), Minimum Order Quantity (MOQ), Target Service Level (e.g., $95\%$), Unit Cost, and Selling Price.

Every downstream worksheet references the dynamic SKU spill range generated from `Setup_Config`—no manual row copying required when adding new SKUs.

### Step 2: Import Sales History & Current Stock / In-Transit Positions (`Sales_Import` & `Inventory_Status`)
Export recent unit sales history (at least 90 days recommended) from Shopify, Amazon Seller Central, Cin7, NetSuite, or your ERP and paste dates, SKUs, and quantities into `Sales_Import`. Enter current **On-Hand Warehouse Stock** and **In-Transit PO Quantities** in `Inventory_Status`, plus any planned **Promotion Multipliers** in `Forecast_Engine`.

### Step 3: Review Automated Forecasts, Safety Stock, ROP & Cash Exposure (`Forecast_Engine`, `Inventory_Planner`, `Cash_Flow_Impact`)
With Excel calculation set to **Automatic**, inspect the calculated engine sheets:
- **Momentum Forecast (`Forecast_Engine`):** 30-day average, 90-day average, Trend Factor, and Forecast Daily Demand.
- **Replenishment Triggers (`Inventory_Planner`):** Lead-Time Demand, statistical Safety Stock, Reorder Point (ROP), `ORDER NOW` / `OK` status, and MOQ-adjusted Suggested Purchase Quantity.
- **Financial Impact (`Cash_Flow_Impact`):** On-hand Inventory Value, PO Purchase Commitment, and annualized Inventory Turns.

### Step 4: Act on the Prioritized PO List & Archive Weekly (`Dashboard`)
Open `Dashboard` to review total alert counts, total inventory value, total purchase commitment, and the dynamically filtered **`ORDER NOW` Purchase Action List**. Validate cash constraints against your Open-to-Buy budget before issuing supplier POs, and save dated local copies to maintain a weekly procurement record.

> **Browser Demo vs. Full Excel Scope:** You can test a simplified version of Steps 1–3 interactively in the [Interactive Browser Trial Experience](https://hyvoid.github.io/inventory-planning-reorder-point-excel/). Full multi-SKU historical sales imports, statistical standard-deviation safety stock (`STDEV.S` / `NORM.S.INV`), dynamic SKU spill expansion, cash-flow turnover analytics, and local weekly archiving require the [Excel Workbook (`.xlsx`)](https://www.theseusworkshop.com/l/rklhag?utm_source=github&utm_medium=GitHub%20README&utm_campaign=readme%20new%20launch&utm_content=demand-adaptive-inventory).

---

## The Business Logic & Methodology

### The Industry Logic Behind Demand-Adaptive Inventory Planning (and 4 Costly Blind Spots)

> **Core Principle:** Inventory planning is not a warehouse counting exercise—it is a forward-looking **capital allocation decision**. Warehouse stock today only matters when evaluated against *future demand momentum*, *supplier lead-time depletion*, *statistical volatility*, and *cash commitment*.

Ecommerce and supply chain teams repeatedly oscillate between stockouts and cash-draining overstock because of four structural blind spots:

#### 1. The "Healthy Today" Blind Spot (Ignoring Lead-Time Depletion)
- **What happens in practice:** A planner sees $1{,}800$ units sitting in the warehouse with sales of $40$ units/day and postpones reordering because inventory looks ample.
- **Why the common approach fails:** Current physical stock is judged without subtracting expected consumption over the supplier's replenishment lead time. At a $70$-day overseas lead time, expected consumption is $40 \times 70 = 2{,}800$ units—far more than what is on hand.
- **The consequence:** Reordering is delayed until a stockout becomes mathematically unavoidable before the next container can arrive.
- **How this workbook addresses it:** `Inventory_Planner` calculates **Lead-Time Demand** ($D_{\text{LT}} = D_{\text{forecast}} \times L$) plus statistical **Safety Stock** ($SS$) to establish the **Reorder Point**:
  $$\text{ROP} = \left( D_{\text{forecast}} \times L \right) + SS$$
  triggering `ORDER NOW` while physical inventory still looks comfortable.

#### 2. The "Rearview-Mirror Average" Blind Spot (Static Historical Averages)
- **What happens in practice:** Purchasing quantities rely solely on a flat 90-day historical average ($30$ units/day) even after paid ads or seasonality push the last 30 days to $45$ units/day.
- **Why the common approach fails:** Flat long-term averages lag behind accelerating demand and ignore planned promotions—underestimating forward velocity by a trend factor of $45 / 30 = 1.50$.
- **The consequence:** High-ROAS marketing campaigns burn through stock ahead of schedule, wasting customer acquisition spend on out-of-stock product pages.
- **How this workbook addresses it:** `Forecast_Engine` blends recent velocity with momentum and campaign plans:
  $$\text{Trend Factor} = \frac{V_{30}}{V_{90}}, \quad D_{\text{forecast}} = D_{\text{base}} \times \text{Trend Factor} \times M_{\text{promo}}$$
  scaling forward projections upward automatically when short-term demand accelerates.

#### 3. The "Blanket Buffer & Duplicate Order" Blind Spot (Ignoring Volatility & In-Transit POs)
- **What happens in practice:** Planners apply an arbitrary 30-day safety buffer across both fast-moving erratic SKUs and steady slow movers, or reorder based solely on warehouse on-hand counts without netting open ocean shipments.
- **Why the common approach fails:** Arbitrary buffers under-protect volatile bestsellers while over-stocking stable items, and ignoring on-order containers triggers duplicate purchase orders.
- **The consequence:** Working capital locks up in slow-moving 3PL storage fees while core SKUs still run out during demand spikes.
- **How this workbook addresses it:** `Inventory_Status` nets **On-Hand + In-Transit** stock before evaluating ROP, while `Inventory_Planner` sizes safety stock statistically from actual daily sales standard deviation ($\sigma$), target service-level $Z$-score, and lead time ($L$):
  $$SS = Z \times \sigma \times \sqrt{L}$$

#### 4. The "Units Without Cash" Blind Spot (Treating Inventory Purely as Operations)
- **What happens in practice:** Operations approves a $4{,}000$-unit replenishment recommendation because stock is low, without reviewing the cash impact alongside it.
- **Why the common approach fails:** At a $\$18$ unit cost, $4{,}000$ units represent a $\$72{,}000$ purchase commitment. Separating unit replenishment from cash-flow exposure blindsides working capital.
- **The consequence:** Teams unintentionally trigger liquidity crunches while trying to prevent stockouts, or fund low-priority MOQs before hero SKUs.
- **How this workbook addresses it:** `Cash_Flow_Impact` multiplies every MOQ-bounded Suggested Purchase Quantity by `Unit Cost` ($Q_{\text{PO}} \times \text{Unit Cost}$) and surfaces total **Purchase Commitment** and **Inventory Turns** right beside the `ORDER NOW` list on `Dashboard`.

### Why Understanding Dynamic ROP Is Easy — But Applying It Yourself Breaks Down

The individual textbook equations for Reorder Point and Safety Stock are straightforward. Maintaining them accurately across a growing ecommerce catalog in a homemade spreadsheet breaks down because six variables constantly interact:

| Interacting Factor | What Goes Wrong in a DIY Spreadsheet / Manual Process | How This Workbook Handles It |
| :--- | :--- | :--- |
| **Rolling 30-Day vs. 90-Day Sales Windows** | Manually filtering date ranges from raw Shopify/Amazon exports every week introduces stale windows, missed dates, and broken `SUMIFS` references. | Uses `MAP()`, `LAMBDA()`, `TODAY()-30`, and `TODAY()-90` in `Sales_Import` to compute rolling daily velocities automatically across all active SKUs. |
| **Statistical Safety Stock per SKU** | Calculating daily sales standard deviation and matching service-level $Z$-scores manually across hundreds of SKUs usually degrades into static percentage guesses. | Runs `STDEV.S(FILTER(...))` and `NORM.S.INV(...)` per SKU dynamically inside `Inventory_Planner`, floored at zero to prevent invalid negative buffers. |
| **Catalog Expansion & Formula Dragging** | Adding a new SKU launch requires inserting rows, dragging formulas across seven tabs, and updating summary `SUM` ranges—creating silent `#REF!` or missed-SKU errors. | Drives every downstream sheet from one dynamic SKU spill range (`=FILTER(...)`) in `Setup_Config`, expanding automatically as new products are added. |
| **Coupling MOQ & Lot Rounding with Coverage** | Calculating a raw deficit of $142$ units ignores supplier MOQs (e.g., $500$ units) and case/lot rounding, forcing manual buyer overrides on separate tabs. | Evaluates target coverage plus safety stock minus available inventory inside `LET()`, applying `MAX(MOQ, CEILING(target_need, 10))` automatically when `Available <= ROP`. |
| **Connecting Replenishment to Cash Exposure** | Operations tracks units in one file while Finance estimates cash outflow in another, causing version drift during Open-to-Buy (OTB) budget approvals. | Links `Inventory_Planner` directly to `Cash_Flow_Impact` and `Dashboard` so every `ORDER NOW` SKU displays both suggested units and exact purchase commitment. |
| **Zero-Sales & Edge-Case Division Errors** | Newly launched or temporarily out-of-stock SKUs with zero 90-day sales cause `#DIV/0!` crashes in Trend Factor and Inventory Turns formulas. | Wraps trend ratios, standard deviations, and lookups with `IFERROR` and zero-denominator guards so edge-case SKUs never break the dashboard. |

### Static Legacy Spreadsheets vs. This Workbook

Experienced planners can build a replenishment sheet from scratch given enough setup time. The practical difference is how consistently the model adapts when ad velocity, lead times, and catalogs change:

| Real-World Challenge | Static Legacy Spreadsheets | How This Workbook Handles It |
| :--- | :--- | :--- |
| **Purchasing Trigger Logic** | Reorders from current on-hand counts or flat thresholds, missing lead-time depletion and in-transit containers. | Compares `On-Hand + In-Transit` available stock against Lead-Time Demand plus statistical Safety Stock. |
| **Demand Trend & Campaign Responsiveness** | Relies on flat 90-day or annual averages that lag behind paid social scaling or Q4 seasonality. | Combines 30/90-day trend momentum with configurable per-SKU Promotion Multipliers in `Forecast_Engine`. |
| **Vendor Lead-Time & MOQ Compliance** | Applies one blanket buffer across all suppliers and outputs unrounded unit deficits. | Tracks SKU-specific lead times, service levels, and MOQs in `Setup_Config`, rounding suggested POs cleanly. |
| **Cash-Constrained OTB Decisions** | Lists unit quantities separately from unit costs, delaying finance sign-off. | Displays SKU-level and total Purchase Commitment alongside Inventory Value and Inventory Turns—while leaving final OTB prioritization and vendor PO execution under your team's control. |

---

## Who Uses It & Supported Scenarios

### Intended Users

- **DTC Ecommerce Founders & Shopify / WooCommerce Merchants:** Prevent out-of-stock ad waste, coordinate 3PL stock levels, and size overseas factory reorders without adopting heavy SaaS forecasting suites.
- **Amazon FBA Sellers & Marketplace Operators:** Balance factory lead times, ocean/air transit windows, and 3PL staging inventory to reduce both stockouts and aged-inventory storage drag.
- **Inventory Planners, Demand Planners & Supply Chain Analysts:** Standardize dynamic Reorder Point (ROP) and statistical Safety Stock calculations inside a transparent, auditable Excel architecture.
- **Operations Managers & Purchasing Buyers:** Convert weekly sales exports and stock counts into MOQ-compliant, supplier-ready PO recommendations cleanly.
- **Ecommerce CFOs & Finance Controllers:** Audit purchasing requests against working-capital and Open-to-Buy (OTB) limits before releasing vendor deposits.

### Supported Scenarios

- **Q4 / BFCM Peak Season Forecasting:** Applying promotional demand multipliers ahead of high-spend campaigns to size long-lead overseas container orders in advance.
- **Supplier Lead-Time Shocks & Chinese New Year (CNY) Buffers:** Adjusting SKU-level lead times in `Setup_Config` to recalculate Safety Stock and Reorder Points across the entire catalog immediately.
- **Cash-Constrained Open-to-Buy (OTB) Prioritization:** Reviewing SKU-level Purchase Commitments on `Dashboard` to prioritize critical `ORDER NOW` items when quarterly procurement budgets are capped.
- **3PL & FBA Restock Coordination:** Netting warehouse on-hand stock with active in-transit shipments before triggering new factory POs.

### Scope Boundaries & Limitations

This workbook is a **tactical demand-planning, ROP, safety stock, and PO cash-exposure decision model** in Microsoft Excel. Out of the box, it is **not** intended as:

- A live barcode-scanning Warehouse Management System (WMS), multi-warehouse allocation/transfer router, or automated EDI purchase-order transmission platform.
- A live API-connected Shopify or Amazon SP-API sync tool (sales history and inventory counts are pasted/imported periodically).
- A full statutory ERP, landed-cost accounting general ledger, or multi-echelon committed-order reservation ledger *(if you need multi-location ATP, order reservations, and 5-tier transfer allocation, see [inventory-allocation-fulfillment-excel](https://github.com/HyVoid/inventory-allocation-fulfillment-excel) under Companion Tools below)*.
- **Excel Compatibility:** Relies on modern Excel dynamic-array, lambda, and array-shaping functions (`FILTER`, `MAP`, `LAMBDA`, `LET`, `HSTACK`, `XLOOKUP`, `STDEV.S`, `NORM.S.INV`). Requires **Microsoft 365**, **Excel 2024**, or **Excel for the Web**; Excel 2016, Excel 2019, and perpetual Excel 2021 without `MAP`/`LAMBDA`/`HSTACK` are not compatible.

---

## Technical Details

<details>
<summary><strong>For technical reviewers, Excel practitioners, and collaborators</strong></summary>

### Workbook Architecture (7 Worksheets Across 3 Core Layers)

The workbook enforces a strict one-way data flow with no backward writes or circular references:

```text
                MASTER DATA
                     │
                     ▼
                Setup_Config
                     │
     ┌───────────────┼───────────────┐
     ▼               ▼               ▼
Sales_Import  Inventory_Status  Static Parameters
     │               │
     └───────┬───────┘
             ▼
       Forecast_Engine
             │
             ▼
      Inventory_Planner
             │
     ┌───────┴───────┐
     ▼               ▼
Cash_Flow_Impact  Dashboard
```

| Layer | Worksheet | Primary Responsibility |
| :--- | :--- | :--- |
| Configuration | `Setup_Config` | Authoritative SKU master data, supplier mapping, lead time, MOQ, target service level, unit cost, and selling price |
| Operational Data | `Sales_Import` | Historical daily sales imported from Shopify, Amazon, ERP, or spreadsheets (`Date`, `SKU`, `Quantity`) |
| Operational Data | `Inventory_Status` | Current warehouse on-hand stock and open purchase orders already in transit |
| Calculation | `Forecast_Engine` | 30/90-day demand momentum trend factor, manual promotional multipliers, and forecast daily demand |
| Calculation | `Inventory_Planner` | Lead-time demand, daily demand standard deviation, $Z$-score, statistical safety stock, ROP, action status, and MOQ-rounded PO quantity |
| Financial Analysis | `Cash_Flow_Impact` | On-hand inventory valuation, suggested PO cash commitment, and annualized inventory turnover |
| Executive Output | `Dashboard` | `ORDER NOW` alert count, total inventory value, total purchase commitment, and dynamically filtered PO action list |

### Information Flow

```text
Sales History
      │
      ▼
30-Day & 90-Day Daily Sales Averages
      │
      ▼
Trend Factor & Promotion Multiplier
      │
      ▼
Forecast Daily Demand
      │
      ▼
Lead-Time Demand + Statistical Safety Stock
      │
      ▼
Reorder Point (ROP) vs. Available Inventory (On-Hand + In-Transit)
      │
      ▼
Purchase Recommendation (ORDER NOW / OK) & MOQ-Bounded Quantity
      │
      ├────────► Cash_Flow_Impact (Purchase Commitment & Turns)
      └────────► Dashboard (Dynamic PO Action List)
```

### Browser Trial Architecture vs. Excel Workbook

The GitHub Pages trial (`https://hyvoid.github.io/inventory-planning-reorder-point-excel/`) provides an interactive browser walkthrough demonstrating how demand velocity, lead times, safety stock, and MOQs interact on sample SKUs. It does not replicate the seven-worksheet dynamic-spill Excel architecture, bulk daily `Sales_Import` ingestion, `STDEV.S`/`NORM.S.INV` statistical safety stock formulas across an entire catalog, `Cash_Flow_Impact` turnover tracking, or local `.xlsx` saving.

### Illustrative Example Scenario

*The following worked example uses illustrative figures (not actual company results) to demonstrate the calculation sequence:*

A DTC home products brand imports 90 days of Shopify sales for a SKU sourced from China with a **70-day** production and freight lead time. Current warehouse on-hand stock is **2,350 units**, with **600 units** already in transit.

| Metric | Illustrative Value |
| :--- | :---: |
| 30-Day Average Daily Sales ($V_{30}$) | `52` units/day |
| 90-Day Average Daily Sales ($V_{90}$) | `40` units/day |
| Trend Factor ($V_{30} / V_{90}$) | `1.30` |
| Promotion Multiplier ($M_{\text{promo}}$) | `1.20` |
| Forecast Daily Demand ($52 \times 1.30 \times 1.20$) | `81` units/day *(rounded)* |
| Lead-Time Demand ($81 \times 70$) | `5,670` units |
| Statistical Safety Stock (from daily variability & service level) | `620` units |
| Reorder Point (`5,670 + 620`) | `6,290` units |
| Available Inventory (`2,350 + 600`) | `2,950` units |
| Deficit Below ROP (`6,290 - 2,950`) | `3,340` units |
| Status | **`ORDER NOW`** |

Even though $2{,}350$ warehouse units initially looked comfortable, available inventory sits $3{,}340$ units below ROP. `Inventory_Planner` flags `ORDER NOW`, bounds the recommended quantity against MOQ and lot rounding, and `Cash_Flow_Impact` immediately computes the required cash commitment so operations and finance can review the PO together.

### Formula Reference

Every downstream worksheet references the dynamic SKU spill range generated in `Setup_Config`.

#### 1. `Setup_Config` — Dynamic SKU Spill
```excel
=FILTER(B2:B100, B2:B100<>"")
```

#### 2. `Sales_Import` — Rolling 30-Day & 90-Day Daily Sales Averages
```excel
' 30-Day Average Daily Sales
=MAP(E2#, LAMBDA(sku, IFERROR(SUMIFS(C:C, B:B, sku, A:A, ">="&TODAY()-30)/30, 0)))

' 90-Day Average Daily Sales
=MAP(E2#, LAMBDA(sku, IFERROR(SUMIFS(C:C, B:B, sku, A:A, ">="&TODAY()-90)/90, 0)))
```

#### 3. `Inventory_Status` — Available Inventory (On-Hand + In-Transit)
```excel
=B2# + C2#
```

#### 4. `Forecast_Engine` — Trend Factor & Forecast Daily Demand
```excel
' Trend Factor (>1 growing, =1 stable, <1 declining)
=IFERROR(XLOOKUP(...) / IF(XLOOKUP(...)=0, 1, XLOOKUP(...)), 1)

' Forecast Daily Demand (Base Demand × Trend Factor × Promotion Multiplier)
=B2# * C2# * D2:D100
```

#### 5. `Inventory_Planner` — Statistical Safety Stock, ROP & MOQ-Bounded PO Quantity
```excel
' Lead-Time Demand
=B2# * C2#

' Historical Daily Sales Standard Deviation
=MAP(A2#, LAMBDA(sku, IFERROR(STDEV.S(FILTER(Sales_Import!C:C, Sales_Import!B:B=sku)), 0)))

' Service-Level Z-Score (e.g., 95% -> 1.65)
=MAP(A2#, LAMBDA(sku, NORM.S.INV(XLOOKUP(sku, Setup_Config!A2#, Setup_Config!G2#))))

' Statistical Safety Stock (Z × σ × √Lead_Time)
=ROUND(F2# * E2# * SQRT(B2#), 0)

' Reorder Point (Lead-Time Demand + Safety Stock)
=ROUND(D2# + G2#, 0)

' Purchase Recommendation Status
=MAP(A2#, LAMBDA(sku, IF(Available<=ROP, "ORDER NOW", "OK")))

' Suggested Purchase Quantity (MOQ-bounded & rounded upward to 10-unit lots)
=MAP(A2#, LAMBDA(sku, LET(
    avail, ..., rop, ..., moq, ..., daily, ..., ss, ...,
    target_need, (daily*30) + ss - avail,
    IF(avail<=rop, MAX(moq, CEILING(target_need, 10)), 0)
)))
```

#### 6. `Cash_Flow_Impact` & `Dashboard`
```excel
' Inventory Value & Purchase Commitment
=XLOOKUP(...) * XLOOKUP(...)

' Annualized Inventory Turns
=ROUND(sales_annual / on_hand, 1)

' Dashboard KPIs & Dynamic ORDER NOW Action List
=COUNTIF(Inventory_Planner!J2#, "ORDER NOW")
=SUM(Cash_Flow_Impact!C2#)
=SUM(Cash_Flow_Impact!B2#)
=FILTER(HSTACK(...), Inventory_Planner!J2#="ORDER NOW", "All inventory healthy")
```

### Validation Rules

| Field | Validation Rule | Error / System Behavior |
| :--- | :--- | :--- |
| SKU | Cannot be blank and must be unique | Row excluded from calculations |
| Lead Time | Integer $> 0$ | Forecast unavailable |
| MOQ | Positive integer | Purchase recommendation disabled |
| Service Level | Between $50\%$ and $99.9\%$ | $Z$-score cannot be calculated |
| Unit Cost | $\ge 0$ | Cash analysis returns `0` |
| Selling Price | $> 0$ | Margin analysis unavailable |
| Sales Date | Valid calendar date | Record ignored |
| Sales Quantity | Cannot be negative ($\ge 0$) | Record excluded |
| On-Hand Inventory | $\ge 0$ | Inventory warning generated |
| In-Transit Inventory | $\ge 0$ | Available inventory adjusted |
| Promotion Multiplier | Recommended range $0.5$–$3.0$ | Outside range highlighted for review |
| Forecast Daily Demand | Must not be negative | Purchasing recommendation suppressed |
| Safety Stock | Automatically floored at `0` | Negative values prevented |
| Reorder Point | Always recalculated | Manual editing discouraged |
| Suggested Purchase Quantity | Cannot be below MOQ when purchasing is required | Automatically rounded upward |

### Software Compatibility Note

Because the workbook relies on modern Excel dynamic-array, lambda, and array-shaping functions (`FILTER`, `MAP`, `LAMBDA`, `LET`, `HSTACK`, `XLOOKUP`, `STDEV.S`, `NORM.S.INV`), **Microsoft 365**, **Excel 2024**, or **Excel for the Web** is required for full automated functionality. Earlier perpetual versions (Excel 2016, Excel 2019, and perpetual Excel 2021 without `MAP`/`LAMBDA`/`HSTACK`) are not compatible.

</details>

---

## Questions, Feedback & Ongoing Product Updates

This product is maintained and improved through practical use and user feedback. If you use the tool, you can ask questions, suggest improvements, report issues, or follow product updates through the links below:

- **Questions & workflow fit:** [Ask about 30/90-day sales velocity, demand volatility, safety stock, reorder points, supplier lead times, MOQ rounding, in-transit inventory, or Open-to-Buy calculations](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/questions)
- **Ideas & improvements:** [Suggest replenishment scenarios, supplier constraints, demand signals, or working-capital outputs](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/ideas)
- **Report a bug or issue:** [Open the inventory-planning-reorder-point-excel issue form](https://github.com/HyVoid/inventory-planning-reorder-point-excel/issues/new?template=bug-report.yml) *(include the smallest reproducible example, Excel version, affected worksheet and input field, expected vs. actual result, and specify whether the issue occurred in the browser demo or Excel workbook)*
- **Product updates & changelog:** [Follow product updates](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/product-updates)

*Privacy & data handling reminder: Share synthetic or adequately de-identified examples only. Do not publish customer-level sales exports, supplier account details, purchase contracts, confidential SKU pricing, warehouse credentials, platform tokens, or personally identifiable information in public GitHub issues or discussions. Use synthetic SKU codes, quantities, dates, and unit costs. For browser-based tools, do not infer data storage, transmission, or retention behavior from the user interface alone—use synthetic data whenever uncertain.*

---

## About Theseus Workshop

**Practical industry frameworks, simplified into everyday Excel tools.**

Theseus Workshop turns established business and operational logic into practical, lightweight decision tools. Our focus is to make useful analysis accessible through familiar spreadsheets, with clear workflows and without unnecessary software complexity.

- **Get this tool:** [Inventory Planning & Reorder Point Excel Workbook](https://www.theseusworkshop.com/l/rklhag?utm_source=github&utm_medium=GitHub%20README&utm_campaign=readme%20new%20launch&utm_content=demand-adaptive-inventory)
- **Browse all toolkits:** [Theseus Workshop](https://www.theseusworkshop.com)

### Companion Tools

If your replenishment workflow connects to multi-location fulfillment, cross-warehouse reconciliation, assortment risk, or container loading, these adjacent tools cover related inventory decisions:

- **[inventory-allocation-fulfillment-excel](https://github.com/HyVoid/inventory-allocation-fulfillment-excel)** — Reconciles physical stock, order reservations, in-transit containers, and open POs across multiple locations to calculate ATP feasibility and net procurement needs.
- **[MULTI-NODE-INVENTORY-RECONCILIATION](https://github.com/HyVoid/MULTI-NODE-INVENTORY-RECONCILIATION)** — Reconciles inventory records across multiple operating nodes to pinpoint why locations disagree on stock positions.
- **[Cross-Border-DTC-Inventory-Governance-Console](https://github.com/HyVoid/Cross-Border-DTC-Inventory-Governance-Console)** — Reconstructs true purchasing demand by isolating pre-order obligations and expected returns from raw sales data.
- **[Retail-SKU-Concentration-Assortment-Diagnostic-Console](https://github.com/HyVoid/Retail-SKU-Concentration-Assortment-Diagnostic-Console)** — Identifies SKU concentration risk and assortment efficiency across retail product catalogs.
- **[Universal-3D-Cargo-Loading-Optimization-Simulator](https://github.com/HyVoid/Universal-3D-Cargo-Loading-Optimization-Simulator)** — Simulates 3D cargo loading configurations to improve container space utilization and shipping efficiency.

---

## License

The files in this repository are licensed under the **Apache License 2.0**.

You are free to use, modify, extend, and distribute repository materials covered by this license for personal or commercial purposes in accordance with its terms. See the [LICENSE](LICENSE) file for the complete license text. If packaged Excel deliverables downloaded via external store listings specify additional or separate terms, refer to the license documentation included with that package.

---

## Stay Connected with Theseus Workshop

This workbook is part of a wider collection of practical tools for recurring business decisions. **Theseus Workshop** turns established business and industry logic into straightforward Excel tools that everyday operators can use—without unnecessary software complexity.

If you would like to hear about new tools, practical workflow ideas, and updates from our work, you are welcome to follow along *(completely optional)*:

1. **Browse all toolkits:** [Theseus Workshop](https://theseusworkshop.com)
2. **Read the Journal:** [learn the magic here](https://blog.theseusworkshop.com/)
3. **subscribe to our latest updates:** [let's see what's cool next](https://theseusworkshop.com/subscribe)

Thank you again for being part of **Theseus Workshop**. We hope this workbook makes your inventory planning clearer, smoother, and more rewarding.
