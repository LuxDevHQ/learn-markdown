# Lesson 05: Code in Markdown

[← Links and images](04-links-and-images.md) | [Course home](../README.md) | [Next: Tables →](06-tables.md)

## Inline Code

Inline code identifies commands, filenames, functions, columns, and short expressions inside a sentence.

### Syntax

```markdown
Use `pandas.read_csv()` to load `sales.csv`.
```

### Result

Backticks give the code a distinct monospace style: use `pandas.read_csv()` to load `sales.csv`.

### Data/Engineering Example

Tell a user to run `python analysis.py` or query the `customer_id` column. Do not use code styling merely for emphasis.

### Try It Yourself

Write one sentence containing a shell command, filename, and Python function as inline code.

## Fenced Code Blocks

Use three backticks before and after multi-line code. Four backticks surround the examples below so you can see the inner fence.

### Syntax

````markdown
```python
import pandas as pd

df = pd.read_csv("sales.csv")
print(df.head())
```
````

### Result

The renderer preserves spacing and, because of the `python` language tag, highlights Python syntax.

```python
import pandas as pd

df = pd.read_csv("sales.csv")
print(df.head())
```

### Data/Engineering Examples

**SQL**

```sql
SELECT region, SUM(revenue) AS total_revenue
FROM sales
GROUP BY region
ORDER BY total_revenue DESC;
```

**Bash**

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

**JSON**

```json
{"model": "random_forest", "accuracy": 0.87}
```

### Try It Yourself

Add highlighted blocks for a Python data load, a SQL aggregation, and the command used to run them.

## Choosing a Language Tag

Use `python`, `sql`, `bash`, `json`, `yaml`, or another accurate tag. Use `text` for output or logs. Never put secrets in an example. Keep examples small, runnable, and consistent with the instructions around them.

## Showing Markdown Source

To demonstrate a fenced block, wrap it with a longer fence (four backticks), as this lesson does. For a literal backtick inside inline code, use two backticks: ``Use `code` here``.

## Mini Challenge

Write a “Run the Pipeline” section with prerequisites, a Bash command, one SQL query, expected `text` output, and an explanation of each. Complete [Exercise 03](../exercises/03-code-and-tables.md).
