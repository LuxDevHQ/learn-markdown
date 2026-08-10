# Lesson 07: GitHub Flavored Markdown

[← Tables](06-tables.md) | [Course home](../README.md) | [Next: Technical documentation →](08-technical-documentation.md)

GitHub Flavored Markdown (GFM) adds useful collaboration features. Some features may not render on other platforms, so preview where your audience will read the document.

## Escaping Markdown Characters

### Syntax

```markdown
\*This shows literal asterisks\*
Use \# when a hash must not become a heading.
```

### Result

A backslash tells the renderer to display a formatting character literally: \*not italic\*. Escaping is useful when teaching syntax or documenting wildcard commands.

### Try It Yourself

Display literal `*`, `#`, `[`, and `]` characters.

## Alerts and Callouts

### Syntax

```markdown
> [!NOTE]
> The sample contains synthetic customer records.

> [!TIP]
> Create a virtual environment first.

> [!WARNING]
> Never commit API keys.
```

### Result

GitHub renders supported types (`NOTE`, `TIP`, `IMPORTANT`, `WARNING`, and `CAUTION`) as prominent callouts. Use them sparingly; ordinary information belongs in paragraphs.

### Data/Engineering Example

Use a warning for destructive migration commands and a note for dataset assumptions.

### Try It Yourself

Write one tip about Python environments and one warning about personally identifiable information.

## Collapsible Sections with HTML

### Syntax

```html
<details>
<summary>Show complete training log</summary>

Long output goes here.

</details>
```

### Result

GitHub displays a disclosure control. Keep blank lines around Markdown inside HTML tags. Do not hide information needed for setup or safety.

### Try It Yourself

Put optional troubleshooting output in a collapsible section.

## Footnotes

### Syntax

```markdown
Accuracy alone can mislead on imbalanced data.[^metric]

[^metric]: Also report precision, recall, and class distribution.
```


### Result

On supported renderers, the reference links to a note collected near the document's end. Footnotes support evidence without interrupting a paragraph.

### Try It Yourself

Cite a dataset source with a footnote and include its access date.

## Mentions and Emoji

`@username` can notify a GitHub user in issues, pull requests, or discussions. Mention only people who need to act; example usernames in static course files need not correspond to real users. Emoji can help scan status—✅ passed, ⚠️ warning, ❌ failed—but words must carry the meaning too. GitHub supports both Unicode emoji and many shortcodes such as `:bar_chart:`.

### Try It Yourself

Write a review request with one mention and a three-item status summary that remains understandable without color.

## HTML Inside Markdown

HTML can fill small gaps:

```html
Press <kbd>Ctrl</kbd> + <kbd>C</kbd> to stop the process.<br>
```

GitHub sanitizes unsafe HTML and does not support every tag or attribute. Prefer normal Markdown because it is more portable and easier for beginners.

## Mini Challenge

Create a data-release note with a warning, one footnote, literal Markdown symbols, a reviewer mention, status emoji, and optional collapsed logs. Preview it on GitHub.
