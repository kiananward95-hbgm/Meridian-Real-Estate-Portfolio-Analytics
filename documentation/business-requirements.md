# Business Requirements Document (BRD)

## Real Estate Portfolio Performance Analytics

| Document Information | Details |
|---|---|
| Project ID | REPA-001 |
| Organization | Meridian Residential Group (Fictional) |
| Prepared By | Kiana Ward |
| Role | Data Analyst (Simulated) |
| Created | December 3, 2026 |
| Version | 1.0 |
| Status | Draft |
| Data Classification | Synthetic / Educational |

## 1. Executive Summary

Meridian Residential Group is a fictional residential real estate investment and property management company operating 20 apartment communities across five geographic markets in the southeastern United States.

The organization manages approximately 4,250 residential units and requires a centralized analytics solution to evaluate financial performance, occupancy, leasing activity, rental collections, and maintenance operations.

This project aims to develop an end-to-end business intelligence solution using SQL, Python, Power BI, Power Query, and DAX to support data-driven decision-making.

The solution will consolidate synthetic operational and financial data into an interactive reporting environment that enables stakeholders to identify performance trends, operational risks, and opportunities for improvement.

All data used in this project will be synthetic and generated exclusively for educational and professional portfolio demonstration purposes.

## 2. Business Problem Statement

Meridian Residential Group currently relies on decentralized reporting processes across its residential property portfolio.

The absence of a centralized analytical reporting solution creates several business challenges:

- Limited visibility into property-level financial performance.
- Difficulty identifying underperforming properties.
- Inconsistent monitoring of occupancy and vacancy rates.
- Limited visibility into rental payment delinquencies.
- Difficulty forecasting upcoming lease expirations.
- Inadequate monitoring of maintenance costs and resolution times.
- Time-consuming consolidation of operational and financial reports.

These challenges limit leadership's ability to identify risks, evaluate performance, allocate resources, and make timely business decisions.

## 3. Project Objectives

The primary objective is to develop a centralized business intelligence solution that supports financial and operational decision-making.

### 3.1 Financial Objectives

- Monitor rental revenue and operating expenses.
- Calculate net operating income (NOI).
- Evaluate rental collection performance.
- Identify outstanding and overdue rental balances.
- Compare financial performance across properties and markets.

### 3.2 Leasing and Occupancy Objectives

- Monitor occupancy and vacancy rates.
- Analyze historical occupancy trends.
- Identify upcoming lease expirations.
- Evaluate lease renewal performance.

### 3.3 Operational Objectives

- Monitor maintenance work orders.
- Analyze maintenance expenditures.
- Evaluate work order resolution times.
- Identify opportunities for operational improvement.

### 3.4 Technical Objectives

- Develop a relational database.
- Generate reproducible synthetic datasets.
- Perform data validation and quality assessments.
- Develop SQL analytical queries.
- Implement data transformations using Power Query.
- Develop a Power BI semantic model and DAX measures.
- Create interactive analytical reports.
- Maintain project documentation and version control using GitHub.

## 4. Stakeholder Identification

| Stakeholder | Role | Information Needs |
|---|---|---|
| Executive Leadership | Project Sponsor | Portfolio performance, profitability, strategic risks |
| Finance Department | Business Stakeholder | Revenue, expenses, NOI, rental collections |
| Regional Property Managers | Business Stakeholder | Property comparisons, occupancy, operational performance |
| Leasing Department | Business Stakeholder | Vacancy, lease expirations, renewal rates |
| Maintenance Department | Business Stakeholder | Work orders, maintenance costs, resolution times |
| Data Analyst | Solution Developer | Data quality, analytical modeling, reporting, documentation |

All stakeholders represent simulated business roles established for this portfolio project.

## 5. Business Requirements

| ID | Requirement | Priority |
|---|---|---|
| BR-001 | Centralize financial and operational reporting. | High |
| BR-002 | Evaluate property and market profitability. | High |
| BR-003 | Monitor occupancy and vacancy performance. | High |
| BR-004 | Identify rental collection risks and delinquencies. | High |
| BR-005 | Evaluate lease expirations and renewals. | High |
| BR-006 | Monitor maintenance costs and efficiency. | Medium |
| BR-007 | Identify historical performance trends. | High |
| BR-008 | Support strategic resource allocation. | Medium |

## 6. Functional Requirements

| ID | Requirement | Related BR |
|---|---|---|
| FR-001 | Import and consolidate structured datasets. | BR-001 |
| FR-002 | Calculate revenue, expenses and NOI. | BR-002 |
| FR-003 | Calculate occupancy and vacancy rates. | BR-003 |
| FR-004 | Calculate outstanding rental balances. | BR-004 |
| FR-005 | Identify upcoming lease expirations. | BR-005 |
| FR-006 | Calculate lease renewal rates. | BR-005 |
| FR-007 | Calculate maintenance costs and resolution times. | BR-006 |
| FR-008 | Display monthly performance trends. | BR-007 |
| FR-009 | Filter reports by property, market and date. | BR-008 |
| FR-010 | Enable property-level comparisons. | BR-002 |

