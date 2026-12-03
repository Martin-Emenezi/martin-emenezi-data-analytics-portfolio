# Customer Behaviour Analysis | Zoho Analytics

## Project Overview

This project demonstrates the use of **Zoho Analytics and SQL** to analyse retail customer purchasing behaviour, segment customers based on purchase frequency, and identify the customer groups contributing most to revenue and order volumes.

The analysis transforms transactional sales data into actionable business insights through data aggregation, query design, customer segmentation, KPI development and interactive dashboard visualisation.

## Business Objectives

The project addresses the following business questions:

1. How are customers distributed across different purchase-frequency segments?
2. Which customer segments contribute most to total revenue?
3. Which segments generate the highest number of unique orders?
4. How frequently do customers return to make purchases?
5. Which customer segments have the highest average customer spend?

## Tools and Technologies

- **Zoho Analytics:** Data preparation, Query Tables, data modelling and dashboard development.
- **SQL:** Data aggregation, joins, distinct counting, calculated fields and customer segmentation.
- **Microsoft Excel:** Source dataset preparation and initial data inspection.

## Dataset Overview

The project uses a consolidated retail sales dataset with the following characteristics:

| Dataset attribute | Description |
|---|---|
| Source records | 23,040 |
| Unique customers | 5,506 |
| Distinct transaction IDs | 20,878 |
| Total units sold (net) | 56,120 |
| Total revenue | 48,611,294.81 |
| Data period | January 2011 – February 2014 |

The dataset contains customer, transaction, product, store and sales information.

## Analytical Methodology

The analysis was developed using Zoho Analytics Query Tables and SQL.

Key processes included:

- Aggregating sales records by customer and transaction date.
- Calculating customer purchase frequency.
- Separately calculating total transaction records and distinct transaction IDs.
- Joining customer-level purchase metrics to daily customer sales.
- Assigning customers to purchase-frequency segments.
- Summarising customer count, revenue, unique orders and average customer spend by segment.

### Customer Segmentation

Customers were classified according to the number of distinct purchase dates recorded during the dataset period.

| Customer segment | Purchase frequency |
|---|---|
| One-time Customer | 1 purchase date |
| Occasional Customer | 2–3 purchase dates |
| Regular Customer | 4–6 purchase dates |
| Frequent Customer | 7 or more purchase dates |

These thresholds are analytical classifications adopted for this project.

## Key Performance Indicators

The dashboard presents three headline KPIs:

- Total Customers: 5,506
- Total Unique Orders: 20,878
- Total Revenue: 48,611,294.81

Additional measures include customer distribution, revenue contribution, average customer spend, average purchase frequency and unique orders by customer segment.

## Dashboard Visualisations

The Customer Behaviour Analysis dashboard contains five visualisations:

1. Customer Distribution by Segment
2. Revenue Contribution by Customer Segment
3. Average Customer Spend by Segment
4. Average Purchase Frequency by Segment
5. Unique Orders by Customer Segment

The dashboard combines KPI cards, column charts, combo charts and horizontal bar charts to communicate customer behaviour and commercial performance.

## Dashboard and Visual Evidence

The complete Customer Behaviour Analysis Dashboard is available in the exported PDF below.

**[View Customer Behaviour Analysis Dashboard (PDF)](dashboard/Customer_Behaviour_Analysis.pdf)**

### Individual Chart Visualisations

The following chart images provide a closer look at the key analytical outputs:

1. [Customer Distribution by Segment](dashboard/screenshots/customer-distribution-by-segment.png)
2. [Revenue Contribution by Customer Segment](dashboard/screenshots/revenue-contribution-by-customer-segment.png)
3. [Average Customer Spend by Segment](dashboard/screenshots/average-customer-spend-by-segment.png)
4. [Average Purchase Frequency by Segment](dashboard/screenshots/average-purchase-frequency-by-segment.png)
5. [Unique Orders by Customer Segment](dashboard/screenshots/unique-orders-by-segment.png)

[Explore all dashboard screenshots](dashboard/screenshots/README.md).

## Key Business Findings

- Regular customers represent approximately 44.4% of the customer base and contribute approximately 51.9% of total revenue.
- Frequent customers have the highest average customer spend, approximately 14,654.
- Regular customers generate the highest number of unique orders, with 10,748 orders.
- Frequent customers make purchases on approximately 7.95 distinct dates on average.
- Regular and frequent customers together account for approximately 74.8% of total revenue.

These findings highlight the importance of customer retention, repeat purchasing and customer-value management.

## Data Quality and Interpretation

The analysis distinguishes between transaction records and unique orders:

- Transaction records/product lines: 23,040.
- Distinct transaction IDs: 20,878.

Purchase frequency measures the number of distinct purchase dates per customer, not the number of individual orders.

The source data also contains negative quantity and sales-value records that may represent returns or reversals. These were not automatically removed from the analysis.

## Project Outcome

This project demonstrates practical capabilities in:

- SQL-based data aggregation and transformation.
- Query Table design and data modelling.
- Joining customer-level and transaction-level datasets.
- Distinct counting and KPI calculation.
- Customer segmentation and behavioural analysis.
- Business intelligence dashboard development.
- Translating analytical findings into business insights.

## Privacy Note

The public portfolio documentation is designed to showcase the analytical methodology and dashboard outputs. Raw customer-level personal information and identifiable records should not be published in the public repository.

---

**Project Category:** Business Intelligence | Customer Analytics  
**Platform:** Zoho Analytics  
**Query Language:** SQL  
**Author:** Martin Emenezi
