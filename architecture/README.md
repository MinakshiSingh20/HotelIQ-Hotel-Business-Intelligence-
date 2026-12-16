
# HotelIQ – Project Workflow

This diagram shows how I worked with the hotel booking data, from the initial dataset to the final dashboards.

```mermaid
flowchart TD
    A["Hotel Booking Demand Dataset"] --> B["Data Cleaning using Python"]
    B --> C["Feature Engineering and Analysis"]
    C --> D["Cleaned Dataset<br/>87,396 Records"]

    D --> E["SQLite Database<br/>Storage and SQL Queries"]
    D --> F["Excel Export<br/>For Tableau"]

    E --> G["Data Validation"]
    F --> H["Tableau Public"]

    G --> H
    H --> I["14 Worksheets"]
    I --> J["3 Interactive Dashboards"]
    J --> K["Business Insights"]

    K --> L["Booking Trends"]
    K --> M["Cancellation Behaviour"]
    K --> N["Hotel Performance"]
    K --> O["Estimated Booking Value"]
```

## How the workflow works

1. **Dataset:** I started with the Hotel Booking Demand dataset.
2. **Data cleaning:** I used Python and Pandas to clean the records and handle data quality issues.
3. **Feature engineering:** I created additional columns to make the booking and cancellation analysis more useful.
4. **Database:** I used SQLite to store and query the cleaned records.
5. **Visualisation:** I exported the processed data to Excel and connected it to Tableau Public.
6. **Final dashboards:** I created three dashboards to understand booking trends, cancellation patterns and hotel performance.

The aim was to turn raw booking data into insights that can help understand hotel business performance.
