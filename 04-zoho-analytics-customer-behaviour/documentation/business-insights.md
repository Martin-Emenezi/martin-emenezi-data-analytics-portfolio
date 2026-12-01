# Business Insights — Customer Behaviour Analysis

## 1. Executive Summary

The Customer Behaviour Analysis project examines retail purchasing patterns across 5,506 unique customers, using transaction data covering January 2011 to February 2014.

The analysis classifies customers into four segments based on the number of distinct purchase dates and evaluates their contribution to revenue, order volumes and customer spending.

The results show that Regular and Frequent Customers are particularly important to overall business performance, while Occasional and One-time Customers provide opportunities for customer retention and repeat-purchase development.

## 2. Customer Distribution

| Customer Segment | Customers | Customer Share |
|---|---:|---:|
| Regular Customer | 2,443 | 44.4% |
| Occasional Customer | 1,840 | 33.4% |
| Frequent Customer | 758 | 13.8% |
| One-time Customer | 465 | 8.4% |
| **Total** | **5,506** | **100%** |

**Insight:** Regular Customers represent the largest segment, accounting for 44.4% of the customer base. Occasional Customers represent another 33.4%.

Together, these two segments account for approximately 77.8% of customers.

**Business implication:** Customer retention initiatives should protect the existing Regular Customer base, while targeted engagement could encourage Occasional Customers to purchase more frequently.

## 3. Revenue Contribution

| Customer Segment | Segment Revenue | Revenue Share |
|---|---:|---:|
| Regular Customer | 25,247,645.54 | 51.9% |
| Frequent Customer | 11,107,914.16 | 22.9% |
| Occasional Customer | 11,049,245.29 | 22.7% |
| One-time Customer | 1,206,489.83 | 2.5% |
| **Total** | **48,611,294.81** | **100%** |

**Insight:** Regular Customers generate the largest share of revenue, contributing approximately 51.9% of total sales.

Frequent Customers contribute another 22.9%. Together, Regular and Frequent Customers account for approximately 74.8% of revenue.

**Business implication:** Retaining these two segments should be an important consideration in customer relationship and loyalty strategies.

## 4. Average Customer Spend

| Customer Segment | Average Customer Spend |
|---|---:|
| Frequent Customer | 14,654 |
| Regular Customer | 10,335 |
| Occasional Customer | 6,005 |
| One-time Customer | 2,595 |

**Insight:** Frequent Customers have the highest average customer spend, at approximately 14,654 over the dataset period.

Regular Customers have the second-highest average spend, while One-time Customers have the lowest.

**Business implication:** The business could investigate the purchasing patterns and product preferences of Frequent Customers to identify opportunities to strengthen customer value and encourage similar behaviour among Regular Customers.

## 5. Average Purchase Frequency

| Customer Segment | Average Purchase Frequency |
|---|---:|
| Frequent Customer | 7.95 |
| Regular Customer | 4.83 |
| Occasional Customer | 2.56 |
| One-time Customer | 1.00 |

**Insight:** Frequent Customers make purchases on approximately eight distinct dates on average, compared with approximately five dates for Regular Customers.

**Business implication:** Understanding what encourages customers to return could help develop retention initiatives and increase repeat purchasing.

## 6. Unique Orders by Customer Segment

| Customer Segment | Unique Orders | Order Share |
|---|---:|---:|
| Regular Customer | 10,748 | 51.5% |
| Frequent Customer | 5,173 | 24.8% |
| Occasional Customer | 4,490 | 21.5% |
| One-time Customer | 467 | 2.2% |
| **Total** | **20,878** | **100%** |

**Insight:** Regular Customers generate the highest number of unique orders, accounting for approximately 51.5% of all orders.

Frequent Customers contribute another 24.8%.

**Business implication:** Regular and Frequent Customers are important contributors to order activity and should be considered priority segments for retention and customer engagement.

## 7. Overall Business Recommendations

Based on the observed customer behaviour:

1. **Retain Regular Customers:** Protect the largest customer segment and its substantial contribution to revenue and order volumes.

2. **Develop Frequent Customer Loyalty:** Investigate the factors associated with their higher average spend and purchase frequency.

3. **Encourage Repeat Purchases:** Develop targeted engagement initiatives for Occasional Customers to encourage more frequent purchasing.

4. **Improve One-time Customer Retention:** Investigate why customers do not return after their initial purchase and identify opportunities to encourage a second purchase.

5. **Monitor Customer Segment Performance:** Track customer counts, revenue contribution, average spend and purchase frequency over time to evaluate the effectiveness of retention initiatives.

## 8. Analytical Considerations

- Customer segments are based on distinct purchase dates during the available dataset period.
- Average customer spend represents total customer spend divided by the number of customers in each segment.
- Purchase frequency measures distinct purchase dates, not individual transaction records.
- Unique orders are counted using distinct transaction IDs.
- The dataset covers January 2011 to February 2014; findings describe this historical period and should not be interpreted as current customer behaviour.
- Negative sales and quantity records were retained in the source-based calculations and may represent returns or reversals.

## 9. Conclusion

The analysis demonstrates how transactional retail data can be transformed into customer-level insights through SQL and Zoho Analytics.

By combining customer segmentation, revenue contribution, purchase frequency, average customer spend and unique order analysis, the project provides a structured view of customer behaviour and identifies opportunities for customer retention and value development.
