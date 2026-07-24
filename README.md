# 🏥 Healthcare Insurance Big Data Analytics Pipeline

## 📌 Project Overview

This project demonstrates an end-to-end Healthcare Insurance Big Data Analytics Pipeline built using AWS, Databricks, PySpark, and Amazon Redshift. The pipeline ingests raw healthcare insurance datasets, performs data cleaning and transformation, loads curated data into a cloud data warehouse, and generates business-ready analytical reports.

The project follows the modern Medallion Architecture (Bronze → Silver) and implements industry-standard ETL practices to ensure scalable, reliable, and high-quality data processing.

---

## 🏗️ Architecture

```
                   Raw CSV Files
                         │
                         ▼
                  Amazon S3 (Input)
                         │
                         ▼
              Databricks + PySpark
                         │
         ┌───────────────┴───────────────┐
         ▼                               ▼
 Bronze Layer (Raw Data)         Silver Layer (Clean Data)
         │                               │
         └───────────────┬───────────────┘
                         ▼
                 Amazon Redshift
                         │
                         ▼
              Business Output Tables
                         │
                         ▼
               Analytics & Reporting
```

---

# 🛠️ Tech Stack

- **Cloud Platform:** AWS
- **Storage:** Amazon S3
- **Processing:** Databricks
- **Programming Language:** Python
- **Big Data Framework:** Apache Spark (PySpark)
- **Data Warehouse:** Amazon Redshift
- **Query Language:** SQL
- **Project Management:** Jira
- **Documentation:** Microsoft Word / Google Docs
- **Version Control:** Git & GitHub

---

# 📂 Project Structure

```
Healthcare-Insurance-Analytics/
│
├── data/
│   ├── input/
│   ├── bronze/
│   └── silver/
│
├── notebooks/
│   ├── bronze_ingestion.py
│   ├── silver_transformation.py
│   └── redshift_loading.py
│
├── sql/
│   ├── create_tables.sql
│   ├── copy_commands.sql
│   └── business_queries.sql
│
├── screenshots/
│
├── documentation/
│   ├── SRS.pdf
│   ├── Solution_Design.pdf
│   ├── Database_Schema.pdf
│   └── Project_Report.pdf
│
├── README.md
└── requirements.txt
```

---

# 📊 Datasets

The project processes four healthcare insurance datasets:

- Patients
- Subscribers
- Claims
- Group & Subgroup

These datasets are initially uploaded into Amazon S3 before processing.

---

# 🔄 ETL Pipeline

## 1. Data Ingestion

- Created Amazon S3 bucket
- Uploaded raw healthcare datasets
- Configured Databricks to access S3
- Read CSV files using PySpark

---

## 2. Bronze Layer

Raw datasets are stored without modification.

Purpose:

- Preserve original data
- Maintain data lineage
- Enable recovery and auditing

---

## 3. Data Validation

Performed:

- Null value analysis
- Duplicate detection
- Schema validation
- Data type verification

---

## 4. Silver Layer

Data cleaning includes:

- Removing duplicate records
- Handling missing values
- Trimming white spaces
- Standardizing text
- Converting date formats
- Casting columns to appropriate data types

The cleaned datasets are written back to Amazon S3.

---

## 5. Amazon Redshift

Created schemas and tables in Redshift.

Loaded Silver datasets using COPY commands.

Validated row counts after loading.

---

## 📈 Business Analytics

Business-oriented SQL queries were executed in Redshift to generate analytical output tables.

Example business insights include:

- Patient demographics
- Claim summaries
- Subscriber statistics
- Group-wise analysis
- Policy utilization
- Insurance claim trends
- Healthcare service utilization

A total of **13 business output tables** were generated.

---

# 📋 Project Workflow

- Project Planning (Jira)
- Requirement Specification
- Solution Design
- Database Schema Design
- AWS S3 Setup
- Raw Data Upload
- Databricks Configuration
- Bronze Layer Creation
- Data Validation
- Silver Layer Transformation
- Redshift Loading
- SQL Analytics
- Output Table Generation
- Project Completion

---

# 📸 Project Documentation

The repository includes screenshots demonstrating:

- Jira Board
- Amazon S3 Bucket
- Databricks Notebook Execution
- Bronze Layer
- Silver Layer
- Null & Duplicate Checks
- Redshift Tables
- COPY Commands
- SQL Query Results
- Final Business Output Tables

---

# 🚀 Key Features

- End-to-End ETL Pipeline
- Cloud-based Data Lake Architecture
- Distributed Data Processing with PySpark
- Medallion Architecture (Bronze & Silver)
- Amazon Redshift Data Warehouse
- Business Intelligence Reporting
- Data Quality Validation
- Scalable Cloud Storage
- SQL-Based Analytics

---

# 📚 Skills Demonstrated

- AWS S3
- Databricks
- Apache Spark
- PySpark
- Amazon Redshift
- SQL
- ETL Development
- Data Engineering
- Data Cleaning
- Cloud Data Warehouse
- Data Validation
- Agile Project Management
- Jira
- Git & GitHub

---

# 📈 Outcome

This project successfully demonstrates the complete implementation of a Healthcare Insurance Big Data Analytics pipeline from raw data ingestion through business analytics.

The solution follows modern cloud data engineering practices by combining AWS cloud services, PySpark processing, Redshift warehousing, and SQL analytics to build a scalable, reliable, and production-style ETL pipeline.

---

# 👩‍💻 Author

**Nisha Adhikari**

- GitHub: https://github.com/nishadhkry
- LinkedIn: https://www.linkedin.com/in/nisha-adhikari10

---

# ⭐ If you found this project helpful

Please consider giving this repository a ⭐ on GitHub.
