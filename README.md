# HotelIQ – Hotel Booking, Revenue & Cancellation Intelligence

HotelIQ is a hotel business intelligence project designed to analyse booking patterns, cancellation behaviour and estimated booking value across City Hotels and Resort Hotels.

The project uses data analysis, SQL and interactive Tableau dashboards to turn raw hotel booking records into meaningful business insights.

## Project Overview

The hospitality industry needs to understand booking trends, customer behaviour and cancellations to make better business decisions.

HotelIQ explores these areas by analysing historical hotel booking data and presenting the findings through interactive visualisations.

## Project Objectives

- Analyse booking distribution across hotel types.
- Understand hotel cancellation patterns.
- Examine how lead time influences cancellations.
- Compare cancellation behaviour across customer types, deposit types and market segments.
- Analyse monthly cancellation trends.
- Compare average daily rates and estimated booking values.

## Tools & Technologies

- Python – Data cleaning and analysis
- Pandas & NumPy – Data manipulation
- SQL / SQLite – Data storage and validation
- Tableau Public – Interactive dashboards and visualisation
- Google Colab – Development environment
- Excel – Processed data export

## Key Features

### 1. Booking Analysis
Examines booking distribution across City Hotels and Resort Hotels.

### 2. Cancellation Behaviour Analysis
Explores cancellation rates based on:
- Lead time categories
- Customer types
- Deposit types
- Market segments
- Guest categories

### 3. Monthly Cancellation Trends
Compares monthly cancellation patterns between City Hotels and Resort Hotels.

### 4. Booking Value Analysis
Examines average daily rates and estimated booking values.

### 5. Interactive Dashboards
Provides an interactive Tableau experience with hotel-type and arrival-year filters.

## Key Performance Indicators

- Total Bookings
- Overall Cancellation Rate
- Average Daily Rate (ADR)
- Estimated Booking Value

## Dataset

The project uses the Hotel Booking Demand dataset, originally containing 119,390 booking records.

After data cleaning and processing, the analysed dataset contains 87,396 records.

Source: [Hotel Booking Demand Dataset – TidyTuesday](https://github.com/rfordatascience/tidytuesday/blob/master/data/2020/2020-02-11/hotels.csv)

## Project Dashboards

**Dashboard 1 – Executive Overview**

Provides a summary of hotel performance through KPIs, booking distribution, cancellation rates, monthly trends and booking value.

**Dashboard 2 – Cancellation Intelligence**

Explores cancellation behaviour across different booking and customer characteristics.

**Dashboard 3 – Hotel & Seasonal Performance**

Compares hotel performance and monthly cancellation trends.

*Dashboard screenshots will be added here.*

## Important Data Considerations

- Estimated Booking Value is calculated using ADR × total nights. It is an estimate, not actual collected revenue.
- The dataset does not contain actual room inventory, so this project does not calculate true occupancy.
- Cancellation analysis is descriptive and does not represent a predictive model.
- The analysis is based on historical booking records.

## Learning Outcomes

Through this project, I gained practical experience in:
- Data cleaning and preprocessing
- Feature engineering
- SQL-based data validation
- Exploratory data analysis
- KPI development
- Tableau dashboard creation
- Translating analytical findings into business insights

## Project Status

Completed initial analysis and dashboard development. Final documentation and portfolio organisation are in progress.

---

**Developed by:** Minakshi Singh  
**Project:** HotelIQ – Hotel Business Intelligence
## Live Tableau Dashboard

Explore the interactive HotelIQ dashboards on Tableau Public:

**[View HotelIQ – Hotel Business Intelligence](https://public.tableau.com/app/profile/minakshi.singh6965/viz/HotelIQHotelBusinessIntelligence/HOTELIQEXECUTIVEOVERVIEW)**

The published workbook includes:
- Executive Overview
- Cancellation Intelligence
- Hotel & Seasonal Performance

  
## Live Tableau Dashboard

Explore the interactive HotelIQ dashboards:

[View HotelIQ on Tableau Public](https://public.tableau.com/app/profile/minakshi.singh6965/viz/HotelIQHotelBusinessIntelligence/HOTELIQEXECUTIVEOVERVIEW)

## Project Preview

### Executive Overview
![HotelIQ Executive Overview](dashboard-1-executive-overview.png)

### Cancellation Intelligence
![HotelIQ Cancellation Intelligence](dashboard-2-cancellation-intelligence.png)

### Hotel & Seasonal Performance
![HotelIQ Hotel Performance](dashboard-3-hotel-seasonal-performance.png)

