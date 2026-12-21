# Meridian Real Estate | Portfolio Performance Analytics

## Project Overview

An end-to-end business intelligence project designed to evaluate the financial, operational, and maintenance performance of a residential real estate portfolio.

The project transforms relational property management data into interactive Power BI dashboards that support executive decision-making, performance monitoring, and strategic planning.

## Dataset Disclosure

This project uses a synthetic residential real estate dataset created for educational and professional portfolio development purposes. Financial, operational, resident, and maintenance records represent simulated business activity and do not represent actual company performance or confidential customer information.

## Portfolio Scope

* 20 residential properties
* 4,250 residential units
* 5 geographic markets
* Reporting period: January 2025 – December 2026

### Markets

* Atlanta
* Charlotte
* Gainesville
* Orlando
* Tampa

## Business Objectives

* Evaluate portfolio profitability and financial performance.
* Monitor occupancy, vacancy, and leasing activity.
* Assess rental revenue collection efficiency.
* Compare performance across geographic markets.
* Analyze maintenance expenditures and work order efficiency.
* Identify operational risks and opportunities for improvement.

## Tools and Technical Skills

* Microsoft Power BI Desktop
* Power Query
* Data Analysis Expressions (DAX)
* Relational data modeling
* Calendar dimension and time intelligence
* KPI development and validation
* Interactive dashboard development
* Year-over-year comparative analysis
* Business intelligence and data storytelling

## Data Model

The analytical model incorporates multiple related tables representing:

* Properties
* Residential units
* Residents
* Leases
* Rental charges
* Payments
* Operating expenses
* Other operating income
* Maintenance work orders
* Calendar dimension

A dedicated measures table centralizes DAX calculations and supports consistent KPI reporting across dashboards.

## Dashboard Overview

### 1. Executive Overview

Provides leadership with a consolidated view of portfolio size, occupancy, revenue, profitability, and collection performance.

![Executive Overview](screenshots/Executive_Overview.png)

### 2. Financial Performance

Evaluates revenue, operating expenses, net operating income, collection efficiency, and year-over-year financial changes.

![Financial Performance](screenshots/Financial_Performance.png)

### 3. Operational Performance

Monitors occupancy, vacancy, resident counts, leasing activity, and market-level operational performance.

![Operational Performance](screenshots/Operational_Performance.png)

### 4. Maintenance Performance

Evaluates work order volume, completion rates, resolution times, maintenance expenditures, and cost per residential unit.

![Maintenance Performance](screenshots/Maintenance_Performance.png)

## 2026 Key Performance Indicators

| Metric | Value |
|---|---:|
| Total Properties | 20 |
| Total Units | 4,250 |
| Occupied Units | 4,054 |
| Vacant Units | 196 |
| Occupancy Rate | 95.39% |
| Vacancy Rate | 4.61% |
| Total Revenue | $84.01M |
| Operating Expenses | $12.87M |
| Net Operating Income | $71.14M |
| NOI Margin | 84.68% |
| Collection Rate | 96.29% |
| Total Work Orders | 2,810 |
| Completed Work Orders | 2,769 |
| Open Work Orders | 41 |
| Work Order Completion Rate | 98.54% |
| Average Resolution Time | 8.0 Days |
| Total Maintenance Cost | $1.37M |
| Average Maintenance Cost | $486.56 |
| Maintenance Cost per Unit | $321.70 |

## Key Business Insights

### Financial Performance

Revenue increased by 0.33% year over year, while operating expenses increased by 0.67%.

Operating expenses grew approximately twice as fast as revenue, contributing to a 0.05 percentage-point decline in NOI margin.

Tampa generated the highest total revenue at approximately $18.32 million.

### Operational Performance

Portfolio occupancy declined from 96.12% in 2025 to 95.39% in 2026.

Vacant units increased from 165 to 196, representing an 18.79% increase.

Gainesville achieved the highest 2026 occupancy rate at 95.88%, while Atlanta recorded the lowest at 94.48%.

### Revenue Collection

The collection rate declined by 0.23 percentage points year over year, reaching 96.29% in 2026.

This indicates an opportunity to investigate outstanding balances and payment collection processes.

### Maintenance Performance

The portfolio recorded 2,810 work orders, with a completion rate of 98.54% and an average resolution time of eight days.

Charlotte recorded the highest total maintenance expenditure at approximately $287,590.

Tampa recorded the lowest total maintenance expenditure at approximately $253,250.

## Strategic Recommendations

1. Investigate operating expense categories and property-level cost drivers to identify opportunities for margin improvement.
2. Prioritize Atlanta for leasing performance reviews, resident retention initiatives, and vacancy reduction strategies.
3. Monitor outstanding rental balances and evaluate collection performance across properties and markets.
4. Evaluate maintenance cost per unit rather than relying solely on total maintenance expenditure when comparing markets.
5. Investigate recurring maintenance issues and opportunities for preventive maintenance.
6. Monitor open work orders and resolution times to support operational efficiency and resident satisfaction.

## Data Validation and Quality Assurance

A dedicated KPI validation workspace was incorporated into the Power BI report to support:

* Measure reconciliation
* Monthly and annual aggregation checks
* Market-level filtering
* Financial calculation verification
* Occupancy and vacancy reconciliation
* Slicer and visual interaction testing

The validation workspace is retained within the Power BI report for internal analytical review.

## Project Deliverables

* Interactive Power BI report
* Relational analytical data model
* Centralized DAX measures
* Four business intelligence dashboards
* Internal KPI validation workspace
* Business insights and strategic recommendations

## Getting Started

1. Download or clone this repository.
2. Install Microsoft Power BI Desktop.
3. Open `Meridian_Real_Estate_Portfolio_Analytics.pbix`.
4. Navigate to Transform Data > Data Source Settings.
5. Update the CSV source paths to reference the local `data` folder.
6. Refresh the report.
7. Explore the dashboards using the Market and Year slicers.

The repository also includes the SQLite database and source CSV files for independent analysis and validation.

## Limitations

Financial and operational findings reflect the supplied project dataset and its assumptions.

Reported NOI margins should not be interpreted as industry benchmarks. Occupancy measures should be interpreted according to their applicable reporting-date definitions.

Market-level differences in total revenue and maintenance expenditure may reflect differences in portfolio size, unit characteristics, and operating conditions.

## Future Enhancements

* Property-level drill-through analysis
* Maintenance cost forecasting
* Occupancy forecasting
* Automated data refresh
* Budget versus actual performance analysis
* Predictive analytics for vacancy and maintenance risk

## Author

**Kiana Ward**

Data Analytics Student | Aspiring Data Scientist | U.S. Air Force Veteran

This project demonstrates applied business intelligence, analytical problem-solving, data visualization, and strategic business communication.