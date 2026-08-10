# Retail Sales Dashboard

A sample analytics README showing how to explain a dashboard, not a real production project.

## Business Question

Which product categories and months drive revenue, and where should an analyst investigate changes?

## Data

The example uses synthetic order-level data from January–December 2025.

| Column | Type | Meaning |
| --- | --- | --- |
| order_date | date | Date of purchase |
| category | text | Product category |
| revenue_usd | decimal | Revenue in US dollars |

## Workflow

1. Validate dates, categories, and missing values in SQL.
2. Aggregate monthly revenue.
3. Connect the result to a dashboard.
4. Review outliers before publishing findings.

## Example Query

```sql
SELECT DATE_TRUNC('month', order_date) AS month,
       category,
       SUM(revenue_usd) AS revenue_usd
FROM orders
GROUP BY 1, 2;
```

## Finding

December has the largest observed revenue. This describes the synthetic sample and does not prove seasonality; multiple years would be needed.

## Reproduce

Run `sql/monthly_sales.sql`, then refresh the dashboard connection. In a real repository, link the SQL file and dashboard instructions with working relative paths.

## Limitations

Refunds, costs, and currency conversion are outside scope. The data cannot support profit claims.
