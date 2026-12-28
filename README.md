# Ames Housing - EDA and Data Cleaning

Exploring and cleaning the Ames Housing dataset with pandas.

## Data
Ames Housing dataset, compiled by Dean De Cock.
- Before cleaning: 2930 rows, 82 columns
- After cleaning: 2842 rows, 80 columns

## Cleaning steps
- Filled missing values: median for `Lot Frontage`, mode for `Electrical`, and "none" labels or 0 for missing features
- Removed inconsistent rows, such as a remodel year before the year built
- Dropped `TotRms AbvGrd` and `Garage Yr Blt` because they overlap with other columns

## How to run
pip install -r requirements.txt