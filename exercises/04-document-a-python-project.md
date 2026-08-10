# Exercise 04: Document a Python Project

## Brief

A script at `src/clean_sales.py` reads `data/raw-sales.csv`, removes duplicate order IDs, fills missing regions with `Unknown`, and writes `data/clean-sales.csv`. It needs Python 3.11 and pandas. Users run `python src/clean_sales.py`.

Create `python-project-readme.md` with:

- a clear title and purpose;
- prerequisites and installation (`pip install pandas`);
- input/output descriptions and a compact schema table;
- the exact run command and expected success message;
- a project structure list;
- data-quality decisions and limitations;
- troubleshooting for a missing input file;
- next steps and a contribution invitation.

Do not invent an accuracy score or claim that missing regions were recovered. They were labeled `Unknown`.

## Review Test

Could a beginner reproduce the output without asking you where to put the CSV?

[View a possible solution](../solutions/04-document-a-python-project-solution.md).
