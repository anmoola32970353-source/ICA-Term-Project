# Project Charter

## Team and project
- **Team ID:** 101444-10
- **Project title:** Digital Platform Participation and Income in Pakistan: A Rural–Urban Analysis (HIES 2024–25)
- **Team members:** Zarar Imad (Team Lead / Coordinator); Areeba Asad (Data Lead); Muhammad Abid (Analysis Lead); Hammad Haider (Documentation & Presentation)
- **Course:** MIS 103 Introduction to Computer Applications — Python Data Analytics
- **Status:** Group research project using Household Integrated Economic Survey (HIES) 2024–25 microdata.

## Problem and research question
Digital platforms such as social media, video, ride-hailing, freelancing and online marketplaces have created new ways to earn a living. It is not clear whether these opportunities reach households across Pakistan evenly, especially across the rural–urban divide. The HIES 2024–25 includes a module on earning through digital platforms, which lets us study this with nationally collected data. Because our analysis is descriptive and unweighted, it describes the survey sample and does not establish population-wide or causal results. Our question is:

> How do digital platform participation and the types of online earning activities relate to income generation in Pakistan, and how do these patterns differ between rural and urban areas?

**Sub-questions**
1. How many people report earning through digital platforms, and in what capacity (main job, part-time, or occasional)?
2. Which digital activities do participants report, and how many activities does a typical participant report?
3. How much digital income is reported, how is it distributed, and how does it vary by participation type?
4. How do participation, activities and income differ between rural and urban areas?

## Objectives
1. Load the HIES 2024–25 dataset (184,564 respondent records) with pandas and select the research variables (Region, weight, Q14, Q15, Q16).
2. Rename variables to readable labels and save a reduced research dataset.
3. Check data types, missing values, unique values, and plausible ranges for every column.
4. Recode the twelve Q15 activities as 0/1 indicators and count activities per respondent.
5. Summarize participation (Q14), activities (Q15) and income (Q16) overall and by area type (rural vs urban).
6. Create clear, labeled charts for each part of the analysis and explain what they show.
7. State limitations and data issues explicitly and avoid generalizing beyond the unweighted sample.

## Scope
**Included:** HIES 2024–25 respondent records; variables for area type, digital platform participation (Q14), digital activities (Q15) and digital income (Q16); descriptive statistics (counts, percentages, cross-tabulations, mean, median, percentiles); rural–urban comparisons; seven visualizations.  
**Excluded:** applying survey weights, statistical significance tests, regression or causal models, forecasting, province-level analysis, and claims about Pakistan's whole population.

## Deliverables
- Reproducible Jupyter Notebook (pandas, NumPy, matplotlib)
- Reduced research dataset
- Filled project documentation
- Source/data notes and data-quality log
- Final group research report with figures
- Short presentation

## Team responsibilities
| Role | Responsibility | Owner |
|---|---|---|
| Team Lead / Coordinator | Organizes meetings, tracks tasks, sets direction, checks final submission | Zarar Imad |
| Data Lead | Loads HIES data, selects and renames variables, records cleaning and recoding decisions, maintains data-quality log | Areeba Asad |
| Analysis Lead | Produces participation, activity and income summaries, rural–urban comparisons, and charts | Muhammad Abid |
| Documentation & Presentation | Maintains logs and source notes, writes the report, prepares slides | Hammad Haider |

All members review the final claims, figures and code.

## Milestones
| Week | Milestone | Completion evidence |
|---|---|---|
| 1 | Question, sub-questions, scope, and data plan | Charter approved by team |
| 2 | Data loaded, variables selected and checked | Reduced dataset saved; data-quality log completed |
| 3 | Part 1 and Part 2: participation (Q14) and activities (Q15) | Frequency and rural–urban tables; Figures 1–4 |
| 4 | Part 3: digital income (Q16) | Income summary and category tables; Figures 5–7 |
| 5 | Discussion, limitations and data issues | Peer-reviewed report draft |
| 6 | Final report and presentation | Submitted files and Q&A |

## Success criteria
- All displayed values can be traced to the HIES 2024–25 file and the notebook analysis.
- Charts have titles, units (or a note where units are unverified), and readable labels.
- Percentage bases are stated clearly (full sample, recorded responses, or 2,823 participants).
- Findings distinguish observations from interpretations.
- Limitations are explicit: unweighted data, no significance testing, missing values, unverified income unit/period, and unlinked activity and income data. No population-wide or causal claims are made.
- Each team member can explain at least one part of the work.
