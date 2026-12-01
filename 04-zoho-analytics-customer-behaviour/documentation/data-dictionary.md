# Data Dictionary — Customer Behaviour Analysis

## Overview

This document describes the fields contained in the consolidated retail sales dataset used for the Customer Behaviour Analysis project developed with Zoho Analytics.

The dataset contains 23,040 source records covering customer transactions, product categories, store types and sales values.

## Field Definitions

| Field | Description | Analytical Use |
|---|---|---|
| `dob` | Customer date of birth | Customer demographic analysis |
| `gender` | Customer gender | Customer demographic analysis |
| `city_code` | Customer city reference code | Geographic analysis |
| `transaction_id` | Transaction identifier | Unique order counting |
| `cust_id` | Customer identifier | Customer-level aggregation and segmentation |
| `tran_date` | Transaction date | Purchase frequency and time-based analysis |
| `qty` | Quantity recorded for a transaction line | Units sold analysis |
| `rate` | Rate recorded for the transaction line | Sales and pricing analysis |
| `tax` | Tax amount recorded for the transaction line | Tax-related analysis |
| `total_amt` | Total transaction-line amount | Revenue and customer spend calculations |
| `store_type` | Store or sales channel classification | Store performance analysis |
| `prod_subcat_code` | Product subcategory code | Product classification |
| `prod_cat_code` | Product category code | Product classification |
| `prod_cat` | Product category description | Category-level sales analysis |
| `prod_subcat` | Product subcategory description | Subcategory-level sales analysis |
| `Prod_cat_Conc` | Combined product category field | Product classification and reporting |

## Dataset-Level Information

| Attribute | Value |
|---|---:|
| Total source records | 23,040 |
| Unique customers | 5,506 |
| Distinct transaction IDs | 20,878 |
| Total quantity | 56,120 |
| Total revenue | 48,611,294.81 |
| Coverage period | January 2011 – February 2014 |

## Important Analytical Distinctions

### Transaction Records vs. Unique Orders

The source dataset contains 23,040 transaction records but 20,878 distinct transaction IDs.

These are different measures:

- Transaction records represent individual records or product lines.
- Unique orders represent distinct transaction IDs.

The project maintains this distinction to prevent overcounting orders.

### Customer Purchase Frequency

Purchase frequency is calculated using the number of distinct transaction dates associated with each customer.

It therefore measures the number of purchase dates, not the number of product lines or individual orders.

## Data Privacy

The dataset contains customer-related fields, including customer identifiers, date of birth, gender and city codes.

These fields should not be exposed in public portfolio uploads. Public documentation should use field definitions and aggregated analytical results rather than identifiable customer-level records.
