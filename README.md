---
license: cc-by-4.0
task_categories:
  - tabular-classification
  - tabular-regression
language:
  - en
tags:
  - housing
  - affordability
  - rent-burden
  - census
  - county-level
  - economics
  - inequality
  - minimum-wage
  - us-data
pretty_name: US Housing Affordability Crisis by County
size_categories:
  - 1K<n<10K
dataset_info:
  features:
    - name: fips
      dtype: string
    - name: county_name
      dtype: string
    - name: total_renters
      dtype: int64
    - name: pct_rent_burdened_30plus
      dtype: float64
    - name: pct_rent_burdened_50plus
      dtype: float64
    - name: median_gross_rent
      dtype: int64
    - name: median_household_income
      dtype: int64
    - name: total_housing_units
      dtype: int64
    - name: owner_occupied
      dtype: int64
    - name: renter_occupied
      dtype: int64
    - name: pct_renter
      dtype: float64
    - name: annual_rent
      dtype: int64
    - name: rent_to_income_ratio
      dtype: float64
    - name: affordability_category
      dtype: string
    - name: hours_at_min_wage_for_rent
      dtype: float64
    - name: weeks_at_min_wage_for_rent
      dtype: float64
  splits:
    - name: train
      num_examples: 3222
---

# US Housing Affordability Crisis by County

A snapshot of 2022 Census ACS housing affordability metrics for 3,222 US counties, county equivalents, and Puerto Rico municipios. I combine rent burden, income, and tenure estimates with calculated affordability and minimum wage comparisons in one CSV.

## What's Inside

- 3,222 records: every US county plus Puerto Rico's 78 municipios
- Rent burden percentages (30% and 50% thresholds)
- Computed affordability metrics
- Minimum wage hours needed for rent
- Census ACS 2022 source data

## Why This Dataset Exists

Raw Census data requires pulling from multiple tables and computing derived metrics. This dataset integrates 4 ACS tables and adds calculated fields:

| Computed Field | Calculation |
|----------------|-------------|
| annual_rent | Median monthly gross rent × 12 |
| rent_to_income_ratio | Annual rent / median household income × 100, rounded to two decimals |
| affordability_category | Affordable (ratio under 30): 3,183 records. Moderately Burdened (30 and up): 29. Empty for the 10 counties with no rent estimate (see Missing Values) |
| pct_renter | Renter-occupied units / occupied units × 100, rounded to two decimals |
| hours_at_min_wage_for_rent | Monthly rent / the fixed $7.25 hourly wage, rounded to whole hours |
| weeks_at_min_wage_for_rent | Stored hours / 40 hours per week, rounded to one decimal |

`rent_to_income_ratio` compares median gross rent with median income for all households, including owners. It is a ratio of two county medians, not the share of renter households paying at least 30% or 50% of their income in rent. The `affordability_category` labels use this ratio; the separate `pct_rent_burdened_30plus` and `pct_rent_burdened_50plus` fields describe renter burden from B25070.

## Data Sources

| Fields | Census Table |
|--------|--------------|
| `total_renters`, `pct_rent_burdened_30plus`, `pct_rent_burdened_50plus` | B25070: Gross Rent as Percentage of Household Income |
| `median_gross_rent` | B25064: Median Gross Rent |
| `median_household_income` | B19013: Median Household Income |
| `total_housing_units`, `owner_occupied`, `renter_occupied` | B25003: Tenure |

Despite its name, `total_housing_units` is the B25003 occupied-unit total, not a count that includes vacant housing. Every row equals `owner_occupied + renter_occupied`. The stored `total_renters` also equals `renter_occupied` in every row; these are occupied-unit counts, not counts of individual people.

### Provenance limits

The recorded source is Census ACS 2022, using the four tables above. The original extraction code, raw table estimates, exact ACS product (1-year or 5-year), and estimate variable IDs are not included. The CSV contains the merged county-level results, but the original retrieval and join procedure is undocumented.