## 7. Non-Functional Requirements

| ID | Category | Requirement |
|---|---|---|
| NFR-001 | Accuracy | Validate key calculations against independent SQL results. |
| NFR-002 | Data quality | Identify duplicates, missing values and invalid records. |
| NFR-003 | Usability | Provide clearly labeled and intuitive dashboards. |
| NFR-004 | Performance | Test report interactions on the development laptop. |
| NFR-005 | Reproducibility | Document data generation and transformations. |
| NFR-006 | Maintainability | Use consistent naming and organized files. |
| NFR-007 | Privacy | Use exclusively synthetic data. |
| NFR-008 | Version control | Maintain meaningful Git commits. |
| NFR-009 | Accessibility | Use readable fonts, contrast and clear labels. |

## 8. Key Performance Indicators

| KPI | Definition |
|---|---|
| Operating revenue | Rental income recognized plus other operating income. |
| Operating expenses | Operating costs, excluding financing, income taxes and capital expenditures. |
| NOI | Operating revenue minus operating expenses. |
| NOI margin | NOI divided by operating revenue. |
| Occupancy rate | Occupied rentable units divided by total rentable units at reporting date. |
| Vacancy rate | Vacant rentable units divided by total rentable units at reporting date. |
| Collection rate | Payments applied to selected period charges through reporting date divided by those charges. |
| Outstanding rent | Unpaid charges through reporting date. |
| Delinquent rent | Outstanding charges with due dates before reporting date. |
| Renewal rate | Renewed eligible leases divided by eligible expiring leases with known outcomes. |
| Upcoming expirations | Active leases ending within the next 90 days after reporting date. |
| Maintenance costs | Sum of work order costs incurred in the reporting period; included once in operating expenses. |
| Average resolution time | Mean elapsed hours from opening to completion for completed work orders. |
| Open work orders | Work orders opened but not completed as of reporting date. |

Rates are displayed as percentages. Zero denominators return blank. Portfolio rates use aggregated numerators and denominators rather than unweighted property averages.

## 9. Data Requirements

| Entity | Grain | Key fields |
|---|---|---|
| Properties | One property | Property ID, name, market |
| Units | One apartment | Unit ID, property ID, bedrooms, market rent |
| Residents | One synthetic resident | Resident ID |
| Leases | One lease term | Lease ID, unit ID, resident ID, start/end dates, rent, renewal outcome |
| Rental charges | One rental charge | Charge ID, lease ID, charge date, due date, amount |
| Payments | One payment allocation | Payment ID, charge ID, payment date, amount |
| Operating expenses | One expense transaction | Expense ID, property ID, category, date, amount |
| Maintenance work orders | One work order | Work order ID, unit ID, opening/completion dates, status, cost |
| Other operating income | One income transaction | Income ID, property ID, date, category, amount |
| Calendar | One date | Date, month, quarter, year |

## 10. Scope and Exclusions

- 20 fictional properties and 4,250 rentable units across Charlotte, Atlanta, Gainesville, Tampa and Orlando.
- Reporting period: January 2025 through December 2026; synthetic records may extend beyond the reporting period to support lease expiration analysis.
- Deliverables: reproducible Python generator, relational SQL database and queries, Power BI report, validation results, README and recommendations.
- Excludes live integrations, actual resident information, production deployment, financing analysis and predictive forecasting.

## 11. Assumptions and Constraints

- All records and stakeholder needs are simulated; no real company performance is represented.
- Use a fixed random seed for reproducibility and USD for financial values.
- Assume all units are rentable and leases for the same unit do not overlap.
- Use month-end snapshots for occupancy and historical balances; define date filter behavior explicitly.
- Use simplified accrual rental revenue based on charges; payment collections are tracked separately.
- SQLite is the proposed local SQL engine; Power BI Desktop imports CSV extracts. No paid cloud service is required.

## 12. Acceptance Criteria

- Validate 20 properties, 4,250 units, unique primary keys, valid foreign keys and non-overlapping lease terms.
- Reconcile revenue, expenses, NOI and occupancy between SQL and Power BI; reconcile currency to the cent and rates to displayed precision.
- Verify payments do not exceed associated charges and completed work orders have valid completion dates.
- Test property, market and period filters and document date semantics for each KPI.
- Produce readable report pages and document reproducible generation and refresh steps.
- Publish only synthetic data and reviewed project files; clearly identify the project as a simulation.

Acceptance criteria are planned tests, not completed results. This baseline is subject to revision during implementation.
