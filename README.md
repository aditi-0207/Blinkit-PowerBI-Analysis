# Blinkit Sales Analysis | Power BI Dashboard

## Dashboard Preview

### Full Dashboard Overview
![Full Dashboard](Dashboard-Screenshots/Blinkit-Full-Dashboard.png)

### Interactive Dashboard – View 1
![Filtered View 1](Dashboard-Screenshots/Blinkit-Filtered-View-1.png)

### Interactive Dashboard – View 2
![Filtered View 2](Dashboard-Screenshots/Blinkit-Filtered-View-2.png)

## Project Overview

An interactive sales analysis dashboard built using Microsoft Power BI to explore Blinkit's grocery sales data and evaluate business performance across product categories, outlet types, outlet sizes and locations.

The project transforms raw sales data into meaningful insights through data cleaning, DAX measures, data visualisation and interactive dashboard functionality.

## Tools & Technologies

- Microsoft Power BI Desktop
- Power Query
- DAX (Data Analysis Expressions)
- Microsoft Excel
- SQL (supporting analysis and documentation)

## Project Workflow

1. Requirement Gathering & Business Understanding
2. Data Walkthrough
3. Data Connection
4. Data Cleaning & Quality Checks
5. Data Modelling
6. Data Processing
7. DAX Calculations
8. Dashboard Layouting
9. Chart Development & Formatting
10. Dashboard Development
11. Insights Generation

## Data Cleaning & Transformation

Used Power Query to improve data consistency and standardize categorical values.

Examples:
- Replaced variations such as `LF` and `low fat` with `Low Fat`.
- Standardised inconsistent entries such as `regular` to `Regular`.

These transformations helped maintain consistency during analysis and visualisation.

## DAX Measures & Calculations

Created four measures to calculate key performance indicators:

| Measure | Description |
|---|---|
| Total Sales | Calculates total sales revenue |
| Average Sales | Calculates average sales |
| Average Rating | Calculates the average customer rating |
| No of Items | Calculates the number of items |

These measures were used to develop KPI cards and support dashboard analysis.

## Dashboard Features

The dashboard provides multiple perspectives on sales performance:

- **KPI Analysis:** Total Sales, Average Sales, Average Rating and Number of Items.
- **Outlet Establishment:** Sales trends across outlet establishment years.
- **Fat Content Analysis:** Sales distribution across Low Fat and Regular products.
- **Item Type Analysis:** Sales performance across grocery product categories.
- **Outlet Size Analysis:** Comparison of sales across outlet sizes.
- **Outlet Location Analysis:** Sales distribution across different location tiers.
- **Outlet Type Analysis:** Comparison of sales, item counts, average sales, ratings and item visibility across outlet types.

## Interactive Dashboard Functionality

Implemented interactive slicers for:
- Outlet Location Type
- Outlet Size
- Item Type

Used Power BI's **Edit Interactions** feature to configure visual interactions, allowing slicer selections to dynamically update relevant charts, KPI cards and tables.

This enables users to explore the data from different perspectives without manually modifying the underlying dataset.

## Repository Structure

```text
Blinkit-PowerBI-Analysis/
│
├── blinkit_dashboard.pbix
├── BlinkIT Grocery Data.xlsx
├── Dashboard-Screenshots/
│
└── Supporting-Files/
    └── SQL-Documentation/
        ├── Blinkit Analysis.pptx
        ├── BlinkIT Grocery Data.csv
        ├── blinkit.json
        └── Query Doc (1).docx
```

## Project Objective

To develop an interactive business intelligence solution that converts raw grocery sales data into actionable insights, enabling users to explore product performance, outlet-level trends and key sales metrics.