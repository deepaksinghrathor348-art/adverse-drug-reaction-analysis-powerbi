# Adverse Drug Reaction Data Analysis (Power BI)

A four-page Power BI dashboard that screens spontaneous adverse drug reaction reports for possible safety signals.
Internship practice project: Workora, Healthcare & Pharmacy Data Analytics, Task 4.

> All data is made up for practice. Nothing here is evidence about any real medicine.

## Question
Which medicine and reaction pairs are reported more often than expected, and which one should a safety team look at first?

## Data
2,624 reports, January 2025 to October 2026, 20 medicines, one main reaction per report.

## Method
1. **Duplicates:** same age, sex, medicine, dose, reaction, onset days and state, received within 14 days. The first report is kept. 23 removed, 2,601 analysed.
2. **Disproportionality:** PRR, ROR with 95% interval, and chi-squared (Yates) from a 2 x 2 table.
3. **Signal threshold:** at least 3 reports, PRR 2 or more, chi-squared 4 or more.
4. **High risk:** serious share at least twice the overall 8.7%, or a death or life-threatening report.

## Key results
| Measure | Value |
|---|---|
| Serious reports | 226 (8.7%) |
| Pairs with 3+ reports | 181 |
| Pairs passing thresholds (PRR) | 44 |
| Pairs reported with only one medicine | 24 |
| High-risk pairs | 49 |

**Priority for review:** Daprexa (a made-up medicine) and acute pancreatitis. 6 reports, 5 serious, PRR 46.1, ROR 49.6 (95% interval 13.7 to 179.5). This is a signal to review, not proof of cause.

## Dashboard
### Overview
![Overview](screenshots/page1_overview.png)
### Signal Detection
![Signal Detection](screenshots/page2_signal_detection.png)
### Age and Seriousness
![Age and Seriousness](screenshots/page3_age_seriousness.png)

## Limits
- Spontaneous reports cannot prove that a medicine causes a reaction.
- The number of patients taking each medicine is unknown, so no rates can be worked out.
- Under-reporting and uneven reporting can distort the numbers.

## Files
- `dax_measures.dax`: calculated columns, tables and measures
- `ADR_theme.json`: report theme
- `screenshots/`: dashboard pages

**Tools:** Power BI Desktop, DAX, Power Query

**Author:** Deepak Singh Rathor
