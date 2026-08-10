# Lesson 08: Technical Documentation

[← GitHub Markdown](07-github-markdown.md) | [Course home](../README.md) | [Next: Mermaid diagrams →](09-mermaid-diagrams.md)

Good Markdown cannot rescue unclear instructions. Technical documentation helps a specific reader complete a specific task safely and confidently.

## Start with the Reader and Goal

### Syntax (Planning Template)

```markdown
**Audience:** A beginner analyst with Python installed
**Goal:** Reproduce the monthly sales report
**Success:** `reports/monthly-sales.csv` is created
```

### Result

This planning note forces you to define assumptions and a verifiable outcome. Remove internal notes or turn them into a polished prerequisites section before publishing.

### Data/Engineering Example

A pipeline operator needs schedules, inputs, retry steps, ownership, and failure recovery. A portfolio visitor needs the business problem, methods, findings, and a quick path to reproduce them.

### Try It Yourself

Name the audience, goal, prerequisites, and success signal for a SQL project.

## Explain Prerequisites, Setup, Usage, and Output

Put steps in the order users perform them:

1. State supported operating system/tool versions.
2. Explain how to obtain data without exposing secrets.
3. Give copyable installation commands.
4. Give the smallest working command first.
5. Show expected output and where it is saved.
6. Add troubleshooting for likely failures.

### Data/Engineering Example

```markdown
## Run Locally

1. Copy `.env.example` to `.env` and add your own development values.
2. Install packages with `pip install -r requirements.txt`.
3. Run `python src/pipeline.py`.

A successful run writes `outputs/clean-sales.csv`.
```

### Try It Yourself

Rewrite “run the script normally” as reproducible instructions for a beginner.

## Document Data Responsibly

State source, license, date range, schema, cleaning choices, known quality issues, privacy constraints, and whether data is synthetic. Never commit credentials or private customer records. Explain limitations instead of presenting results as universal truth.

## Write for Scanning

Use descriptive headings, short paragraphs, lists for choices, ordered lists for procedures, tables for compact comparisons, and code blocks for exact commands. Define abbreviations such as ETL (extract, transform, load) the first time.

## Test the Documentation

Follow the instructions in a clean environment when possible. Check links, commands, filenames, heading order, spelling, accessibility, and whether results match claims. Ask a beginner to test without verbal help.

## Mini Challenge

Document a CSV-cleaning script for someone seeing it for the first time. Include audience, prerequisites, input schema, setup, use, expected output, troubleshooting, limitations, and an owner. Complete [Exercise 04](../exercises/04-document-a-python-project.md) or [Exercise 05](../exercises/05-document-a-sql-project.md).
