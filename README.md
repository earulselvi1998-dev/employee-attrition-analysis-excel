# Employee Attrition Analysis Using Excel

## Project overview

This project examines which employee groups account for the most departures and which have the highest observed attrition shares. The goal is to help HR prioritize where to investigate and test retention initiatives.

## Workbook

Open [Employee_Attrition_Analysis.xlsx](Employee_Attrition_Analysis.xlsx) in Microsoft Excel. Start on **Dashboard** and choose **All**, **HR**, **R&D**, or **Sales** from the department dropdown.

| Sheet | Contents |
| --- | --- |
| Dashboard | Employee counts, leavers, current employees, attrition share, and comparison charts |
| Analysis | Employee counts, exit counts, and attrition shares by role, department, demographics, tenure, satisfaction, performance, overtime, and income band |
| Role Heatmap | Attrition shares and employee counts by job role and department |
| Data Preparation | Source, cleaning choices, metric definitions, and limitations |
| Clean Data | Employee records and calculated age groups, tenure groups, and exit flags |

## Method

- Used the unique Staff ID as the record key because Employee Number contains repeated values and one blank.
- Standardized age bands using numeric age and created tenure groups from years at the company.
- Set the exit flag to 1 for records marked `Attrition = Yes` and 0 for records marked `No`.
- Calculated attrition share as recorded leavers divided by all records in the selected group. Excel's `COUNTIF`, `COUNTIFS`, `SUMIF`, and `SUMIFS` support the dashboard filter.

## Key findings

| Group | Recorded leavers / records | Attrition share |
| --- | ---: | ---: |
| Overall | 473 / 2,925 | 16.2% |
| Sales Representatives | 68 / 168 | 40.5% |
| Employees with 0–1 years of tenure | 149 / 427 | 34.9% |
| Employees with overtime | 253 / 827 | 30.6% |
| Employees without overtime | 220 / 2,098 | 10.5% |

Sales had the highest department-level share at 20.7%. R&D recorded the most departures, with 264, including 122 Laboratory Technicians.

## HR recommendations

1. Pilot 30-, 60-, and 90-day manager check-ins for new hires in high-attrition roles, beginning with Sales Representatives.
2. Review overtime, shift coverage, and workload in teams with high departure counts. Use stay and exit interviews to test possible explanations.
3. Collect hire and exit dates, separation types, and period headcounts to track 90-day retention and quarterly voluntary attrition.

## Data limitations

The workbook uses the employee dataset supplied for the course. The results are descriptive, and the source lacks dates and separation details needed for time trends or a voluntary versus involuntary split. Some employee profiles repeat under different Staff IDs and should be verified before the results are used for operational decisions.
