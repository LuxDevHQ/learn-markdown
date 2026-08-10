# Lesson 04: Links and Images

[← Lists](03-lists.md) | [Course home](../README.md) | [Next: Code →](05-code.md)

## Links

Links connect a claim or instruction to its destination. Descriptive text such as “Pandas installation guide” is more accessible and useful than “click here.”

### Syntax

```markdown
[Pandas documentation](https://pandas.pydata.org/docs/)
```

### Result

The words become a clickable link while the URL stays hidden.

### Data/Engineering Example

```markdown
- Read the [data dictionary](../CHEATSHEET.md).
- Open the [analysis example](../examples/data-analysis-readme.md).
- Download the [public dataset](https://example.org/datasets/sales.csv).
- View the [sales dashboard](https://example.org/dashboards/sales).
```

Always verify that every relative target exists in your project.

### Try It Yourself

Add links to official documentation for two tools. Make the link text explain what readers will find.

## Relative Links

A relative link starts from the current file: `../` goes up one directory and `folder/file.md` goes down. Relative links survive forks and branch changes better than hard-coded GitHub URLs.

### Syntax

```markdown
[Course home](../README.md)
[Code lesson](05-code.md)
```

### Result

Both links navigate inside this repository.

### Try It Yourself

From this lesson, link to the root cheat sheet and Lesson 1.

## Section Links and Contents

GitHub usually creates a lowercase anchor from a heading, replaces spaces with hyphens, and removes most punctuation.

### Syntax

```markdown
- [Relative Links](#relative-links)
- [Section Links and Contents](#section-links-and-contents)
```

### Result

Readers jump to a section on the same page. Duplicate or complex headings can produce surprising anchors, so test them in GitHub.

### Try It Yourself

Add a three-item table of contents to a practice file.

## Images and Alt Text

### Syntax

```markdown
![Bar chart showing monthly revenue increasing from January to March](../images/monthly-revenue.png)
```

### Result

The renderer displays the image if the path exists. If it cannot load—or a screen reader is used—the alternative text communicates its purpose. Do not write only “chart”; state its meaningful message. The path above is illustrative because this course does not need image assets.

### Data/Engineering Example

Store project images in `images/` or `docs/images/`, use short lowercase filenames, and describe the chart's trend in nearby text as well as its alt text.

Images can also be links:

```markdown
[![Pipeline status badge](https://example.org/status.svg)](https://example.org/builds)
```

### Try It Yourself

Write image Markdown for a confusion matrix in `images/confusion-matrix.png`, with useful alt text.

## Mini Challenge

Create a “Resources” section linking a local notebook, dataset source, dashboard, and documentation. Add a contents link and an image with alt text. Test every link. Complete [Exercise 02](../exercises/02-lists-and-links.md).
