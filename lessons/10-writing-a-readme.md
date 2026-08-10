# Lesson 10: Writing a Professional README

[← Mermaid diagrams](09-mermaid-diagrams.md) | [Course home](../README.md) | [Final project →](../exercises/06-final-readme-project.md)

A README is a guided first experience, not a storage place for every project detail. It should answer: What is this? Why does it matter? Can I use or reproduce it? What did you learn?

## Recommended Structure

```markdown
# Project Name

One-sentence purpose.

## Table of Contents
## Problem Statement
## Dataset
## Methods or Architecture
## Results
## Prerequisites
## Installation
## Usage
## Project Structure
## Limitations
## Next Steps
## Contributing
## License
## Contact or Acknowledgments
```

Adapt the headings to the project. A dashboard may emphasize findings; a library may emphasize installation and API use; a pipeline may emphasize architecture and operations.

## Write Each Section for a Job

- **Title and summary:** identify the project in seconds.
- **Problem:** name the user, question, and value without exaggerated claims.
- **Data:** state source, license, time period, schema, privacy, and limitations.
- **Methods/architecture:** explain important choices; link details elsewhere.
- **Results:** add context, evaluation method, charts with alt text, and honest caveats.
- **Setup and usage:** provide tested, ordered, copyable steps and expected output.
- **Structure:** explain important directories rather than listing every file.
- **Limitations/next steps:** make uncertainty and remaining work visible.
- **Contributing/license/contact:** tell readers how they may use the work or get help.


## A Small Data Project Example

````markdown
# Nairobi Retail Sales Analysis

An exploratory analysis of monthly revenue patterns in a synthetic retail dataset.

## Quick Start

```bash
pip install -r requirements.txt
python src/analyze.py
```

The command writes charts to `reports/figures/`.

## Key Finding

Revenue peaked in December, but missing October records limit year-over-year comparison.
````


## README Quality Checklist

- [ ] One H1 and a logical heading hierarchy
- [ ] Clear audience, problem, and scope
- [ ] Contents links work for a long README
- [ ] Data provenance and privacy are addressed
- [ ] Setup works from a clean environment
- [ ] Commands have accurate language tags
- [ ] Results identify metric, split, baseline, and limitation
- [ ] Images have meaningful alt text
- [ ] Relative links and filenames work
- [ ] No secrets, private data, or unsupported claims
- [ ] License and contribution expectations are clear

## Try It Yourself

Choose one example in [`examples/`](../examples/) and identify how every section helps a first-time reader. Suggest one improvement.

## Final Challenge

Complete the [Final README Project](../exercises/06-final-readme-project.md). Ask someone unfamiliar with your project to follow it without your help, revise unclear parts, and preview the result on GitHub.