The source bins used for the two B25070 burden percentages and their denominators are also undocumented. In particular, I cannot verify whether households for which burden was not computed were excluded from the denominator. The merged CSV has neither the original bins nor those counts, so it is insufficient to reproduce or validate those percentages. These source details need confirmation before recreating the extraction.

## Usage

Run this example from the repository directory in Python with pandas available. Keep `fips` as text to preserve leading zeros. To explore plots and queries, open `demo_notebook.ipynb` with a Python 3 kernel in the same directory and run its cells in order; it also uses matplotlib and seaborn.

```python
import pandas as pd

df = pd.read_csv('housing_crisis_merged.csv', dtype={'fips': str})
print(f"Total county records: {len(df):,}")

# Find counties whose ratio of medians is at least 30%
burdened = df[df['affordability_category'] == 'Moderately Burdened']
print(f"Median rent / all-household income is at least 30%: {len(burdened):,}")

# Counties where rent requires 100+ hours at minimum wage
extreme = df[df['hours_at_min_wage_for_rent'] >= 100]
print(f"100+ hours at min wage: {len(extreme):,}")
```

This is a single-year snapshot, with no time series or geographic coordinates. The wage comparison uses a fixed $7.25 per hour and a 40-hour week, without taxes, other expenses, or state and local wage differences. No extraction script or automated test suite is included.

## Missing Values

The Census Bureau publishes no median gross rent for ten sparsely populated counties, and no median household income for one of them. In those rows `median_gross_rent` is empty (and `median_household_income` for Loving County, Texas), and so are the fields computed from them: `annual_rent`, `rent_to_income_ratio`, `affordability_category` and both minimum-wage fields. pandas reads the empty cells as `NaN`.

The ten: Alpine County, California; Owsley County, Kentucky; Cameron Parish, Louisiana; Borden, Glasscock, Kenedy, King, Loving and Terrell counties, Texas; Daggett County, Utah.

Before November 10, 2026 these cells held the Census placeholder `-666666666` and values computed from it.

## License

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The Census data is public domain; the derived fields are mine. See [LICENSE.md](LICENSE.md) for the compiled dataset's license notice and citation.

## Distribution

- **Kaggle**: [lucassteuber/us-housing-affordability-crisis](https://www.kaggle.com/datasets/lucassteuber/us-housing-affordability-crisis)
- **HuggingFace**: [lukeslp/us-housing-affordability-crisis](https://huggingface.co/datasets/lukeslp/us-housing-affordability-crisis)
- **GitHub Gist**: [Demo Notebook](https://gist.github.com/lukeslp/02fc9010feb6e8657b6439303037e5f0)

## Structured Data (JSON-LD)

```json
{
  "@context": "https://schema.org",
  "@type": "Dataset",
  "name": "US Housing Affordability Crisis by County",
  "description": "3,222 US counties with rent burden analysis, affordability metrics, and minimum wage comparisons. Derived from Census ACS 2022 data.",
  "url": "https://www.kaggle.com/datasets/lucassteuber/us-housing-affordability-crisis",
  "sameAs": "https://huggingface.co/datasets/lukeslp/us-housing-affordability-crisis",
  "license": "https://creativecommons.org/licenses/by/4.0/",
  "creator": {
    "@type": "Person",
    "name": "Luke Steuber",
    "url": "https://lukesteuber.com"
  },
  "keywords": ["housing", "affordability", "rent burden", "census", "economics", "inequality", "minimum wage"],
  "temporalCoverage": "2022",
  "spatialCoverage": {
    "@type": "Place",
    "name": "United States"
  },
  "distribution": [
    {
      "@type": "DataDownload",
      "encodingFormat": "text/csv",
      "contentUrl": "https://www.kaggle.com/datasets/lucassteuber/us-housing-affordability-crisis"
    }
  ]
}
```
