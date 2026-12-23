# Gender inequality in Latin America and the Caribbean, 2000 to 2025

I rebuilt UNDP's Gender Inequality Index for 24 countries to measure where it fell most and which of its five parts drove the fall, with a closer look at Mexico.

## Main findings

- The index fell in all 24 countries. The average went from 0.476 to 0.335, where 0 means equality.
- Chile improved most (-86%). Venezuela barely moved (-3%).
- Seats in parliament and teen births account for 70% of the average fall.
- Mexico reached parity in parliament, but its teen birth rate and labour force gap are still worse than the average.

Full findings, programme suggestions and limits are in [Report.md](Report.md).

![Contribution of each part to the fall](figures/what_drove_the_fall.png)

## Method in short

1. One fixed group of countries with complete data, so the sample does not change over time.
2. The index is rebuilt from its five parts and matches UNDP's values within 0.0005.
3. A Shapley decomposition splits the change between the parts. It is descriptive and does not show causes.

## Files

| File | Content |
|---|---|
| `gender-inequality-project.ipynb` | Full analysis |
| `Report.md` | Findings, programme suggestions and limits |
| `data/HDR26_Composite_indices_complete_time_series.csv` | UNDP source file, unchanged |
| `data/gii_lac_tidy.csv` | Clean data for the region: one row per country and year |
| `figures/` | Charts |

## Run it

```
pip install -r requirements.txt
jupyter notebook gender-inequality-project.ipynb
```

## About this version

This project began in 2024 as my final project for the Bedu data science bootcamp. I rebuilt it in December 2026. The first version dropped every country with a missing value, which left 89 of 195 countries and only 3 from Europe, so its averages were not representative.

## Licence

Code: MIT, see [LICENSE](LICENSE). It does not cover the UNDP data.

## Data credit

UNDP, [Human Development Report 2026 data](https://hdr.undp.org/data-center/documentation-and-downloads), licensed under [CC BY 3.0 IGO](https://creativecommons.org/licenses/by/3.0/igo/). Changes: filtered to Latin America and the Caribbean and reshaped. UNDP does not endorse this analysis.
