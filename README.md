# Retail orders cleaning and validation

Source: VirtualWorks practice dataset retail_orders_raw.csv, supplied in the VirtualWorks Data Analytics Task 1 ZIP. The source describes the records as synthetic.

## Results

| Stage | Rows |
|---|---:|
| Raw | 1,251 |
| Exact duplicates removed | 37 |
| Conflicting-ID records quarantined | 6 |
| Invalid-quantity records quarantined | 18 |
| Clean | 1,190 |

All 12 structural validation checks passed. The clean data has unique order IDs and no exact duplicates. Missing numeric values have explanatory status columns.

## Contents

- retail_cleaning.ipynb — reproducible pandas workflow
- cleaning_log.csv — rules, reasons and affected-row counts
- raw_profile.csv — column types, blanks and repeated values
- validation.csv — validation results

## Reproduce

Place the original retail_orders_raw.csv from the supplied VirtualWorks ZIP beside the notebook. Install Python 3 and pandas 2.2 or later, then run all cells in Jupyter or Colab from that directory. The notebook generates the clean CSV, logs, row audit and quarantine locally. The source and row-level outputs are excluded from this repository.

## Decisions

Slash dates use day/month/year per the supplied dictionary. City and category aliases are mapped explicitly. Missing states are inferred only where the normalized city has one observed state. Missing cities cannot be inferred from state alone. Prices are INR and discounts are fractions. Missing prices and discounts remain unknown. Invalid ratings are flagged. Card subtypes are grouped as Card. All records sharing a conflicting ID are quarantined, as are nonpositive quantities.

Cleaning-log counts are sequential and may overlap across rules. Numeric parsing counts every retained row because its type changes. Adding a status column counts every row.
