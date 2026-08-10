# Sales Data Cleaner

A small Python project that standardizes raw sales data for later analysis.

## Prerequisites and Installation

- Python 3.11
- A raw CSV saved as `data/raw-sales.csv`

```bash
pip install pandas
```

## Data

The script reads `data/raw-sales.csv` and writes `data/clean-sales.csv`.

| Column | Requirement |
| --- | --- |
| order_id | Unique after cleaning |
| region | Missing values become `Unknown` |

## Run

From the project root:

```bash
python src/clean_sales.py
```

Expected message:

```text
Created data/clean-sales.csv
```

## Project Structure

- `src/clean_sales.py` — cleaning logic
- `data/raw-sales.csv` — required input
- `data/clean-sales.csv` — generated output

## Decisions and Limitations

Duplicate `order_id` values are removed. A missing region is labeled `Unknown`; the script does not recover its real value. Results still depend on source accuracy.

## Troubleshooting

If `FileNotFoundError` appears, confirm that the input is named `raw-sales.csv` inside `data/` and run the command from the project root.

## Next Steps and Contributing

Add automated schema tests and a requirements file. Contributions should include a small synthetic test case and must not include customer records.
