# Data-Transformation-Data-Modeling
Data analyst Assignment using Power BI Focused on ETL Data Transformation [Power Query] ,Star -Scheme Data Modeling ,DAX measure,and interactive Dashboard Reporting

## 📌 Project Overview
This repository contains a **Power BI** data analytics assignment focused on **Data Transformation (ETL)** and **Data Modeling**. The goal of this project is to clean, shape, and structure raw datasets into an optimized data model to generate actionable business insights through interactive visualizations.

---

## 🎯 Objectives
* **Extract, Transform, Load (ETL):** Clean and preprocess raw data using Power Query Editor.
* **Data Modeling:** Design a structured schema (Star/Snowflake) with proper table relationships and cardinality.
* **DAX Calculations:** Create calculated columns and measures to derive key performance indicators (KPIs).
* **Data Visualization:** Build an intuitive, interactive dashboard to present findings clearly.

---

## 🛠️ Tools & Technologies
* **Microsoft Power BI Desktop**
* **Power Query (M Language)** – Data cleaning and transformation
* **DAX (Data Analysis Expressions)** – Custom measures and aggregations

---

## 🔄 Key Steps Performed

### 1. Data Transformation (Power Query)
* Removed duplicate records, null/blank values, and irrelevant columns.
* Standardized data types (dates, currency, text, and whole numbers) and text formatting.
* Split/merged columns and created conditional columns to categorize records.
* *[Add any specific transformations you performed, e.g., Unpivoted columns, merged queries]*

### 2. Data Modeling
* Structured the dataset into **Fact** and **Dimension** tables.
* Established active one-to-many (`1:*`) relationships with single-direction cross-filtering.
* Created a dedicated **Date Table** for time-intelligence analysis.
* *[Add specific table names if applicable, e.g., Sales Fact, Product Dim, Customer Dim]*

### 3. DAX Measures & KPIs
* **Total Revenue / Sales:** `SUM(...)`
* **Total Orders / Count:** `COUNTROWS(...)`
* *[Add 2–3 key DAX formulas or metrics you created]*

### 4. Dashboard & Visuals
* Designed an interactive report page featuring KPI cards, trend lines, and categorical breakdowns.
* Implemented slicers and cross-filtering for dynamic data exploration.

---

## 📂 Repository Structure
```text
├── [Your_File_Name].pbix    # Main Power BI report and data model
├── dataset/                 # Raw/cleaned source data files (if applicable)
├── screenshots/             # Dashboard preview images
└── README.md                # Project documentation
