# Analysis Plan

## Questions
1. How many respondents report earning through digital platforms, and in what capacity (main job, part-time, or occasional)?
2. Which digital activities do participants report, and how many activities does a typical participant report?
3. How much digital income is reported, how is it distributed, and how does it vary by participation type?
4. How do participation, activities and income differ between rural and urban areas?

## Planned steps
1. Load the HIES 2024–25 file with pandas and inspect its shape, columns and data types.
2. Select the research variables, rename them, and save a reduced research dataset.
3. Check missing values, unique values, and plausible ranges for every column; record results in the data-quality log.
4. **Part 1 – Participation (Q14):** count and percentage of each response, including missing; cross-tabulate by area type using recorded responses as the base.
5. **Part 2 – Activities (Q15):** recode activities to 0/1, count respondents per activity using the 2,823 participants as the base, count activities per participant, and compare rural vs urban shares.
6. **Part 3 – Income (Q16):** split recorded values into zero and positive; for positive income calculate mean, median, minimum, maximum and the 90th, 95th and 99th percentiles; summarize by participation category and by area type.
7. Run a simple sensitivity check on the rural mean with and without the two largest values.
8. Make labeled charts for each part (Figures 1–7) with matplotlib.
9. Explain what the tables and charts show and state what they cannot establish.

## Interpretation rules
- Describe results as unweighted sample results every time they are presented.
- State the percentage base each time (full sample, recorded responses, or participants).
- Do not claim that area type or participation type causes higher or lower income.
- Do not label income as monthly or annual until the Q16 unit and period are verified.
- Prefer the median over the mean when comparing income, because the distribution is strongly skewed.
- Do not link activities to income; the two parts were analysed separately.
- Do not generalize to Pakistan's population without applying the survey weights.
- If a result appears surprising (for example, the low positive-income rate for main-job participants), check the underlying rows and the questionnaire before interpreting it.
