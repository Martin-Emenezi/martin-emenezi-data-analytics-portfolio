# SQL Methodology — Customer Behaviour Analysis

## 1. Overview

This document explains the SQL-based data preparation and transformation processes used to develop the Customer Behaviour Analysis project in Zoho Analytics.

The methodology uses Query Tables to transform transaction-level sales data into customer-level metrics and segment-level summaries.

The objective was to create a streamlined analytical data model while reducing unnecessary intermediate Query Tables.

## 2. Data Transformation Workflow

The analytical workflow consists of three principal stages.

### Stage 1: Customer Purchase Frequency

**Query Table:** `Cust_Purch_Freq`

This table calculates two separate customer-level measures from the consolidated sales dataset:

- `Freq`: Total transaction records or product lines associated with each customer.
- `Order_Count`: Number of distinct transaction IDs associated with each customer.

SQL:

```sql
SELECT
    "cust_id",
    COUNT("transaction_id") AS "Freq",
    COUNT(DISTINCT "transaction_id") AS "Order_Count"
FROM "Consolidated_Sales_data"
GROUP BY "cust_id"
```

This separation was necessary because transaction records and unique orders represent different measures.

### Stage 2: Customer Purchase Frequency and Segmentation

**Query Table:** `Customer_Purchase_Frequency_&_Segmentation`

This table combines daily customer sales aggregation with the customer-level purchase frequency table.

The daily sales aggregation groups the source data by:

- Transaction date (`tran_date`)
- Customer ID (`cust_id`)

It calculates total quantity and total sales amount for each customer purchase date.

The resulting daily aggregation is joined to `Cust_Purch_Freq` using `cust_id`.

The final table calculates:

- Purchase frequency
- Total product lines
- Total unique orders
- Total quantity
- Total customer spend
- Average spend per purchase date
- Customer segment

### Customer Segmentation Logic

Customers are assigned to segments using the number of distinct purchase dates:

```sql
CASE
    WHEN COUNT(DISTINCT "tran_date") = 1
        THEN 'One-time Customer'
    WHEN COUNT(DISTINCT "tran_date") BETWEEN 2 AND 3
        THEN 'Occasional Customer'
    WHEN COUNT(DISTINCT "tran_date") BETWEEN 4 AND 6
        THEN 'Regular Customer'
    ELSE 'Frequent Customer'
END
```

### Stage 3: Customer Segment Summary

**Query Table:** `Customer_Segment_Summary`

This table aggregates the customer-level results by customer segment.

The summary includes:

- Customer count
- Segment revenue
- Segment unique orders
- Average customer spend
- Average purchase frequency

The resulting table serves as the principal source for the customer segmentation visualisations.

## 3. SQL Design Considerations

### Separating Product Lines from Unique Orders

An important data modelling decision was to calculate transaction records and distinct transaction IDs separately.

The initial approach produced the same count for product lines and orders. Further investigation identified that the two measures needed separate calculations.

The revised approach uses:

```sql
COUNT("transaction_id")
```

for transaction records, and:

```sql
COUNT(DISTINCT "transaction_id")
```

for unique orders.

### Daily Customer Aggregation

Aggregating sales by customer and transaction date provides the foundation for calculating purchase frequency and average spend per purchase date.

### Query Table Consolidation

The Query Tables were reviewed and restructured to reduce unnecessary nested queries and simplify the analytical workflow.

Customer purchase frequency and segmentation calculations were brought together in a consolidated customer-level table, which feeds the segment summary.

## 4. Data Validation

The following results were validated against the source dataset and the resulting Query Tables:

| Validation metric | Result |
|---|---:|
| Source transaction records | 23,040 |
| Total product lines | 23,040 |
| Distinct transaction IDs | 20,878 |
| Unique customers | 5,506 |
| Total revenue | 48,611,294.81 |

The segment summary also reconciles to:

- 5,506 customers.
- 20,878 unique orders.
- 48,611,294.81 total revenue.

## 5. Analytical Outcome

The SQL transformation process demonstrates:

- Aggregation using `GROUP BY`.
- Record counting using `COUNT`.
- Unique order counting using `COUNT(DISTINCT)`.
- Dataset joining using `LEFT JOIN`.
- Conditional customer classification using `CASE`.
- Customer-level and segment-level summarisation.

## 6. Implementation Platform

All Query Tables and SQL transformations were implemented within Zoho Analytics.

The SQL methodology supports the customer behaviour dashboard and provides a reusable foundation for further customer analytics.
