# Lesson 03: Lists

[← Headings and text](02-headings-and-text.md) | [Course home](../README.md) | [Next: Links and images →](04-links-and-images.md)

## Unordered Lists

Use unordered lists when sequence does not matter.

### Syntax

```markdown
- Python
- SQL
- Power BI
```

### Result

Each `-` becomes a bullet. Use one marker style consistently.

### Data/Engineering Example

List a project's technologies or data sources without implying an order.

### Try It Yourself

List four tools used in an analytics project.

## Ordered Lists

Use ordered lists for steps or ranking.

### Syntax

```markdown
1. Extract data
2. Transform data
3. Load data
```

### Result

The items appear numbered. Many renderers automatically calculate numbers if every source item begins with `1.`, but explicit numbers are friendlier for beginners.

### Data/Engineering Example

Use a numbered list for reproducible model-training or database-migration instructions.

### Try It Yourself

Write four ordered steps for running a Python analysis.

## Nested Lists

Indent child items consistently so readers can see groups.

### Syntax

```markdown
- Data Engineering
  - Kafka
  - Airflow
  - PostgreSQL
- Data Science
  - Pandas
  - Scikit-learn
```

### Result

Indented bullets appear beneath their parent. Avoid nesting more than two or three levels.

### Data/Engineering Example

Group dependencies by pipeline layer, team, or language.

### Try It Yourself

Create parent items for “Sources,” “Processing,” and “Outputs,” with two children each.

## Task Lists

GitHub task lists make progress visible.

### Syntax

```markdown
- [x] Collect dataset
- [x] Clean data
- [ ] Train model
- [ ] Deploy model
```

### Result

`[x]` renders checked and `[ ]` unchecked. Include the spaces exactly. In issues and pull requests, task items may be interactive.

### Data/Engineering Example

Track a sprint, data-quality investigation, or reproducibility checklist. Do not use task lists as a replacement for a full project tracker on large teams.

### Try It Yourself

Make a five-task checklist for publishing a dashboard; complete two tasks.

## Mini Challenge

Document an ETL pipeline with an ordered main flow, a nested list of technologies, and a launch checklist. Then complete [Exercise 02](../exercises/02-lists-and-links.md).
