# Markdown Cheat Sheet

Use this page for reference after learning the concepts in the [lessons](lessons/). Support can differ between Markdown platforms; GitHub-specific features are marked.

## Text and Structure

| Goal | Markdown |
| --- | --- |
| Heading levels | `# H1` through `###### H6` |
| Bold | `**important**` |
| Italic | `*note*` |
| Bold italic | `***critical***` |
| Strikethrough | `~~removed~~` |
| Blockquote | `> Important result` |
| Horizontal rule | `---` on its own line |
| Escape a symbol | `\*not italic\*` |

Separate paragraphs with a blank line. For a deliberate line break, end a line with two spaces or use `<br>` sparingly.

## Lists

```markdown
- Python
  - pandas
1. Extract
2. Load
- [x] Profile data
- [ ] Train model
```

Indent nested items consistently (two or four spaces). Task lists are part of GitHub Flavored Markdown (GFM).

## Links and Images

```markdown
[Pandas documentation](https://pandas.pydata.org/docs/)
[Code lesson](lessons/05-code.md)
[Jump to Lists](#lists)
![Bar chart showing monthly revenue](images/revenue.png)
```

Use descriptive link text and meaningful image alt text. Encode spaces in URLs or, better, avoid spaces in filenames.

## Code

````markdown
Run `python analysis.py`.

```python
import pandas as pd
df = pd.read_csv("data/sales.csv")
```
````

Common language tags include `python`, `sql`, `bash`, `json`, `yaml`, and `text`.

## Tables

```markdown
| Column | Type | Meaning |
| :--- | :---: | ---: |
| revenue | float | Monthly revenue |
```

Colons align columns left, center, or right. Keep tables small; use lists for long prose.

## GitHub Features

````markdown
> [!WARNING]
> Do not commit credentials.

@username please review this query.

An observation needs a source.[^1]
[^1]: Data quality report, 2026.

<details>
<summary>Show logs</summary>

Hidden details go here.
</details>
````

Alerts, mentions, footnotes, and `<details>` depend on the renderer. Mentions notify users only in suitable GitHub contexts.

## HTML, Emoji, Math, and Mermaid

````markdown
<kbd>Ctrl</kbd> + <kbd>C</kbd>

:bar_chart: 📊

The mean is $\bar{x}=\frac{1}{n}\sum_{i=1}^{n}x_i$.

```mermaid
flowchart LR
  A[CSV] --> B[Transform] --> C[(Warehouse)]
```
````

GitHub sanitizes unsafe HTML. Prefer Markdown over HTML unless Markdown cannot express the result. See [Lesson 09](lessons/09-mermaid-diagrams.md) for diagrams and math.

## Professional README Checklist

- [ ] One clear H1 project title
- [ ] One-sentence purpose and problem statement
- [ ] Contents for long documents
- [ ] Data source and ethical/licensing notes
- [ ] Reproducible prerequisites, setup, and usage
- [ ] Results with context—not metrics alone
- [ ] Project structure and technology choices
- [ ] Limitations, next steps, license, and contact/contribution details
- [ ] Working relative links, useful alt text, and no secrets
