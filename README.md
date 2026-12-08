# Restaurant Tips & Revenue Analysis

Notebook: [`restaurant_tips_analysis.ipynb`](restaurant_tips_analysis.ipynb) (executed, outputs and charts retained).

**Business question:** which days and meal periods generate more sales, and how do customers tip?
**Revenue** = sum of recorded `total_bill` (not profit; tips are not included in the bill).

## Data source
seaborn `tips` dataset, loaded with `sns.load_dataset('tips')`. The notebook falls back to
https://raw.githubusercontent.com/mwaskom/seaborn-data/master/tips.csv if loading fails (the fallback was not triggered in my run).

## Dependencies and how to run
Python 3.10+, packages in `requirements.txt` (pandas, matplotlib, seaborn, jupyter). Internet access is needed to fetch the dataset.
```
pip install -r requirements.txt
jupyter notebook restaurant_tips_analysis.ipynb   # then Run All
```
Also runs in Colab (upload the notebook, Run all).

## Cleaning decisions (actual results)
| Item | Count |
|---|---|
| Raw rows | 244 |
| Missing values (any column) | 0 |
| Rows dropped for missing total_bill/tip/day/time | 0 |
| Non-positive bills excluded | 0 |
| Exact duplicate rows | 1 (rows 198 and 202: 13.00 bill, 2.00 tip, Female, smoker, Thur, Lunch, size 2) |
| Rows analysed | 244 |

**Duplicates kept.** The data has no bill ID or timestamp, so identical rows can be different parties with the same values. Removing it would reduce revenue without evidence of an error.

## Results
- Total bill sum: **4,827.77**
- Mean tip % (mean of per-row tip / total_bill * 100): **16.08%**

| Day | Revenue | Bills |
|---|---|---|
| Thur | 1,096.33 | 62 |
| Fri | 325.88 | 19 |
| Sat | 1,778.40 | 87 |
| Sun | 1,627.16 | 76 |

| Meal | Revenue | Bills |
|---|---|---|
| Lunch | 1,167.47 | 68 |
| Dinner | 3,660.30 | 176 |

## Findings
1. Mean tip is 16.08% of the bill across 244 bills.
2. Saturday (1,778.40, 36.84%) and Sunday (1,627.16, 33.70%) together make 70.54% of revenue; Friday is lowest at 325.88 (6.75%) from only 19 bills.
3. Dinner (3,660.30, 75.82%) earns about three times Lunch (1,167.47, 24.18%). Day and meal overlap heavily (Sat/Sun are Dinner only; Thur is 61 of 62 bills Lunch), so the two views are not independent.

## Verification performed
- Notebook executed top to bottom with no errors (`jupyter nbconvert --execute`).
- Day totals sum to 4,827.77 and meal totals sum to 4,827.77: difference 0.00 for both (asserted in the notebook, which prints PASS). Bill counts also reconcile to 244.
- Both charts are drawn directly from the grouped tables, with value labels shown; I checked the rendered image against the table values.

## Not done / limitations
- No dashboard, prediction or significance tests (out of scope).
- Data is a small sample; currency is not stated.
- I have not verified the repository in a private browser window; that needs to be done after publishing.
