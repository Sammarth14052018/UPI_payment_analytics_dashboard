# Workbook notes

## Opening the workbook on another computer

Extract the project ZIP first. Keep all six spreadsheets in the same Remitter folder. Open the .twb in Tableau. If a connection prompt appears, choose Edit Connection and locate [Remitter_2025-03.xlsx](../01_Raw_data/Remitter/Remitter_2025-03.xlsx). If the temporary extract is missing, reconnect to the Excel source and rebuild the extract. Check the union before refreshing. The saved workbook contains the view definitions and refers to the original local file paths.

## From the monthly files to one table

The six source files are named Remitter_2025-03.xlsx through Remitter_2025-08.xlsx. The workbook uses the wildcard Remitter_2025-0*.xlsx. This pattern covers the six files here. Review it before adding October or later months.

Each file begins with a report title and a header row. The next 50 records contain the bank observations. The August sheet is named Sheet20 and the earlier sheets are named Sheet1. Check that all six months appear after the union. Exclude report headings, empty rows and extra title columns. Derive Report Month by extracting YYYY-MM from Path and appending the first day of the month.

| Source field | Use |
|---|---|
| Bank Name | Remitter bank as reported by NPCI |
| Transaction Volume (Mn) | UPI attempts in millions |
| Approval Rate Raw | Percentage approved |
| Business decline Raw | Percentage classified as business declines |
| Technical decline Raw | Percentage classified as technical declines |
| Path | Monthly source filename |

The earlier Excel files store percentages as fractions. August uses text percentages. Inspect the imported representation before converting. A displayed 4.32% must have a numeric value of 0.0432. The saved Tableau expressions strip the percent sign and divide percentage text by 100.

## Validation and worksheets

| Worksheets | Check |
|---|---|
| Data_Validation, Month_Validation | Six months, 50 rows each, 300 observations |
| data_quality_Check | No missing core rates. Rates fall between zero and one. Their sums differ from 100% by at most 0.01 percentage point. |
| duplicate_check | Exactly one row per bank and month using a FIXED calculation |
| KPI_Validation | Reconcile estimated approvals and declines with volume, allowing for rounding |
| MoM_Analysis, MoM_Heatmap | Compute changes in date order. Approval changes use percentage points. Other changes use relative percentages. |
| Bank_Technical_Failures, Pareto_Analysis | Rank by estimated technical decline count and compute running contribution |
| Bank_Quadrant_Analysis | Compare each bank with that month’s volume median and weighted technical rate |
| KPI_Total_Transactions, KPI_Approval_rate, KPI_Technical_Decline, KPI_Failed_Transactions | Display the selected month’s totals and weighted rates |

There are 51 distinct bank names. Standard Chartered Bank appears through July. North East Small Finance Bank Ltd appears in August. A missing bank in a top 50 list does not establish zero transactions.

## Measures and interpretation

For each bank, multiply volume by the reported rate to estimate the corresponding count. Add business and technical declines to obtain total failures. For weighted rates, sum the estimated counts first and divide by total volume. This gives large and small banks weights proportional to their traffic.

The technical decline rate uses all attempts as its denominator. Technical failure contribution uses all declined attempts. Technical failure share uses technical declines across the banks in the view. These three percentages answer different questions.

In August, the median was 109.74 million attempts and the weighted technical rate was 0.543%. Banks at or above the median with rates above the benchmark fall into Critical Priority. Lower-volume banks above the benchmark fall into Reliability Concern. At or below the benchmark, the two groups are Strong Performer and Lower Priority respectively. These labels are project definitions. A bank’s classification does not establish fault.

## Filter setup and testing

Use one Month and Year filter on Report Month. Apply it to the four cards, bank ranking, Pareto chart and quadrant chart. Keep the month filter in context for the FIXED benchmarks. Leave MoM_Heatmap outside that filter so it can compare adjacent months.

During testing, the bank ranking went blank with two different month filters on the worksheet. Removing the older MONTH(Report Month) filter and keeping the shared MY(Report Month) filter restored the chart.

| Month | Attempts in millions | Approval | Weighted technical rate | Estimated technical declines in millions |
|---|---:|---:|---:|---:|
| March | 19,324.05 | 91.18% | 0.437% | 84.50 |
| May | 19,338.55 | 92.90% | 0.232% | 44.80 |
| August | 20,775.37 | 92.49% | 0.543% | 112.82 |

## Reproducing the report

The [supporting CSV](Bank_month_checks.csv) was prepared independently from the six source files for verification. The workbook uses the original Excel files. The CSV contains one row per bank and month. Columns ending in Mn are millions. Percentage fields use percentage units, so 4.32 means 4.32%. Sum the count columns within each month. Avoid summing the repeated benchmark, median or cumulative percentages.

- August at May’s rate equals 20,775.367557 × (44.7991 ÷ 19,338.55), or about 48.13 million. This comparison holds the aggregate rate constant. It cannot separate changes in traffic mix from changes in individual bank rates.
- Bank of India’s share of the July to August increase equals (26.1401 − 14.7910) ÷ (112.8176 − 87.3398), or 44.55% after rounding.
- The first five August banks contributed 68.32 million technical declines out of 112.82 million. Use unrounded counts for the cumulative percentage.

The two workbook previews are cropped 384 × 384 images saved by Tableau. They can show different months. The separate summary chart uses the underlying figures. It is not a screenshot of the published dashboard.
