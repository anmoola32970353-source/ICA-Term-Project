# Data Source and Data Dictionary

## Dataset provenance
- **File:** [Add the HIES 2024–25 file name used in the notebook] and the reduced research dataset saved from it
- **Creator:** Pakistan Bureau of Statistics (PBS), Household Integrated Economic Survey (HIES) 2024–25
- **Collection period:** HIES 2024–25 survey round
- **Source URL:** [Add the exact PBS download link used]
- **License/permission:** Official survey microdata used for academic coursework under the provider's terms of use [verify terms on the PBS website]
- **Size:** 184,564 respondent records
- **Important:** Our analysis is unweighted, so results describe the survey sample and are not population estimates for Pakistan.

## Data dictionary
| Field (renamed) | Original code | Meaning | Type | Unit / allowed values |
|---|---|---|---|---|
| `Area_Type` | `Region` | Area where the respondent lives | Integer (categorical) | 1 = Rural, 2 = Urban |
| `weight` | `weight` | Survey sampling weight | Numeric | Loaded but not applied in this analysis |
| `Digital_Platform_Usage` | `s1bq14` (Q14) | Whether the respondent earns through digital platforms, and in what capacity | Integer (categorical) | 1 = Yes, main job/business; 2 = Yes, part-time job/business; 3 = Yes, occasional earning; 4 = Does not know about digital platforms; 5 = Does not use digital platforms |
| Q15 activity indicators | `s1bq151`–`s1bq1512` (Q15) | Twelve multiple-response indicators for the digital activity used | Recoded to 0/1 | 0 = not selected, 1 = selected. Activities: TikTok; YouTube/Vlogging; online transport services; online marketing/product sales; freelancing/software development; online teaching; online property services; homemade food selling; online counselling; delivery/cleaning services; online job/marriage services; other digital activities |
| `Num_Activities` (derived) | from Q15 | Number of activities selected by each respondent | Integer | Count (0–12) |
| `Digital_Income` | `s1bq16` (Q16) | Reported income from digital platforms | Numeric | Amount; currency, reference period (monthly/annual) and gross/net not yet verified |

## Derived definitions
- **Participant:** a respondent who answered 1, 2 or 3 on Q14 (n = 2,823). This is the same group with at least one recorded Q15 activity.
- **Positive income:** a recorded Q16 value greater than zero (n = 284).

## Data handling
The variables used contain no names, addresses or other direct identifiers. The microdata stayed on team members' computers and in the notebook; no raw records were entered into AI tools. Use of the data was limited to descriptive analysis for this course.
