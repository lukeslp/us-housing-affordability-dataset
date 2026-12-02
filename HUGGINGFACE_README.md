---
license: cc-by-4.0
task_categories:
  - feature-extraction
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
---

# US Housing Affordability Crisis by County

A snapshot of 2022 Census ACS housing affordability metrics for 3,222 US counties, county equivalents, and Puerto Rico municipios. I combine rent burden, income, and tenure estimates with calculated affordability and minimum wage comparisons in one CSV.

## Dataset Structure

`housing_crisis_merged.csv` contains 3,222 records and 16 columns, keyed by unique five-digit `fips` strings. Coverage includes Puerto Rico's 78 municipios. Fields cover renter counts, rent burden percentages, median gross rent, median household income, occupied housing tenure, and derived affordability and wage comparisons.

See `demo_notebook.ipynb` for exploration examples and [the repository README](https://github.com/lukeslp/us-housing-affordability-dataset#data-sources) for source tables, field definitions, and provenance limits.

## Usage

```python
import pandas as pd

# Run from the repository directory; preserve leading zeros in county FIPS codes
df = pd.read_csv('housing_crisis_merged.csv', dtype={'fips': str})
print(f"Loaded {len(df):,} county records")

# Counties where at least half of renters are reported as severely burdened
severe = df[df['pct_rent_burdened_50plus'] >= 50]
print(severe[['fips', 'county_name', 'pct_rent_burdened_50plus']])
```

The example needs pandas. The notebook also uses matplotlib and seaborn with a Python 3 kernel.

## Interpretation and limits

`total_housing_units` counts occupied units from B25003, equal to `owner_occupied + renter_occupied` in every row; it excludes vacant housing. `total_renters` equals `renter_occupied` and counts households rather than individual people.

`rent_to_income_ratio` is annualized median gross rent divided by median income for all households, multiplied by 100. It is distinct from renter household burden in B25070. The `affordability_category` labels use the ratio of medians, not the burden percentages.

The original ACS product identifier, estimate variable IDs, extraction procedure, and B25070 burden denominators are not recorded. The merged file cannot establish whether the burden denominator excludes households with burden not computed. This snapshot has no time series or geographic coordinates. Minimum wage comparisons use a fixed $7.25 hourly wage, rounded to whole hours, and a 40-hour week; they do not reflect state or local wage differences.

## Citation

```bibtex
@dataset{us_housing_affordability_crisis_2026,
  title = {US Housing Affordability Crisis by County},
  author = {Steuber, Luke},
  year = {2026},
  url = {https://huggingface.co/datasets/lukeslp/us-housing-affordability-crisis}
}
```


## Missing values

The Census Bureau publishes no median gross rent for ten sparsely populated counties, and no median household income for one of them (Loving County, Texas). Those cells are empty, and so are the fields computed from them: `annual_rent`, `rent_to_income_ratio`, `affordability_category`, `hours_at_min_wage_for_rent` and `weeks_at_min_wage_for_rent`. Before November 10, 2026 they held the Census placeholder `-666666666` and values computed from it.

## Distribution

- **GitHub**: [lukeslp/us-housing-affordability-dataset](https://github.com/lukeslp/us-housing-affordability-dataset)
- **Kaggle**: [lucassteuber/us-housing-affordability-crisis](https://www.kaggle.com/datasets/lucassteuber/us-housing-affordability-crisis)

## License

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) for the compiled dataset. The source Census data is public domain; the derived fields are mine. See [LICENSE.md](https://github.com/lukeslp/us-housing-affordability-dataset/blob/main/LICENSE.md) for the notice and citation.
