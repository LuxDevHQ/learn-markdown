# Lesson 01: Introduction to Markdown

[← Course home](../README.md) | [Next: Headings and text →](02-headings-and-text.md)

## Learning Goals

You will learn what Markdown is, why it exists, where it appears, and how to create your first `.md` document.

## What Is Markdown?

Markdown is plain text with small formatting signals. It exists so people can write readable documents without clicking formatting buttons or writing lots of HTML. A `.md` file opens in any text editor, remains easy to review in Git, and can be rendered as a formatted page.

### Markdown, Plain Text, and HTML

| Format | Example | Best quality |
| --- | --- | --- |
| Plain text | `Project Results` | Universal, but has no structure |
| Markdown | `# Project Results` | Readable source and quick formatting |
| HTML | `<h1>Project Results</h1>` | Precise control, but more complex |

Markdown is converted to HTML by tools such as GitHub. You usually write Markdown and let the platform do that conversion.

## Where Will You Use It?

- **GitHub:** repository pages, issues, pull requests, and discussions
- **Jupyter Notebooks:** explanatory cells beside Python code and charts
- **Technical documentation:** setup instructions, API guides, and data dictionaries
- **Project reports:** methods, findings, limitations, and next steps

## README.md

“README” means “read me first.” Repositories commonly include `README.md` at their top level because GitHub automatically displays it as the project's landing page. It should help a visitor understand the project and begin using it.

## Your First Markdown Document

### Syntax

```markdown
# My First Data Project

This project analyzes customer sales data.

**Tools:**

- Python
- Pandas
- PostgreSQL
```

### Result

The first line becomes the largest heading, the description becomes a paragraph, “Tools” is bold, and the technologies form a bulleted list.

### Data/Engineering Example

A teammate opening this README can immediately identify the goal and technical stack before reading code.

### Try It Yourself

1. Create a file named `my-first-project.md`.
2. Add a project title, one-sentence purpose, and three tools.
3. Preview the file in GitHub or your editor.
4. Change one tool and notice that the source remains ordinary text.

## Mini Challenge

Write a five-line introduction for a project that analyzes public transport delays. Include one heading, one paragraph, and one bold label.

## Check Your Understanding

- Why is a README usually named `README.md`?
- What advantage does Markdown have over HTML for beginners?
- Where would a Markdown cell help inside a notebook?

**Next:** [Lesson 02 — Headings and Text](02-headings-and-text.md)
