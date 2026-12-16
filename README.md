# customer_churn_analysis
My Data Analytics Project  
# Customer Churn Analysis

An end-to-end analysis of subscription customer churn using **SQL (SQLite), Python, pandas, Matplotlib and Seaborn**.

## The question

Which customers are cancelling their subscriptions, and what signals go along with it?

## Key findings

| Metric | Result |
|---|---|
| Churn rate | **28.57%** (6 of 21 customers) |
| Retention rate | 71.43% |
| Average revenue per user (monthly charges) | 18.85 |
| Monthly charges lost to churn | 73.94 (about 19% of the total) |
| Escalation rate | 19.05% (4 of 21 customers) |

- **Basic plan customers churned most:** 60% (3 of 5), compared with 22% for Standard (2 of 9) and 14% for Premium (1 of 7).
- **Escalations are strongly associated with churn** (correlation 0.77). All 4 customers whose latest complaint was escalated had cancelled, against 2 of the other 17.
- **Monthly contracts go with higher churn** than annual ones (correlation of -0.52 between annual contract and churn).
- **The existing churn score tracks actual churn closely** (correlation 0.86).

![Correlation heatmap](images/correlation_heatmap.png)

## Suggested actions

1. Follow up quickly on escalated complaints, as these customers are a priority for retention.
2. Review what Basic plan customers get for the price.
3. Test incentives for moving from monthly to annual contracts.

## Approach

1. **Data extraction:** loaded three tables (customer, subscription, support) from a SQLite database into pandas.
2. **Data cleaning:** renamed and dropped columns, converted date types and standardised gender labels and filled missing countries.
3. **Data preparation:** counted complaints per customer, kept each customer's latest support record to avoid duplicate rows, and merged the three tables.
4. **Feature engineering:** created churn flag, tenure in days and churn risk band (low, medium, high).
5. **Analysis and visualisation:** calculated business KPIs and built trend, bar, heatmap, pair and category plots and pivot tables.

## Skills demonstrated

SQL querying, data cleaning, joining tables, feature engineering, KPI reporting, ordinal encoding, correlation analysis and data visualisation.

## Limitations

- The dataset is very small (21 customers), so the findings are indicative and not statistically conclusive.
- Correlation does not show that escalations or contract type cause churn.
- Missing country values are inferred from the customer's state.
- Tenure for active customers is measured up to the day the notebook is run, so it changes over time.



