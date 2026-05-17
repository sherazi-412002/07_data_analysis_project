# 📊 End-to-End Data Analytics Project  
**From Raw Data to Business Insights using Python and SQL Server**

So, what do we do with raw data?  
We clean it, shape it, and turn it into insights.

This project demonstrates a **complete data analytics pipeline**, starting from data extraction and ending with business-focused SQL queries.  
It reflects real-world data workflows used by analytics teams.

---

## 🚀 Project Overview

This project covers the full analytics lifecycle:

- Data extraction from compressed files
- Data cleaning and transformation using Python
- Feature engineering for business metrics
- Loading data into SQL Server
- SQL-based analytical queries

If you are learning analytics, this is the kind of project that actually matters.  
Can you imagine explaining this in an interview? That’s the idea.

---

## 🧩 Data Pipeline Steps

### 1️⃣ Data Extraction
- Extracted dataset from a ZIP file downloaded from Kaggle
- Automated the unzipping process

Raw data is rarely clean. This step prepares everything.

---

### 2️⃣ Data Reading and Cleaning
- Read the extracted file into a DataFrame
- Identified and handled null values

Clean data = reliable insights.

---

### 3️⃣ Column Standardization
- Converted column names to lowercase
- Replaced spaces with underscores
- Renamed columns for consistency

This makes SQL queries simple and error-free.

---

### 4️⃣ Feature Engineering
Derived new columns:
- `discount`
- `sale_price`
- `profit`

This is where raw data becomes analysis-ready.

---

### 5️⃣ Date Conversion
- Converted `order_date` from object type to datetime

Now the data supports:
- Monthly analysis
- Year-over-year comparisons
- Trend analysis

---

### 6️⃣ Column Optimization
Dropped unnecessary columns:
- `cost_price`
- `list_price`
- `discount_percent`

Lean datasets perform better.

---

### 7️⃣ Load Data into SQL Server

Data was loaded using two approaches:

#### 🔁 Replace Mode
- Replaced existing table data
- Useful for development and fresh reloads

#### ➕ Append Mode
- Appended new records to the existing table
- Useful for incremental loads

This reflects real production scenarios.

---

## 🧠 SQL Analysis Queries

Once data was in SQL Server, analytical queries were executed to answer business questions.

### 🔍 Business Questions Answered

- Top 10 highest revenue generating products
- Top 5 highest selling products in each region
- Month-over-month sales growth comparison for 2022 vs 2023  
  Example: January 2022 vs January 2023
- For each category, which month had the highest sales
- Which sub-category had the highest profit growth in 2023 compared to 2022

These queries simulate real stakeholder requirements.

---

## 🛠️ Tech Stack

- Python
- Pandas
- SQL Server
- SQL

Simple tools. Strong results.

---

## 📈 Key Learnings

From this project, I learned:

- How to build an end-to-end analytics pipeline
- Why data cleaning is critical
- How feature engineering drives insights
- How Python and SQL work together
- How to think in terms of business questions

This mindset is what separates good analysts from beginners.

---

## 🧪 How to Run the Project

1. Clone the repository
2. Install required Python libraries
3. Run the data processing script
4. Configure SQL Server connection
5. Execute SQL queries for analysis

Straightforward workflow.

---

## 🎯 Final Thoughts

This project is not just about writing code.  
It’s about thinking like a data analyst.

If you can explain *why* you did each step, you are on the right track.

So, what would you improve next?  
Automation? Dashboards? Incremental pipelines?

---
# 07_data_analysis_project
