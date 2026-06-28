````md
# 🚀 SSIS Sales Data Integration & Data Cleansing ETL

An end-to-end ETL pipeline built using **SQL Server Integration Services (SSIS)** to consolidate sales data from multiple distributors into a single standardized SQL Server table.

---

## 📌 Project Overview

This project simulates a real-world Data Engineering scenario where sales data is received from multiple distributors in different formats and schemas.

The ETL pipeline extracts, transforms, cleanses, and loads the data into a centralized SQL Server table that can be used for reporting and analytics.

---

## 🏗️ Architecture

```text
                 Execute SQL Task
             (TRUNCATE Destination Table)
                       │
                       ▼
                Data Flow Task
                       │
        ┌──────────────┼──────────────┐
        │              │              │
        ▼              ▼              ▼
   Excel Source    Excel Source   Flat File Source
        │              │              │
        ▼              ▼              ▼
 Data Conversion  Data Conversion  Derived Column
        │              │              │
        │              │      Rebuild Date String
        │              │              ▼
        │              │      Data Conversion
        └──────────────┼──────────────┘
                       ▼
                   Union All
                       ▼
                Derived Column
          (Data Cleansing + Business Logic)
                       ▼
               OLE DB Destination
```

---

## 📷 Control Flow

![Control Flow](images/Control%20Flow.png)

The package starts with an **Execute SQL Task** that truncates the destination table before every execution, ensuring a clean full-load process.

After that, the **Data Flow Task** performs all extraction, transformation, cleansing, and loading operations.

---

## 📷 Data Flow

![Data Flow](images/Data%20Flow%20Task.png)

---

# 📂 Source Systems

The ETL process integrates data from **three different sources**.

| Source | File Type |
|---------|-----------|
| Distributor 1 | Excel |
| Distributor 2 | Excel |
| Distributor 3 | Flat File (.txt) |

---

# ⚠️ Challenges

The incoming data contained several real-world data integration challenges.

## 1️⃣ Different Schemas

Each distributor used different column names for the same business concepts.

Example:

| Source | Quantity Column | Value Column |
|---------|----------------|--------------|
| Excel 1 | Qty | Sales |
| Excel 2 | QTY | Value |
| Flat File | Qty | Val |

These columns were mapped into one standardized schema before loading.

---

## 2️⃣ Different Date Formats

Each source stored dates differently.

Excel Source 1

```text
10/7/2019
```

Excel Source 2

```text
01-06-2019
```

Flat File Source

```text
03062019
```

The Excel sources were converted directly using **Data Conversion**.

The Flat File date was stored as a string, so a **Derived Column Transformation** was used to reconstruct the date into a SQL-compatible format.

```sql
SUBSTRING(Date,5,4)
+ "-"
+ SUBSTRING(Date,3,2)
+ "-"
+ SUBSTRING(Date,1,2)
```

Result

```text
2019-06-03
```

After rebuilding the value, the **Data Conversion** transformation successfully converted it to **DT_DBDATE**.

---

# 🔄 Transformations

## ✅ Execute SQL Task

Before loading the new data, the destination table is truncated.

```sql
TRUNCATE TABLE dbo.Sales
```

This guarantees a clean Full Load every time the package runs.

---

## ✅ Data Conversion

Used to standardize data types coming from different sources.

Converted:

- Date
- Quantity
- Value

to SQL Server compatible data types.

---

## ✅ Union All

Merged the three transformed data streams into a single unified dataset.

---

## ✅ Derived Column

A new business metric called **Total Amount** was created.

Initially:

```text
Total Amount = Qty * Val
```

---

# 🧹 Data Cleansing

After loading the data, a data quality check revealed invalid records.

Negative values existed in:

- Quantity
- Value

This produced negative **Total Amount** values, which are considered invalid business data.

To resolve this issue, the **ABS()** function was applied.

Quantity

```text
ABS(Qty)
```

Value

```text
ABS(Val)
```

However, **Total Amount** was still being calculated using the original values.

The expression was updated to:

```text
ABS(Qty) * ABS(Val)
```

This ensured:

- Positive Quantity
- Positive Value
- Positive Total Amount

The final dataset successfully passed all data quality checks.

---

# 💾 Destination

The cleaned and standardized dataset is loaded into SQL Server using **OLE DB Destination**.

Final Columns

- Item Code
- Date
- Qty
- Val
- Total Amount

---

# 🛠️ Technologies Used

- SQL Server Integration Services (SSIS)
- SQL Server
- Excel Source
- Flat File Source
- Data Conversion
- Derived Column
- Union All
- Execute SQL Task
- OLE DB Destination

---

# 📈 ETL Workflow

```text
Extract
   │
   ▼
Standardize Schema
   │
   ▼
Convert Data Types
   │
   ▼
Standardize Date Formats
   │
   ▼
Merge Sources
   │
   ▼
Clean Invalid Data
   │
   ▼
Calculate Total Amount
   │
   ▼
Load into SQL Server
```

---

# ✅ Results

✔ Consolidated data from three heterogeneous data sources.

✔ Standardized different schemas.

✔ Unified multiple date formats.

✔ Cleaned invalid negative values.

✔ Created a business metric (**Total Amount**) during ETL.

✔ Loaded clean, analytics-ready data into SQL Server.

---

# 📚 Key Learnings

Throughout this project, I gained hands-on experience with:

- Building end-to-end ETL pipelines using SSIS
- Working with heterogeneous data sources
- Data type standardization
- Handling inconsistent date formats
- Data cleansing using Derived Column transformations
- Applying business rules during ETL
- Performing data quality validation
- Loading clean data into SQL Server
- Implementing a Full Load strategy using Execute SQL Task

---

## 👨‍💻 Author

**Mohamed Elakeed**

Aspiring Data Engineer passionate about building reliable ETL pipelines, data warehousing solutions, and scalable data platforms.

Feel free to connect or provide feedback!
````
