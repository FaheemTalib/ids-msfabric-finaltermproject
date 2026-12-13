# Olist End-to-End Data Engineering & Analytics Project

An end-to-end e-commerce analytics solution built using **Microsoft Fabric, PySpark, Delta Lake, and Power BI**. This project transforms raw Brazilian e-commerce data into a structured Lakehouse architecture, develops a dimensional data model, performs statistical analysis, and delivers interactive business intelligence dashboards to identify delivery performance issues and their impact on customer satisfaction.

## Project Overview

The project uses the Brazilian E-Commerce Public Dataset by Olist to analyze order transactions, delivery performance, customer reviews, products, sellers, and geographical information.

The primary business objective is to investigate:

**Do late deliveries negatively impact customer review scores, and how can delivery performance be improved to enhance customer satisfaction?**

The solution follows a complete data lifecycle, from raw data ingestion and transformation to analytical insights, performance optimization, and actionable business recommendations.

## Technology Stack

| Category | Technologies |
|---|---|
| Cloud Data Platform | Microsoft Fabric |
| Data Engineering | PySpark, Python |
| Storage & Architecture | Fabric Lakehouse, Delta Lake |
| Data Integration | Microsoft Fabric Data Factory |
| Data Quality | Great Expectations, Python |
| Data Modeling | Star Schema, Power BI Semantic Model |
| Analytics | Python, Pandas, NumPy, SciPy, Statsmodels |
| Business Intelligence | Power BI, DAX |
| Performance Optimization | DAX Studio, VertiPaq Analyzer, Tabular Editor 2 |

## Solution Architecture

The project implements a Medallion Architecture consisting of three data layers:

**1. Bronze Layer – Raw Data Ingestion**
- Ingested nine source CSV files into Microsoft Fabric Lakehouse.
- Implemented a parameterized Data Factory pipeline with a ForEach loop.
- Stored raw datasets as Delta tables.
- Maintained the original source data for traceability and reprocessing.

**2. Silver Layer – Data Cleaning & Quality**
- Converted columns into appropriate data types.
- Handled duplicate customer reviews by retaining the latest review per order.
- Standardized product categories using English translations.
- Aggregated geographical coordinates by ZIP code prefix.
- Handled missing values and validated business rules.
- Implemented data quality checks and maintained a quality validation log.

**3. Gold Layer – Analytics-Ready Data Model**
- Designed a dimensional Star Schema.
- Developed one central fact table and four dimension tables.
- Created delivery performance metrics, including delivery days, delay days, and late delivery indicators.
- Validated primary keys, duplicate records, and referential integrity.

### Gold Data Model

| Table | Description |
|---|---|
| gold_fact_order_items | Central fact table containing order-item transactions and delivery metrics |
| gold_dim_customer | Customer details and geographical regions |
| gold_dim_seller | Seller information |
| gold_dim_product | Product details and translated categories |
| gold_dim_date | Calendar dimension for time-based analysis |

**Fact Table Grain:** One record per order item.

## Power BI Semantic Model

Developed a Power BI semantic model using **Direct Lake connectivity** to access Gold-layer Delta tables.

Key implementations:
- Star Schema relationships.
- Business measures using DAX.
- KPI calculations for GMV, Orders, Average Order Value (AOV), Late %, OTIF %, and average review score.
- Row-Level Security (RLS) with regional access restrictions.
- Date dimension configuration and model validation.

## Statistical Analysis & Business Insights

Conducted statistical analysis to evaluate the relationship between delivery delays and customer satisfaction.

**Business Hypothesis**

- H0: Review score distributions are the same for on-time and late orders.
- H1: Late orders have lower review scores than on-time orders.

Statistical techniques implemented:

- Spearman Rank Correlation
- Mann-Whitney U Test
- Cliff's Delta (Effect Size)
- Kruskal-Wallis Test
- Regression Analysis

The analysis evaluates the relationship between delivery delays and review scores, quantifies the difference between on-time and late orders, and explores regional variations.

## Power BI Dashboard

Developed a three-page interactive Power BI report:

**1. Executive Summary**
- Overall business KPIs.
- GMV and order trends.
- Regional delivery performance.
- Customer satisfaction overview.

**2. Operational Drill-Down**
- Seller-level delivery performance.
- Product category analysis.
- Regional comparisons.
- Identification of underperforming sellers.

**3. Delivery Diagnostics**
- Review scores by delivery delay category.
- Seller-level delivery performance analysis.
- Monthly late-delivery trends.
- Statistical findings and analytical evidence.

## Performance Optimization

Evaluated and optimized the Power BI semantic model using:

- VertiPaq Analyzer for model size and storage analysis.
- Power BI Performance Analyzer for visual query performance.
- Tabular Editor 2 Best Practice Analyzer (BPA).
- Removal of unused columns and reduction of unnecessary cardinality.
- Data type and summarization optimization.
- Delta table optimization using `OPTIMIZE ... VORDER`.
- DAX measure optimization.

Before-and-after measurements were captured to document optimization improvements.

## Business Recommendations & Deliverables

The final analytical outputs support data-driven recommendations for improving delivery operations and customer satisfaction.

Project deliverables include:

- Microsoft Fabric Lakehouse with Bronze, Silver, and Gold layers.
- Reusable Data Factory ingestion pipeline.
- PySpark notebooks for data transformation and validation.
- Gold-layer dimensional data model.
- Power BI semantic model with DAX measures and RLS.
- Statistical analysis and visualization outputs.
- Three-page interactive Power BI report.
- Performance optimization evidence.
- One-page executive decision memo.
- Project presentation and implementation evidence.

## Project Workflow

Raw CSV Data → Bronze Ingestion → Silver Transformation → Data Quality Validation → Gold Star Schema → Power BI Semantic Model → Statistical Analysis → Interactive Dashboards → Performance Optimization → Business Recommendations

## Dataset

**Brazilian E-Commerce Public Dataset by Olist**

Source: [Kaggle – Brazilian E-Commerce Public Dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

The dataset contains nine CSV files covering orders, order items, payments, reviews, customers, sellers, products, geolocation, and product category translations.

Download the dataset from Kaggle and place the CSV files in the designated raw data folder before executing the ingestion pipeline.

## Implementation Environment

- Microsoft Fabric workspace
- Fabric Lakehouse
- Power BI Desktop
- Python and PySpark
- DAX Studio
- Tabular Editor 2

**Note:** The implementation artifacts, notebooks, report files, and supporting evidence are organized within this repository. Microsoft Fabric workspace resources and credentials are managed separately.

---

**Project Focus:** End-to-End Data Engineering | Analytics Engineering | Statistical Analysis | Business Intelligence | Performance Optimization

**Developed by:** Faheem Talib
