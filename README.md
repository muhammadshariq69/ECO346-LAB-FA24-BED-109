# ECO346 Lab Exam: FA24-BED-109 (Section B)

N = 109: focus country Lebanon (LBN), focus district Kharan. World change **W1**, district change **D1**.

## Files
- `code/W1_2018_vs_2023.ipynb`, `code/D1_domestic_remittances.ipynb`
- `figures/W1_remittances_2018_vs_2023.svg`, `figures/D1_foreign_vs_domestic.svg`

Run either notebook from inside `code/`; data are read from the course repository.

## W1: 2018 beside 2023
- Map units with a 2018 value: **148**
- Lebanon, 2018: **12.62%** of GDP (2023: 25.07%)

I was right that the broad pattern would barely change: across units with both years, the correlation is 0.92 and the median absolute change 0.40 points. But Lebanon is an exception, rising from 12.62% to 25.07%. Because remittances are measured as a share of GDP, its post-2019 economic collapse probably raised the ratio by shrinking the denominator. The maps are comparable because both use one palette and identical colour limits (0.00 to 37.84); separate scales would give one colour two meanings.

## D1: domestic remittances
- Fisher-Jenks breaks (%): **0.00, 4.27, 12.28, 25.04, 40.44, 65.09**
- Districts with a share of exactly zero: **27**
- Kharan: **3.63%**, class **1**

I was right that domestic remittances are more widespread: zero districts fall from 43 to 27 and the median share rises from 1.90% to 4.12%. I was wrong to expect a less concentrated pattern: the maximum is 65.09% (Shangla) against 37.68% for foreign. Fisher-Jenks fits breaks to each variable’s distribution, so one colour means different shares on the two maps. Kharan stays in class 1 although its share rose from 0.00% to 3.63%.
