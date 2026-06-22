# 🛒 Olist E-Commerce ETL Pipeline — Databricks

## 📌 Overview
End-to-end ETL pipeline built on Databricks using the Olist Brazilian E-Commerce dataset.
Extracts raw CSV data, transforms it with PySpark, and loads it into Delta tables for analytics.

## 🏗️ Pipeline Architecture
Extract → Raw CSVs from Unity Catalog Volume

Transform → Clean, join & aggregate 96,470 orders with PySpark

Load → Delta tables ready for dashboarding

## 📊 Dashboard
👉 [View Live Dashboard](<https://dbc-7d658eec-9aed.cloud.databricks.com/dashboardsv3/01f16e575bad1a989f27eec4b67742db/published?o=7474649649771216>)

## 💡 Key Findings
- 🥇 São Paulo accounts for the highest revenue at **R$5.7M**
- 📦 96,470 delivered orders processed
- 🚚 Some states take up to **30 days** for delivery vs SP's average
- 💰 Highest single order value: **R$13,664**

## 📸 Dashboard Screenshots

### Revenue & Delivery by State
![Revenue and Delivery Charts](screenshots/image1.png)

### Top Orders & Total Count
![Top Orders and Counter](screenshots/image2.png)

## 📁 Project Structure
├── CSV_Files/                  # Raw Olist dataset files

├── olist_etl_pipeline.ipynb    # Main Databricks notebook

└── README.md

## 🛠️ Tech Stack
- **Databricks** (Unity Catalog, Delta Lake)
- **PySpark** for transformations
- **SQL** for aggregations
- **Databricks Dashboards** for visualization

## 📂 Dataset
[Olist Brazilian E-Commerce — Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
