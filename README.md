# 🚲 Bike-Sharing Station Analytics Dashboard | Excel & Power BI

## 📌 Project Overview

The **Bike-Sharing Station Analytics Dashboard** is a data analytics project developed using Microsoft Excel and Power BI. The project focuses on analysing bike-sharing station information to understand station distribution, bike availability, stand capacity, and city-wise operational performance.

The raw dataset was cleaned and transformed using Power Query, structured through data modelling, and analysed using DAX calculations. An interactive Power BI dashboard was developed to present meaningful insights through KPI cards, charts, and slicers.

## 🎯 Project Objectives

- Analyse the total number of bike-sharing stations.
- Understand bike stand capacity across cities.
- Compare available bikes across different cities.
- Analyse available and occupied bike stands.
- Calculate bike availability rates.
- Identify monthly and yearly availability trends.
- Develop an interactive dashboard for operational analysis.

## 🛠️ Tools and Technologies

| Tool | Purpose |
|---|---|
| Microsoft Excel | Initial data inspection |
| Power BI Desktop | Dashboard development |
| Power Query | Data cleaning and transformation |
| DAX | Measures and calculations |
| Power BI Visuals | Data visualisation and reporting |

## 📂 Dataset Information

**Dataset:** `bike-stations-sharing-data.xlsx`

The dataset contains approximately 2,856 records and 12 original columns.

### Key Columns

- Station Number
- Station Name
- Address
- Latitude and Longitude
- Banking
- Bonus
- Station Status
- City / Contract Name
- Bike Stands
- Available Bike Stands
- Available Bikes
- Last Update

## 🔄 Project Workflow

### 1. Data Import and Exploration
- Imported the Excel dataset into Power BI.
- Explored the available columns and records.
- Reviewed data types and data quality.

### 2. Data Cleaning and Transformation
- Renamed columns for better readability.
- Split the Position column into Latitude and Longitude.
- Corrected column data types.
- Handled missing values and reviewed errors.
- Created calculated columns for Occupied Stands and Bike Availability Rate.
- Extracted the date from the Last Update column.

### 3. Data Modelling
Created a structured data model with:

- **Fact Table:** BikeStation
- **Date Dimension:** DateTable
- **City Dimension:** DimCity

Established one-to-many relationships to support time-based and city-wise analysis.

### 4. DAX Calculations

Created the following measures:

- Total Stations
- Total Bike Stands
- Available Bikes
- Available Bike Stands
- Occupied Stands
- Average Availability Rate
- Station Count

### 5. Dashboard Development

Developed an interactive dashboard using the following visualisations:

| Visualisation | Analysis |
|---|---|
| KPI Cards | Key station and availability indicators |
| Bar Chart | Station Distribution by City |
| Column Chart | Available Bikes by City |
| Stacked Column Chart | Available vs Occupied Stands |
| Bar Chart | Average Availability Rate by City |
| Line Chart | Available Bikes Over Time |
| Slicers | Year, City, and Station Status |

## 💡 Key Insights

The dashboard helps users:

- Understand bike-sharing station distribution across cities.
- Compare bike availability between different locations.
- Analyse available and occupied stand capacity.
- Identify differences in bike availability rates.
- Monitor recorded bike availability over time.
- Explore data interactively using slicers.

