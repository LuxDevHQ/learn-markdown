# Exercise 05: Document a SQL Project

## Brief

A PostgreSQL project creates a `monthly_revenue` view from an `orders` table. Required columns are `order_id`, `order_date`, `status`, and `amount_usd`. Cancelled orders are excluded. The script is `sql/monthly_revenue.sql` and is run with `psql -f sql/monthly_revenue.sql`.

Create `sql-project-readme.md` containing:

- purpose and prerequisites;
- source-table data dictionary;
- setup and execution steps;
- a short, highlighted example query against the view;
- expected output columns;
- an explanation of the cancellation rule;
- security guidance for credentials;
- limitations, including currency conversion not being handled;
- troubleshooting and validation checks.

[View a possible solution](../solutions/05-document-a-sql-project-solution.md).
