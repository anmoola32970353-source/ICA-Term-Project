# Final Report: Digital Platform Participation and Income in Pakistan: A Rural–Urban Analysis (HIES 2024–25)

**Team:** 101444-10  
**Course:** MIS 103 Introduction to Computer Applications  
**Dataset:** Household Integrated Economic Survey (HIES) 2024–25 microdata, 184,564 respondents  
**Status:** Descriptive, unweighted analysis; results describe the sample, not Pakistan's population.

## Executive summary
Reported earning through digital platforms is rare: 2,823 respondents (1.53% of the sample) say they earn this way. Urban respondents participate at about twice the rural rate. Almost all reported activity is on TikTok and YouTube/Vlogging. Most participants report no digital income: of 2,825 recorded income values, 2,541 (89.95%) are zero. Urban respondents are more likely to report positive income (12.69% vs 6.88%) and have a higher median (120,000 vs 80,000). The higher rural mean comes from a few very large values. Main-job participants earn the most, part-time participants are the most likely to earn, and occasional earners earn the least.

## Research question
How do digital platform participation and the types of online earning activities relate to income generation in Pakistan, and how do these patterns differ between rural and urban areas?

## Data and method
We used HIES 2024–25 microdata in a Jupyter Notebook with pandas, NumPy and matplotlib. We selected and renamed the research variables (area type, Q14 participation, twelve Q15 activities, Q16 income and the survey weight). We then checked data types, missing values and unique values, and recoded the Q15 activities as 0/1 indicators. Participants were defined as Q14 = 1, 2 or 3. The analysis had three parts (participation, activities, income) and used counts, percentages, cross-tabulations by area, and mean, median and percentile summaries. No inferential tests or models were run.

## Findings
**Participation (Q14)**
- 579 main job (0.31%), 143 part-time (0.08%) and 2,101 occasional (1.14%) participants; 67.72% do not use digital platforms; 27.14% of responses are missing.
- Among recorded responses, combined participation is about 1.52% rural and 3.11% urban. Main-job participation is 0.95% urban vs 0.13% rural.
- Rural respondents were more likely to say they do not know about digital platforms (5.29% vs 4.37%).

**Activities (Q15, base = 2,823 participants)**
- TikTok (88.81%) and YouTube/Vlogging (86.08%) dominate, followed by online transport (7.37%) and online marketing (4.29%).
- 76.27% of participants report exactly two activities.
- Urban participants are more diversified: online transport 10.82% vs 3.20%, freelancing 2.79% vs 0.47%, online teaching 2.53% vs 0.70%.

**Income (Q16)**
- 284 respondents (10.05% of recorded values) report positive income. Positive income has a mean of 280,407, a median of 102,500 and a maximum of 6,000,000.
- By participation category (positive income): main job mean 555,118 / median 300,000 (17.62% earn); part-time 176,949 / 82,500 (68.53% earn); occasional 67,531 / 50,000 (4.00% earn).
- Rural vs urban: positive-income rate 6.88% vs 12.69%; median 80,000 vs 120,000; mean 305,802 vs 269,005. Without the two 6,000,000 rural values, the rural mean falls to about 173,380.

## Interpretation
Being on a platform is not the same as earning from it. More intensive participation (main job or part-time) goes with higher reported income, but the data cannot show which causes which. Activity is concentrated in content platforms, which may mean much of it is low-intensity and not monetised. This is a hypothesis, because activities and income were not linked. Digital earning appears more developed, diversified and rewarding in urban areas. Explanations such as connectivity, devices, education, local demand and awareness are plausible but were not tested.

## Limitations
1. Results are unweighted and describe the sample, not the population.
2. No significance tests or controls for age, sex, education, province or internet access.
3. Activities (Q15) and income (Q16) were not cross-tabulated.
4. Q15 is multiple-response; percentages exceed 100%.
5. 27.14% of Q14 and about 98.5% of Q16 values are missing, and missingness differs by area.
6. The unit, currency and reference period of Q16 are not verified; some values look implausible.
7. Only 284 respondents report positive income, so subgroups are small and sensitive to outliers.

## Conclusion
Digital platform earning in the HIES 2024–25 sample is low, concentrated in content platforms, and mostly unpaid. Urban areas show higher, more diversified and more rewarding participation. Next steps are to verify the Q16 unit and skip patterns, apply survey weights, link activities to income, and test the rural–urban differences statistically.

## Team contribution statement
- Zarar Imad: team leadership, coordination and final review
- Areeba Asad: data loading, variable selection, cleaning and quality log
- Muhammad Abid: descriptive analysis, tables and charts
- Hammad Haider: documentation, report writing and presentation

All members reviewed the final report and can explain the analysis.
