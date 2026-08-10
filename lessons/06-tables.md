# Lesson 06: Tables

[← Code](05-code.md) | [Course home](../README.md) | [Next: GitHub Markdown →](07-github-markdown.md)

## Basic Tables

Tables compare compact, structured values. Use a list instead when cells contain long paragraphs.

### Syntax

```markdown
| Column | Type | Description |
| --- | --- | --- |
| order_id | integer | Unique order identifier |
| revenue | decimal | Revenue in USD |
```

### Result

| Column | Type | Description |
| --- | --- | --- |
| order_id | integer | Unique order identifier |
| revenue | decimal | Revenue in USD |

The separator row is required. Outer `|` characters are optional, but including them improves source readability.

### Data/Engineering Example

The table acts as a small data dictionary so an analyst knows a column's type and meaning before querying it.

### Try It Yourself

Document `customer_id`, `signup_date`, and `churned` columns.

## Alignment and Formatting

### Syntax

```markdown
| Model | Accuracy | Status |
| :--- | ---: | :---: |
| Logistic Regression | 0.81 | Baseline |
| Random Forest | **0.87** | Selected |
```

### Result

A colon on the left aligns left, on the right aligns right, and on both sides centers. Inline Markdown works inside cells.

| Model | Accuracy | Status |
| :--- | ---: | :---: |
| Logistic Regression | 0.81 | Baseline |
| Random Forest | **0.87** | Selected |

### Data/Engineering Example

Right-align numbers for easy comparison, but explain what the metric and evaluation split mean nearby.

### Try It Yourself

Create a model comparison table with three models and two metrics.

## Special Characters and Accessible Tables

Escape a literal pipe inside a cell as `\|`, or use an HTML entity where necessary. Keep headings explicit, include units, and summarize the important conclusion in prose. Large datasets belong in CSV/database files, not README tables.

## Mini Challenge

Create a five-row data dictionary and a three-row experiment table. Include missing-value rules and metric units. Then complete [Exercise 03](../exercises/03-code-and-tables.md).
