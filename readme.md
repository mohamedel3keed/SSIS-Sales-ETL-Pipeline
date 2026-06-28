````md
# 🚀 SSIS Sales ETL Pipeline

> An end-to-end ETL pipeline built with **SQL Server Integration Services (SSIS)** to integrate, cleanse, and standardize sales data from multiple sources into SQL Server.

---

## 📌 Overview

This project demonstrates a complete ETL pipeline using **SSIS**.

The goal is to consolidate sales data received from **three different distributors**, where each source has a different file format, schema, and date format.

The pipeline extracts the data, standardizes it, performs data cleansing, calculates business metrics, and loads the final dataset into SQL Server.

---

## 🛠 Tech Stack

- SQL Server Integration Services (SSIS)
- SQL Server
- Excel Source
- Flat File Source
- Execute SQL Task
- Data Conversion
- Derived Column
- Union All
- OLE DB Destination

---

## 📂 Data Sources

| Source | File Type |
|---------|-----------|
| Distributor 1 | Excel |
| Distributor 2 | Excel |
| Distributor 3 | Flat File (.txt) |

---

## 🔄 ETL Workflow

```text
Execute SQL Task
        │
        ▼
Read Excel Source 1
        │
Read Excel Source 2
        │
Read Flat File Source
        │
        ▼
Data Type Conversion
        │
        ▼
Date Standardization
        │
        ▼
Union All
        │
        ▼
Data Cleansing
        │
        ▼
Calculate Total Amount
        │
        ▼
Load into SQL Server
```

---

## ⚙️ Transformations

### Execute SQL Task

Before running the pipeline, the destination table is truncated to ensure a clean Full Load.

```sql
TRUNCATE TABLE dbo.Sales
```

---

### Data Conversion

Used to standardize data types across all three sources.

---

### Date Standardization

The three sources contained different date formats.

| Source | Example |
|--------|---------|
| Excel | 10/7/2019 |
| Excel | 01-06-2019 |
| Flat File | 03062019 |

The Flat File stored dates as strings.

To solve this, a **Derived Column** transformation was used to rebuild the date.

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

After that, the value was converted to **DT_DBDATE** using Data Conversion.

---

### Union All

Merged the three data sources into one unified dataset.

---

### Derived Column

A business metric called **Total Amount** was created.

```text
Total Amount = Qty × Val
```

---

## 🧹 Data Quality

After loading the data, a validation process revealed invalid records containing:

- Negative Quantity
- Negative Value

This also produced negative **Total Amount** values.

To improve data quality, the **ABS()** function was applied.

```text
ABS(Qty)

ABS(Val)
```

The Total Amount calculation was updated from

```text
Qty * Val
```

to

```text
ABS(Qty) * ABS(Val)
```

This ensured that all business values are valid before loading.

---

## 📷 Screenshots

### Control Flow

![Control Flow](images/Control%20Flow.png)

---

### Data Flow

![Data Flow](images/Data%20Flow%20Task.png)

---

## 📦 Destination

The final cleaned dataset is loaded into SQL Server using **OLE DB Destination**.

Final Columns

- Item Code
- Date
- Qty
- Val
- Total Amount

---

## ✅ Results

- Integrated three heterogeneous data sources.
- Standardized multiple schemas.
- Unified different date formats.
- Improved data quality by removing invalid negative values.
- Calculated Total Amount during ETL.
- Loaded a clean, analytics-ready dataset into SQL Server.

---

## 📚 What I Learned

- Building end-to-end ETL pipelines using SSIS
- Working with heterogeneous data sources
- Data type standardization
- Handling multiple date formats
- Data cleansing using Derived Column
- Data Quality validation
- Business rule implementation
- Loading data into SQL Server

---

## 👨‍💻 Author

**Mohamed Elakeed**

Aspiring Data Engineer passionate about ETL, Data Warehousing, SQL Server, and building scalable data pipelines.

⭐ If you found this project helpful, feel free to star the repository.
````
