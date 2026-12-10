# Savewell Dashboard Project

A one page Excel dashboard that shows how a Savings platform performed from April to August 2026.

## The problem

The business manager wanted to know:

- The Total Amount contributed
- The Total Number of contributions
- The Average Amount contributed

## The data

- Course dataset (fictional training data)
- Number of rows: 200 contributions
- Columns used: Contribution_ID, Date, State, Saving_Plan, Channel, Member_Type, Duration_Months, Amount_NGN
- Time period: April to August 2026

## What I did

1. Cleaned the data and refreshed all PivotTables and PivotCharts,
2. Built KPI cards: Total Amount contributed, Total Number of Contributions, Average Amount Contributed,
3. Made four charts: Total Amount by State, Total Contribution by Saving Plan, Total Contribution by Month, Total Amount per Saving Plan,
4. Added State and Member_Type slicers connected to each chart.

## Dashboard

![Dashboard](dashboard.png)

## Key findings

- **Cities** Ogun State has the most amount of contribution savings (N3,852,000,28.44% of contributions) while Osun State (N1,380,000, 10.19% of contributions) has the least.
- **Savings_Plan:** Flexi Save has the most number of contributions (76) but least amount (8.49% of total contributions). Fixed Deposit has the least number of contributions (29) but most amount (65.34% of total contributions). 
- **Member_Type:** New members (92) accounted for 36.47% (N4,939,000) of total contributions while Returning members (108) accounted for 63.53% (N8,606,000) of total contributions.

## Recommendations

1. Because Ogun state has the most amount of contribution savings, I recommend that the measures taken in Ogun State can be tested in Osun State so that the weakest state can grow.
2. Because most number and amount of contributions is by Mobile Apps and least is by USSD., I recommend to find out why people prefer Bank Transfer to USSD and correct any deficits, so that more people can save more via USSD.

## Limits

- Only 200 records within 5 months, patterns may change with more data.
- This is a fictional training data.
- Type of savings,interest rate and target amount are not in the data

## Files

- [Excel workbook](savewell.xlsx)
- [Dashboard PDF](dashboard.pdf)
