# Data Quality Log

## File inspected
HIES 2024–25 dataset: 184,564 respondent records. A reduced research dataset was saved with the selected variables (Region, weight, s1bq14, s1bq151–s1bq1512, s1bq16), renamed to readable labels.

## Checks and results
| Check | Method / rule | Result | Decision |
|---|---|---|---|
| Row count | Inspect shape | 184,564 rows | Recorded |
| Data types | Inspect with `dtypes` | Codes and income stored as numeric | Accepted; Q14 and Region treated as categories |
| Unique values | `unique()` for every column | Q14 values within codes 1–5; Region within 1–2 | Accepted |
| Missing values: Q14 | Count nulls | 50,096 missing (27.14%) | Kept as a separate "Missing" category; not imputed |
| Missing values by area: Q14 | Missing % by Region | Rural 28.80%, Urban 24.12% | Recorded; rural–urban comparisons flagged for caution |
| Missing values: Q16 | Count nulls | 181,739 missing (about 98.5%); 2,825 recorded | Income analysis limited to recorded values; not imputed |
| Q15 recoding | Convert each activity to 0/1 and sum per respondent | 2,823 respondents have at least one activity, matching the Q14 participants | Accepted |
| Skip-pattern consistency | Compare Q14 with Q16 | 2 respondents who answered "does not use" have a recorded income of 0 | Kept; noted for checking against the questionnaire |
| Plausible ranges: income | Inspect min, max and percentiles | Some positive values as low as 4; maximum 6,000,000 (two respondents, both rural) | Kept in main analysis; median used for comparison; sensitivity check without the two maximum values |
| Units | Confirm meaning of Q16 | Currency, period and gross/net not verified | Recorded as an open issue |
| Survey weights | Check `weight` column | Present | Loaded but not applied; results are unweighted |
| Duplicate records | Check duplicate rows / IDs | [Add result from notebook] | [Add decision] |

## Cleaning decisions
- Selected only the research variables and renamed them to readable labels.
- Recoded the twelve Q15 activities as 0/1 indicators and created an activity count.
- No records were removed and no values were imputed. Missing responses were reported as their own category.
- Extreme and very low income values were kept, because there is no evidence yet that they are errors.

## Remaining concerns
- Missing values may come from questionnaire skip patterns rather than random non-response; this must be verified.
- The Q16 unit and reference period are unverified, so income amounts should not be read as monthly or annual figures.
- Results are unweighted and describe the sample only, not Pakistan's population.
