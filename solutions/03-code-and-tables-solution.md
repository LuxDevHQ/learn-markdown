# Customer Order Guide

Load `orders.csv` with `pandas.read_csv()` and use `customer_id` as the customer key.

```python
import pandas as pd

orders = pd.read_csv("orders.csv")
print(orders.head())
```

```sql
SELECT customer_id, COUNT(*) AS order_count
FROM orders
GROUP BY customer_id;
```

```bash
python analyze.py
```

> [!WARNING]
> Keep database passwords in environment variables, not Markdown or source control.

| Column | Type | Meaning |
| --- | --- | --- |
| order_id | integer | Unique order identifier |
| customer_id | integer | Customer identifier |
| order_date | date | Purchase date |
| amount_usd | decimal | Order value in US dollars |

| Customer | Orders |
| --- | ---: |
| 101 | 4 |
| 102 | 2 |

Customer 101 placed two more orders than customer 102 in this sample.
