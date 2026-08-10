# Lesson 09: Mermaid Diagrams and Math

[← Technical documentation](08-technical-documentation.md) | [Course home](../README.md) | [Next: Writing a README →](10-writing-a-readme.md)

Mermaid stores diagrams as reviewable text. GitHub can render supported Mermaid blocks, but syntax support varies by platform and version.

## A Pipeline Flowchart

### Syntax

````markdown
```mermaid
flowchart LR
  A[Raw CSV] --> B[Validate]
  B --> C[Transform]
  C --> D[(Warehouse)]
  D --> E[Dashboard]
```
````

### Result

```mermaid
flowchart LR
  A[Raw CSV] --> B[Validate]
  B --> C[Transform]
  C --> D[(Warehouse)]
  D --> E[Dashboard]
```

`LR` means left to right; arrows describe flow. Labels should be short and the prose below should explain important details.

### Data/Engineering Example

The diagram shows lineage from source to dashboard. It helps a new engineer locate validation and storage boundaries.

### Try It Yourself

Add a failed-validation path from `Validate` to a `Quarantine` node.

## Sequence Diagrams

### Syntax

````markdown
```mermaid
sequenceDiagram
  Analyst->>API: Request report
  API->>Warehouse: Run query
  Warehouse-->>API: Return rows
  API-->>Analyst: Return summary
```
````

### Result

Participants and arrows show the order of interactions, useful for APIs and streaming workflows.

### Try It Yourself

Diagram a notebook requesting predictions from a model API.

## Mathematical Notation

GitHub supports LaTeX-style mathematical expressions in suitable Markdown contexts.

### Syntax

```markdown
The mean is $\bar{x}=\frac{1}{n}\sum_{i=1}^{n}x_i$.

$$
RMSE = \sqrt{\frac{1}{n}\sum_{i=1}^{n}(y_i-\hat{y}_i)^2}
$$
```


### Result

Single dollar signs create inline math; double dollar signs create display math on supported renderers. Define every variable and also explain the formula in words.

### Data/Engineering Example

RMSE is the square root of the average squared prediction error. Lower is better when models use the same target and evaluation set.

### Try It Yourself

Write precision as a formula, then define true positives and false positives in plain language.

## Diagram Best Practices

Keep diagrams focused, use stable node identifiers, avoid sensitive infrastructure details, explain them in nearby prose, and preview on the target platform. For accessibility, include a textual description of the flow.

## Mini Challenge

Create a Mermaid pipeline with at least five nodes, one decision/failure path, and a prose description. Add one relevant formula and define its symbols.
