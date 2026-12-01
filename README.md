# Blinkit Retail Sales Analysis Dashboard | Power BI

## Project Overview

This project focuses on analysing Blinkit's retail sales data using Microsoft Power BI. The main objective is to transform raw grocery sales data into an interactive dashboard that helps understand product performance, sales distribution, outlet performance and customer ratings.

The dashboard provides a consolidated view of important business KPIs and allows users to explore sales patterns across different item categories, fat content, outlet sizes, outlet locations and establishment years.

## Project Objectives

- Analyse overall retail sales performance.
- Identify product categories contributing to sales.
- Compare sales across different item fat-content categories.
- Understand sales distribution based on outlet size and location.
- Analyse outlet performance over different establishment years.
- Monitor important business KPIs through an interactive dashboard.
- Present sales information in a clear and understandable format.

## Dataset Description

The project uses a grocery retail sales dataset provided in Excel format.

The dataset contains approximately 8,500 records and 12 columns.

### Important Dataset Columns

| Column | Description |
|---|---|
| Item Identifier | Unique identification of each product |
| Item Fat Content | Fat-content category of the product |
| Item Type | Category of the grocery product |
| Item Weight | Weight of the product |
| Item Visibility | Visibility of the product in the outlet |
| Sales | Sales value generated |
| Rating | Customer rating |
| Outlet Identifier | Unique outlet identification |
| Outlet Establishment Year | Year in which the outlet was established |
| Outlet Size | Size category of the outlet |
| Outlet Location Type | Location tier of the outlet |
| Outlet Type | Category of the outlet |

## Tools and Technologies

- Microsoft Power BI
- Power Query
- DAX (Data Analysis Expressions)
- Microsoft Excel
- Data Cleaning
- Data Transformation
- Data Visualization
- Business Intelligence

## Data Cleaning and Transformation – Power Query

Power Query was used to prepare the raw dataset for analysis.

The data preparation process included:

- Importing the Excel dataset into Power BI.
- Reviewing the dataset and checking column data types.
- Identifying inconsistent values in categorical columns.
- Standardising Item Fat Content values, such as LF and Low Fat, and R and Regular.
- Reviewing missing values and data quality.
- Applying the required transformations before loading the data into Power BI.

These steps helped prepare the dataset for reporting and visual analysis.

## DAX and KPI Development

DAX was used to create and display important business performance indicators.

The dashboard includes the following four primary KPIs:

### 1. Total Sales
Displays the overall sales generated across the available products and outlets.

### 2. Average Sales
Shows the average sales value and helps understand the general sales performance.

### 3. Number of Items
Displays the total number of item records considered in the analysis.

### 4. Average Rating
Represents the average customer rating across the dataset.

## Dashboard Visualizations

The dashboard includes multiple visual elements to explore different aspects of sales performance.

| Visualization | Business Analysis |
|---|---|
| KPI Cards | Total Sales, Average Sales, Number of Items and Average Rating |
| Donut Chart | Sales distribution by Item Fat Content |
| Bar Chart | Sales by Item Type |
| Bar Chart | Fat Content comparison across outlets |
| Line Chart | Sales by Outlet Establishment Year |
| Donut Chart | Sales distribution by Outlet Size |
| Funnel Chart | Sales by Outlet Location Type |
| Matrix/Table | Outlet Type performance comparison |

## Interactive Dashboard Features

The dashboard includes interactive slicers and filtering features to make the analysis more flexible.

Users can explore the report using:

- Outlet Location Type
- Outlet Size
- Item Type

The visual interactions allow users to filter and compare different categories without manually changing the source dataset.

## Business Questions Explored

The dashboard helps answer questions such as:

1. What is the overall sales performance?
2. Which item categories contribute more to total sales?
3. How do sales differ between Low Fat and Regular products?
4. Which outlet sizes contribute more to sales?
5. How does sales performance vary across outlet locations?
6. How have sales changed across outlet establishment years?
7. How do different outlet types compare in terms of sales and customer ratings?

## Key Learnings

Through this project, I gained practical experience in:

- Importing and preparing datasets using Power BI.
- Cleaning and transforming data using Power Query.
- Understanding and applying DAX for KPI calculations.
- Creating interactive dashboards using different visualizations.
- Analysing sales performance across product and outlet categories.
- Using slicers and visual interactions for dynamic reporting.
- Converting raw business data into meaningful visual information.

## Project Structure

```text
blinkit-sales-analysis/
│
├── README.md
│
├── dashboard/
│   └── Blinkit Dashboard.pbix
│
├── dataset/
│   └── Blinkit.xlsx
│
├── screenshots/
│   └── blinkit-dashboard.png
│
└── documentation/
    └── DAX-Measures.md
```

## Project Reference

This project was developed as a practical Power BI learning project by following the tutorial below.

**YouTube Tutorial:**  
https://youtu.be/mmxVCFceQgU

---

**Project Status:** Completed  
**Domain:** Retail Sales Analytics  
**Primary Tool:** Microsoft Power BI
