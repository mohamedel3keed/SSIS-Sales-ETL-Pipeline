# 🗄️ SSIS Sales Data Integration & Consolidation



An ETL pipeline built with **SQL Server Integration Services (SSIS)** that extracts sales transaction data from three distributors with different file formats, transforms and standardizes it, then loads it into a unified **Sales Data Warehouse** table.

---

## 📋 Business Requirement

The Sales and Data Analysis teams receive sales data from three distributors — each in a different file format, schema, and naming convention. The goal was to build an automated ETL solution that consolidates all sources into a single trusted table for reporting and analysis.

---

## 🗂️ Source Systems

| Source | Format | Key Columns |
|--------|--------|-------------|
| Distributor 1 | Flat File (.txt/.csv) | Customer Code, Item Code, **Date**, Qty, Val |
| Distributor 2 | Excel (.xlsx) | Date, Item Code, Item Name, Product Line, Client Code, Client Name, Region, QTY, Sales |
| Distributor 3 | Excel (.xlsx) | Client Code, Item Code, Item Name, Sales Type, **Date**, Quantity, Value |

---

## 🏁 Target Schema (Data Warehouse)

| Column | Description |
|--------|-------------|
| `Item Code` | Unique product identifier |
| `Date` | Standardized transaction date |
| `Qty` | Quantity sold (absolute value) |
| `Val` | Unit / sales value (absolute value) |
| `Total Amount` | Derived metric — `ABS(Qty) × ABS(Val)` |

---

## ⚙️ Pipeline Architecture

### Step 0 — Pre-load Truncate
An **Execute SQL Task** runs before the Data Flow to truncate the destination table, ensuring a clean load on every execution.

```sql
TRUNCATE TABLE SalesDataWarehouse
```

### Step 1 — Extract
Three separate source connections are configured:
- **Flat File Connection** → Distributor 1
- **Excel Connection** → Distributor 2
- **Excel Connection** → Distributor 3

---

### Step 2 — Transform

#### 2a. Date Standardization

Each source had a different date format, which required different handling:

| Source | Raw Format | Example | Solution |
|--------|-----------|---------|----------|
| Distributor 2 | `MM/DD/YYYY` | `10/7/2019` | Data Conversion → `DT_DBDATE` |
| Distributor 3 | `DD-MM-YYYY` | `01-06-2019` | Data Conversion → `DT_DBDATE` |
| Distributor 1 | `DDMMYYYY` (string) | `03062019` | **Derived Column** → then Data Conversion |

The Flat File date arrived as a plain string with no separators. A **Derived Column** transformation was used to parse it first:

```
SUBSTRING(Date, 5, 4) + "-" + SUBSTRING(Date, 3, 2) + "-" + SUBSTRING(Date, 1, 2)
```

This converts `03062019` → `2019-06-03`, which the Data Conversion component can then cast to `DT_DBDATE`.

#### 2b. Column Mapping

Each source uses different column names for the same business fields:

| Standard Field | Distributor 1 | Distributor 2 | Distributor 3 |
|---------------|--------------|--------------|--------------|
| `Qty` | `Qty` | `QTY` | `Quantity` |
| `Val` | `Val` | `Sales` | `Value` |

#### 2c. Data Quality — Handling Negative Values

During a data quality check after the initial load, **negative values** were found in both the `Qty` and `Val` columns, which caused `Total Amount` to also go negative.

**Fix applied in Derived Column transformation:**

```
-- Remove negatives from source columns
ABS(Qty)
ABS(Val)

-- Calculate Total Amount using absolute values
ABS(Qty) * ABS(Val)
```

> ⚠️ **Important:** Simply applying `ABS()` to the source columns is not enough — the `Total Amount` expression must also use `ABS()` on both operands, otherwise it still reads the original signed values.

---

### Step 3 — Merge (Union All)

A **Union All** transformation merges the three standardized data streams into a single dataset, mapping all source columns to the common schema.

---

### Step 4 — Aggregate (Uniqueness by Item Code)

After the Union All, an **Aggregate** transformation is applied to enforce uniqueness per `Item Code` across all distributor records.

Since the same item can appear multiple times across sources, the aggregation groups by `Item Code` and applies the following business rules:

| Column | Aggregation | Reason |
|--------|-------------|--------|
| `Item Code` | `GROUP BY` | Unique key |
| `Date` | `MAX(Date)` | Keep the most recent transaction date |
| `Qty` | `SUM(Qty)` | Total quantity sold across all distributors |
| `Val` | `SUM(Val)` | Total value across all distributors |
| `Total Amount` | `SUM(Total Amount)` | Total sales amount across all distributors |

---

### Step 5 — Load (OLE DB Destination)

The aggregated, deduplicated dataset is written to the **Sales Data Warehouse** table using an **OLE DB Destination** component.

---

## 🔁 Full Data Flow

```
[Execute SQL Task: TRUNCATE TABLE]
            │
            ▼
┌────────────────────────────────────────┐
│             DATA FLOW TASK             │
│                                        │
│  [Dist. 2 Excel Source]                │
│       │                                │
│  [Data Conversion: DT_DBDATE]          │
│       │                                │
│       │   [Dist. 3 Excel Source]       │
│       │        │                       │
│       │   [Data Conversion: DT_DBDATE] │
│       │        │                       │
│       │        │  [Dist. 1 Flat File]  │
│       │        │       │               │
│       │        │  [Derived Column:     │
│       │        │   Fix Date String]    │
│       │        │       │               │
│       │        │  [Data Conversion:    │
│       │        │   DT_DBDATE]          │
│       │        │       │               │
│       └────────┴───────┘               │
│                 │                      │
│           [Union All]                  │
│                 │                      │
│      [Derived Column 1:                │
│       ABS(Qty), ABS(Val),              │
│       Total Amount = ABS(Qty)*ABS(Val)]│
│                 │                      │
│          [Aggregate:                   │
│           GROUP BY Item Code,          │
│           MAX(Date), SUM(Qty),         │
│           SUM(Val), SUM(Total Amount)] │
│                 │                      │
│      [OLE DB Destination]              │
│      (Sales Data Warehouse)            │
└────────────────────────────────────────┘
```

---

## 🧗 Challenges & Solutions

| Challenge | Solution |
|-----------|----------|
| Three different file formats | Separate source connections per distributor |
| Inconsistent column naming | Column mapping in each Data Flow path |
| Three different date formats | Derived Column to reformat string date + Data Conversion |
| Flat File date stored as string | `SUBSTRING()` expression to extract year, month, day |
| Negative Qty and Val values | `ABS()` applied in Derived Column transformation |
| Total Amount still negative after ABS on columns | Updated expression to `ABS(Qty) * ABS(Val)` |
| Duplicate Item Codes across distributors | Aggregate transformation — GROUP BY Item Code with MAX/SUM rules |

---

## ✅ Business Outcome

- Single, standardized source of sales data across all distributors
- Eliminated manual consolidation effort
- Ensured data quality by removing invalid negative values
- Added `Total Amount` as a calculated business metric for downstream reporting
- Enforced uniqueness per `Item Code` using Aggregate transformation (MAX Date + SUM quantities/values)


---

## 🛠️ Tools & Technologies

- **SQL Server Integration Services (SSIS)**
- **Microsoft SQL Server**
- **Excel (.xlsx)** — source files
- **Flat File (.csv / .txt)** — source file
- **SSIS Components used:** Flat File Source, Excel Source, Data Conversion, Derived Column, Union All, **Aggregate**, OLE DB Destination, Execute SQL Task

---

"# SSIS_Sales_ETL_Pipeline" 
