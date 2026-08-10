# Monthly Revenue View

This PostgreSQL project creates a reusable monthly revenue summary from completed orders.

## Prerequisites

- PostgreSQL with an accessible database
- `psql` configured through secure environment variables or a local password file
- An `orders` table with the schema below

| Column | Type | Purpose |
| --- | --- | --- |
| order_id | integer | Unique order |
| order_date | date | Month assignment |
| status | text | Cancellation filter |
| amount_usd | numeric | Revenue in USD |

## Create the View

```bash
psql -f sql/monthly_revenue.sql
```

Do not put passwords in this README, the SQL file, or a committed command.

## Query It

```sql
SELECT revenue_month, revenue_usd
FROM monthly_revenue
ORDER BY revenue_month;
```

The view returns a month and its total US-dollar revenue. Orders whose `status` is `cancelled` are excluded.

## Validation

Compare the view total with a direct filtered `SUM(amount_usd)`, check for null dates, and inspect status values for inconsistent spelling.

## Troubleshooting and Limitations

If the relation is missing, confirm the connection database and schema. The view assumes `amount_usd` is already comparable; it performs no currency conversion and should not be used for mixed-currency inputs.
