# Motorola Mobile Sales Analysis Dashboard

An interactive mobile sales dashboard developed using Microsoft Power BI.

## Project Overview

This project explores Motorola mobile sales data through an interactive Power BI dashboard. It focuses on sales performance, mobile brands, customer ratings, payment methods and geographical sales distribution.

## Tools and Technologies

- Microsoft Power BI Desktop
- Power Query Editor
- DAX
- Data Cleaning and Transformation
- Data Visualization

## Dataset

- Approximately 4,000 records.
- Dataset sourced from a YouTube tutorial.
- Independently cleaned and prepared using Power Query.

## Data Preparation

Performed the following operations:

- Removed duplicates.
- Handled missing and null values.
- Changed data types.
- Renamed columns.
- Split and merged columns.
- Created conditional columns.
- Removed unnecessary columns.
- Combined day, month and year into a unified Date column.
- Created a separate calendar table using Power Query.

## Dashboard Features

- KPI cards
- Interactive slicers and filters
- Buttons and tooltips
- Cross-filtering between visuals
- City-wise sales analysis
- Brand-wise sales comparison
- Payment method distribution
- Monthly quantity trends
- Customer rating analysis

## Key Metrics

| Metric | Value |
|---|---:|
| Total Transactions | ~4K |
| Total Sales | ~₹769M |
| Total Quantity | ~19K |
| Average Price Per Unit | ~₹40K |

## Visualizations

- KPI Cards
- Bar Charts
- Line Charts
- Pie Charts
- Funnel
- Map
- Tables

## DAX Implementation

Used DAX measures and calculated columns for dashboard calculations.

## Project Screenshot

![Motorola Dashboard](screenshots/dashboard.png)

## Project File

The editable Power BI Desktop file is available in the `dashboard` directory.

## Limitations

- The project is currently a single-main-table analysis with a separate calendar table.
- The dashboard has not been published to Power BI Service.

## Future Improvements

- Publish the dashboard to Power BI Service.
- Expand the data model.
- Add more advanced analytical measures.
- Develop additional business insights.
