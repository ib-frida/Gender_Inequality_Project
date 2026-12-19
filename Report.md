# What moved gender inequality in Latin America and the Caribbean, 2000 to 2025?

Frida Ibarra, December 2026

## Summary

- **The Gender Inequality Index fell in all 24 countries with complete data.** The average went from 0.476 in 2000 to 0.335 in 2025, where 0 means equality.
- **Chile, Costa Rica and Uruguay improved most** in relative terms. Chile's index fell 86%. **Venezuela barely moved**: 3%.
- **More women in parliament and fewer teen births account for 70% of the average fall.** Education accounts for 2%, labour force participation for 9%.
- **Mexico's progress leans on parliament**, which accounts for half of its fall. Its teen birth rate (58 per 1,000) and labour force gap (30 points) are both worse than the average.
- **A lower index does not mean equality in daily life.** It does not measure violence, unpaid care or pay.

## The index

| Dimension | Indicator |
|---|---|
| Reproductive health | Maternal mortality; births to women aged 15 to 19 |
| Empowerment | Seats in parliament; population with at least some secondary education, by sex |
| Labour market | Labour force participation, by sex |

## Where did it fall most?

![Index in 2000 and 2025 by country](figures/change_by_country.png)

| Largest falls | 2000 | 2025 | Change | | Smallest falls | 2000 | 2025 | Change |
|---|---|---|---|---|---|---|---|---|
| Chile | 0.429 | 0.062 | -86% | | Venezuela | 0.497 | 0.482 | -3% |
| Costa Rica | 0.439 | 0.210 | -52% | | Bahamas | 0.346 | 0.316 | -9% |
| Uruguay | 0.370 | 0.190 | -49% | | Jamaica | 0.438 | 0.376 | -14% |

Since 2015, the average has fallen by a further 0.057. Trinidad and Tobago is the only country that did not improve in that period.

## What drove the fall?

![Contribution of each part](figures/what_drove_the_fall.png)

- **Parliament (37%) and teen births (33%)** did most of the work on average.
- **Teen births are the largest part of Chile's fall**, about half of it. They dropped from 61 to 5 per 1,000.
- **Education hardly matters here** because women and men already had similar levels in 2000.
- **Labour force participation moved slowly.** The average gap between men and women went from 30 to 20 points.
- **Venezuela** gained from more women in parliament, but higher maternal mortality cancelled most of it.

## Mexico

![Mexico against the average](figures/mexico_vs_average.png)

| Indicator | 2000 | 2025 | 24-country average, 2025 |
|---|---|---|---|
| Women in parliament, % | 15.9 | 50.2 | 33.1 |
| Teen births per 1,000 | 72.3 | 58.4 | 48.0 |
| Labour force gap, points | 42.8 | 29.6 | 20.4 |
| Maternal mortality per 100,000 | 56.4 | 42.1 | 66.5 |

Mexico's index is 0.329, close to the average. Parity in parliament hides two slower areas:

- **Teen births.** Mexico was below the average in 2000 and is now above it, with the 7th highest rate of 24.
- **Work.** The gap has narrowed by 13 points but is still the 5th widest of 24.

As a sensitivity check, with Uruguay's teen birth rate Mexico's index would be 0.260. With equal labour force participation it would be 0.296. These are arithmetic, not forecasts.

## What this suggests for programmes in Mexico

1. **Track teen births and women's work separately from the index.** Parity in parliament can make the overall number look better than these two areas are.
2. **Give teen pregnancy prevention priority in monitoring.** It is where Mexico has lost ground against its neighbours, and where the index has most room to move.
3. **Use state-level data next.** National averages can hide large gaps between states. This analysis cannot show them.
4. **Add what the index leaves out**: violence, unpaid care and pay gaps.

## Method

- **Data:** UNDP, Human Development Report 2026, composite indices time series.
- **Sample:** 24 of 33 countries, those with an index value in every year from 2000 to 2025. Averages are unweighted, so small countries count as much as Brazil.
- **Check:** I rebuilt the index from its parts. The largest difference from UNDP's values is 0.0005 across 624 country-years.
- **Decomposition:** Shapley method, which averages over every order in which the five parts could change.

## Limits

- **Not causal.** The decomposition shows which parts moved the number, not which policies worked.
- **Depends on the formula.** A different index would give different shares.
- **Some 2025 values are older.** Maternal mortality repeats the 2023 value in every country, and several other series carry earlier values forward.
- **Maternal mortality is modelled** in many countries, and it spiked in 2020 and 2021.
- **Seats are not power.** The index counts women in parliament, not their influence or how free elections are.
- **Nine countries are left out** for missing data: Antigua and Barbuda, Cuba, Dominica, Grenada, Guyana, Haiti, Saint Kitts and Nevis, Saint Vincent and the Grenadines, and Suriname. Haiti had the highest index in the region in 2025 (0.610), so the average here looks better than the full region.
