# Lesson 02: Headings and Text

[← Introduction](01-introduction.md) | [Course home](../README.md) | [Next: Lists →](03-lists.md)

## Learning Goals

Create a clear heading hierarchy; format emphasis; and control paragraphs, line breaks, rules, and quotations.

## Headings

Headings give a document an outline. Do not choose a level because of its visual size; choose it because of its place in the hierarchy. A README should normally have one H1 project title.

### Syntax

```markdown
# H1: Project title
## H2: Major section
### H3: Subsection
#### H4
##### H5
###### H6
```

### Result

More `#` characters create deeper (usually smaller) heading levels. Put a space after the `#`.

### Data/Engineering Example

```markdown
# Customer Churn Analysis
## Data
### Missing Values
## Model
### Evaluation
```

### Try It Yourself

Outline a sales dashboard README with one title, three major sections, and two subsections.

## Emphasis

Use emphasis to guide attention—not to decorate every sentence.

### Syntax

```markdown
**Python**
*Important*
***Very Important***
~~Old approach~~
```

### Result

The text renders as **bold**, *italic*, ***bold italic***, and ~~strikethrough~~. Strikethrough is useful for transparently marking a changed plan.

### Data/Engineering Example

```markdown
**Best model:** Random Forest
*Note:* Results use the validation set.
***Critical:*** Remove customer identifiers before sharing.
~~Deploy version 1~~ Use version 2 after bias testing.
```

### Try It Yourself

Write a result with a bold metric label, an italic note, and a struck-through outdated tool.

## Paragraphs and Line Breaks

### Syntax

```markdown
This is the first paragraph.

This is the second paragraph.
This is still the second paragraph.

First line with a deliberate break.<br>
Second line.
```

### Result

A blank line starts a paragraph. A normal newline may render as a space. Two trailing spaces force a line break, but separate paragraphs are usually clearer. `<br>` also works on many renderers; use it sparingly.

### Data/Engineering Example

Keep the problem statement and the solution in separate paragraphs. Do not use many forced breaks to imitate spacing.

### Try It Yourself

Write a two-paragraph dataset description, then add a two-line address using a deliberate line break.

## Blockquotes and Horizontal Rules

### Syntax

```markdown
> The warehouse refresh runs at 02:00 UTC.

---
```

### Result

`>` visually separates quoted or important information. Three hyphens on their own line create a thematic divider.

### Data/Engineering Example

> The 87% score is not comparable with production accuracy because the class balance differs.

---

A divider can separate the report from its appendix, but headings are better for normal structure.

### Try It Yourself

Add a blockquote warning about stale dashboard data and a rule before an appendix.

## Mini Challenge

Format a model report with one H1, “Overview” and “Results” H2s, a bold accuracy value, an italic caveat, and a blockquote warning. Complete [Exercise 01](../exercises/01-basic-formatting.md).
