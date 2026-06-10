# Retail-Analytics-Platform
# End-to-End Retail Analytics Platform with Microsoft Fabric

## Introduction

This project demonstrates a complete end-to-end data engineering and analytics solution built using the Microsoft Fabric ecosystem. The primary objective was to ingest raw retail data from the Olist E-commerce dataset into Azure Data Lake Storage Gen2, transform and model the data using the Medallion Architecture, and deliver interactive business intelligence dashboards for sales and customer analysis.

The project follows modern data engineering best practices by separating raw, transformed, and business-ready data into Bronze, Silver, and Gold layers, ultimately enabling self-service analytics through a Semantic Model and Power BI reports.

---

## Technologies Used

* Microsoft Fabric
* Azure Data Lake Storage Gen2 (ADLS Gen2)
* Lakehouse
* Dataflow Gen2
* Warehouse
* SQL Analytics Endpoint
* Semantic Model
* Power BI
* DAX
* Olist E-Commerce Dataset (Kaggle)

---

## Project Pipeline

The project followed a standard Medallion Architecture workflow:

### Data Acquisition

The Olist E-commerce dataset was downloaded from Kaggle and uploaded to Azure Data Lake Storage Gen2, which served as the source storage layer for the project.

---

### Bronze Layer – Raw Data Ingestion

A Lakehouse was created in Microsoft Fabric, and the raw CSV files stored in ADLS Gen2 were connected and loaded into the Bronze layer without modification.

This layer preserved the original source data and provided a reliable foundation for downstream transformations.

Source tables included:

* Customers
* Orders
* Order Items
* Payments
* Products
* Sellers
* Geolocation
* Product Categories

---

### Silver Layer – Data Transformation

Dataflows Gen2 were used to clean and transform the raw data.

Several transformation operations were performed, including:

* Renaming columns
* Removing duplicate records
* Reordering columns
* Changing data types
* Removing unnecessary columns
* Handling errors
* Creating custom columns
* Adding index columns

Using these transformations, a dimensional model was created consisting of:

#### Dimension Tables

* dim_customer
* dim_products
* dim_seller
* dim_payments

#### Fact Table

* fact_sales

This layer produced clean and structured datasets suitable for analytical workloads.

---

### Gold Layer – Business Layer

The curated dimension and fact tables were loaded into the Microsoft Fabric Warehouse.

The Gold layer stores business-ready data optimized for reporting and analytical queries.

---

### Data Modeling

A star schema was implemented by creating one-to-many relationships between the fact table and dimension tables.

Fact Table:

* Fact_sales

Dimension Tables:

* Dim_customer
* Dim_products
* Dim_seller

This dimensional model provides efficient query performance and enables intuitive reporting.

---

### Semantic Model and Reporting

A Semantic Model was created on top of the Warehouse to define relationships and business measures.

Several DAX measures were developed, including:

* Total Sales
* Total Customers
* Total Sellers
* Total Revenue
* Average Order Value

Finally, Power BI reports were built to provide interactive business insights.

---

## Dashboard Highlights

The Executive Sales Dashboard includes:

### KPI Cards

* Total Sales
* Total Customers
* Total Sellers
* Total Revenue
* Average Order Value

### Visualizations

* Revenue by Product Category
* Revenue by Customer State
* Geographic Distribution of Customers
* Sales Performance Metrics

These reports provide insights into customer behavior, product performance, and revenue trends.

---

## Key Learnings

This project provided hands-on experience with the complete Microsoft Fabric ecosystem, from ingestion to reporting.

Some key takeaways include:

* Understanding and implementing the Medallion Architecture (Bronze, Silver, and Gold layers).
* Building Lakehouse and Warehouse solutions in Microsoft Fabric.
* Using Dataflow Gen2 to perform data cleansing and transformation tasks.
* Designing dimension and fact tables for analytical workloads.
* Implementing a star schema to improve reporting performance.
* Creating a Semantic Model and developing DAX measures.
* Building interactive Power BI dashboards to transform raw data into actionable business insights.

One of the most valuable learnings from this project was understanding the importance of separating raw, transformed, and business-ready data layers, which improves scalability, maintainability, and analytical efficiency.

---

## Future Enhancements

* Implement Incremental Refresh
* Add Change Data Capture (CDC)
* Integrate Real-Time Intelligence
* Build Eventstream Pipelines
* Perform Customer Segmentation
* Add Predictive Sales Forecasting
* Enable AI-powered Insights using Copilot
* Implement Data Activator Alerts
