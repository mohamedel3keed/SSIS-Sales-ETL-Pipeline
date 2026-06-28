````md
<div align="center">

# 🚀 SSIS Sales ETL Pipeline

### End-to-End Sales Data Integration using SQL Server Integration Services (SSIS)

Integrating data from multiple heterogeneous sources, standardizing schemas, cleansing invalid records, and loading analytics-ready data into SQL Server.

![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)
![SSIS](https://img.shields.io/badge/SSIS-005C84?style=for-the-badge)
![ETL](https://img.shields.io/badge/ETL-Pipeline-blue?style=for-the-badge)
![Data Quality](https://img.shields.io/badge/Data-Quality-success?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

</div>

---

# 📖 Project Overview

Organizations often receive data from multiple external systems where each source follows its own structure, naming conventions, and data formats.

This project demonstrates a complete **ETL pipeline** built using **SQL Server Integration Services (SSIS)** that consolidates sales data from **three different distributors** into a single standardized SQL Server table.

During the ETL process, the pipeline:

- Extracts sales data from multiple file formats.
- Standardizes different schemas.
- Converts inconsistent date formats.
- Cleans invalid business values.
- Calculates business metrics.
- Loads clean, analytics-ready data into SQL Server.

---

# 🎯 Business Problem

The Sales department receives transaction data from three different distributors.

Each distributor provides sales data using a different file format and schema, making reporting and analysis difficult.

The objective was to automate the integration process by building a reusable ETL pipeline capable of producing a single trusted sales dataset.

---

# 🏗️ Solution Architecture

```text
                    Execute SQL Task
                (TRUNCATE Destination Table)
                           │
                           ▼
                     Data Flow Task
                           │
      ┌────────────────────┼────────────────────┐
      │                    │                    │
      ▼                    ▼                    ▼
 Excel Source 1      Excel Source 2      Flat File Source
      │                    │                    │
      ▼                    ▼                    ▼
 Data Conversion    Data Conversion     Derived Column
      │                    │                    │
      └────────────────────┼────────────────────┘
                           ▼
                    Date Standardization
                           ▼
                        Union All
                           ▼
                    Derived Column
                (Business Transformations)
                           ▼
                  OLE DB Destination
```

---

# ✨ Key Features

- 📥 Read data from multiple heterogeneous sources.
- 📊 Integrate Excel and Flat File datasets.
- 📅 Standardize multiple date formats.
- 🔄 Merge datasets using **Union All**.
- 🧹 Improve data quality by cleansing invalid values.
- ➕ Create business metrics during ETL.
- 💾 Load standardized data into SQL Server.
- ⚡ Perform a Full Load using Execute SQL Task.

---

# 🛠️ Technologies Used

| Category | Technology |
|----------|------------|
| ETL Tool | SQL Server Integration Services (SSIS) |
| Database | SQL Server |
| Source Files | Excel, Flat File (.txt) |
| Destination | SQL Server Table |
| Transformations | Data Conversion, Derived Column, Union All |
| Control Flow | Execute SQL Task |
| Destination Component | OLE DB Destination |

---

# 📂 Source Systems

| Source | File Type | Description |
|---------|-----------|-------------|
| Distributor 1 | Excel | Sales transactions |
| Distributor 2 | Excel | Sales transactions |
| Distributor 3 | Flat File | Sales transactions |

---

````
````md
# ⚙️ ETL Process

The ETL pipeline was designed to transform raw sales data from three different distributors into a single standardized dataset.

### 1️⃣ Initialize Destination

Before loading new data, an **Execute SQL Task** is executed to remove existing records from the destination table.

```sql
TRUNCATE TABLE dbo.Sales
```

This ensures that every execution performs a clean **Full Load**.

---

### 2️⃣ Extract Data

Sales data is extracted from:

- 📄 Excel Source 1
- 📄 Excel Source 2
- 📄 Flat File Source

Each source contains a different schema and different data formats.

---

### 3️⃣ Standardize Data Types

The Excel sources contained valid Date columns, so a **Data Conversion** transformation was used to convert them into **DT_DBDATE**.

The Flat File source stored the date as a string:

```text
03062019
```

A **Derived Column** transformation was used to rebuild the value into a SQL-compatible format.

```sql
SUBSTRING(Date,5,4)
+ "-"
+ SUBSTRING(Date,3,2)
+ "-"
+ SUBSTRING(Date,1,2)
```

Result:

```text
2019-06-03
```

The reconstructed value was then converted using **Data Conversion**.

---

### 4️⃣ Merge Sources

After standardizing the schema and data types, the three data streams were merged using **Union All** into a single pipeline.

---

### 5️⃣ Business Transformations

A **Derived Column** transformation was used to create a new business metric.

```text
Total Amount = Qty × Val
```

This calculation is performed during the ETL process before loading the data.

---

# 🧹 Data Quality

While validating the loaded data, several quality issues were identified.

## Issue 1 — Negative Quantity

Some records contained negative quantities.

Example

```text
Qty = -8
```

Solution

```text
ABS(Qty)
```

---

## Issue 2 — Negative Value

Some records contained negative sales values.

Example

```text
Val = -450
```

Solution

```text
ABS(Val)
```

---

## Issue 3 — Negative Total Amount

Although Quantity and Value were converted using **ABS()**, the **Total Amount** calculation still referenced the original values.

Old Expression

```text
Qty * Val
```

Updated Expression

```text
ABS(Qty) * ABS(Val)
```

This guarantees that all business metrics are calculated using valid positive values.

---

# 📸 Project Screenshots

## Control Flow

> Executes the initialization task before starting the ETL pipeline.

![Control Flow](images/Control%20Flow.png)

---

## Data Flow

> Complete SSIS Data Flow showing extraction, transformations, Union All, and loading into SQL Server.

![Data Flow](images/Data%20Flow%20Task.png)

---

# 📊 Final Output

The destination SQL Server table contains the following standardized columns.

| Column |
|---------|
| Item Code |
| Date |
| Qty |
| Val |
| Total Amount |

All records are standardized, validated, and ready for reporting and analytics.

---

# 📈 Project Outcomes

✅ Consolidated data from three independent distributors.

✅ Standardized different schemas into one unified model.

✅ Converted multiple date formats into SQL-compatible dates.

✅ Improved data quality by removing invalid negative values.

✅ Calculated Total Amount during the ETL process.

✅ Loaded clean and analytics-ready data into SQL Server.

---

# 📁 Project Structure

```text
ssis-sales-etl-pipeline/
│
├── README.md
├── images/
│   ├── Control Flow.png
│   └── Data Flow Task.png
│
├── SQL/
│   └── Create_Table.sql
│
├── Sample Data/
│   ├── Distributor1.xlsx
│   ├── Distributor2.xlsx
│   └── Distributor3.txt
│
└── ssis_project_etl/
```

---

# 🎓 Key Learnings

Throughout this project, I gained hands-on experience with:

- Building end-to-end ETL pipelines using SSIS
- Integrating heterogeneous data sources
- Data type standardization
- Date transformation and conversion
- Data cleansing techniques
- Data Quality validation
- Business rule implementation
- SQL Server data loading

---

# 👨‍💻 Author

**Mohamed Elakeed**

Aspiring **Data Engineer** passionate about building reliable ETL pipelines, data integration solutions, and scalable data platforms.

If you found this project useful, feel free to ⭐ star the repository.
````

