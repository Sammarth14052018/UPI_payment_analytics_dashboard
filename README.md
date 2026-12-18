# UPI payment performance and technical declines

Sammarth · Tableau Public · March to August 2025

I used NPCI’s monthly reports to answer two questions. Did technical declines increase simply because banks handled more UPI transactions? Which banks should an operations team review first?

[Read the Word report](05_Final_report/UPI_Performance_Report.docx) · [Open the Tableau workbook](02_Tableu_Workbook/UPI_Transaction_Performance_Analysis.twb) · [Review the calculations](04_documentation/Tableau_calculations.md)

![Technical declines fell to 44.80 million in May and rose to 112.82 million in August. Bank of India led the August ranking.](03_dashboard_screenshots/Technical_declines.png)

## What I found

From May to August, transaction attempts rose 7.4% while estimated technical declines increased 151.8%. At May’s rate, August traffic would have produced about 48 million technical declines. The reported rates imply nearly 113 million.

Bank of India stood out. It handled about 605 million attempts in August, almost the same as in July. Its technical decline rate rose from 2.44% to 4.32%. I would ask for its daily response codes and incident history first.

State Bank of India illustrates why the dashboard shows both counts and rates. Its August rate of 0.42% was below the sample’s weighted rate of 0.543%, yet it ranked second by number of technical declines.

## How to explore the dashboard

1. Open the workbook and select **UPI Performance Dashboard**. The local copy was saved with March selected. Choose **August 2025** to reproduce the report’s bank comparison.
2. Check the four cards. August shows 20,775 million attempts, 92.49% approval, 0.54% technical declines and 1,561.06 million total declines. The last figure includes business declines.
3. Use the heatmap to compare months. In June, total failures fell even as technical declines rose. March is blank because the data starts in March.
4. Set the Pareto threshold to **60%**. The first five banks account for 60.55% of August technical declines. The bank that crosses the threshold is included.
5. Compare those banks in the scatter plot. The horizontal line marks the weighted technical rate. The vertical line marks median bank volume. Larger circles represent more technical declines.

## What I built in Tableau

I combined six Excel files using a wildcard union, derived the reporting month from each filename and checked the bank and month combinations for duplicates. I calculated weighted rates and estimated transaction counts, then built a monthly heatmap, a bank ranking, a Pareto chart and a scatter plot. One month selector updates the four KPI cards and three bank views. The heatmap keeps the full history.

## Project files

| Folder | Contents |
|---|---|
| [01_Raw_data/Remitter](01_Raw_data/Remitter/) | Six NPCI monthly remitter files, 50 records each |
| [02_Tableu_Workbook](02_Tableu_Workbook/) | Saved Tableau workbook with 14 worksheets and one dashboard |
| [03_dashboard_screenshots](03_dashboard_screenshots/) | Two cropped previews stored by Tableau and a separate summary chart prepared from the source figures |
| [04_documentation](04_documentation/) | [Build notes](04_documentation/Workbook_notes.md), formula reference and [300 supporting records](04_documentation/Bank_month_checks.csv) |
| [05_Final_report](05_Final_report/) | Editable Word report with the monthly comparison and August bank analysis |

## Scope and access

The reports cover the top 50 remitter banks each month. The set changed in August. Counts are estimates based on rounded bank rates and represent transaction attempts. These reports cannot identify individual outages or unique users.

The saved workbook is a .twb file. It references a local Excel folder and a temporary extract. If Tableau asks for a connection, follow the [reconnection steps](04_documentation/Workbook_notes.md#opening-the-workbook-on-another-computer). The published dashboard address is absent from the local file.
