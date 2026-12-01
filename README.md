# Banking Financial Performance Analysis

## Project overview
This Power BI project analyzes banking financial performance analysis using a documented synthetic practice dataset. It is designed to demonstrate data preparation, data modelling, DAX measures, business-focused visuals, and insight communication.

> **Data note:** The included CSV contains generated synthetic practice records for portfolio demonstration. It is not real company, customer, patient, banking, or operational data. Do not present its results as actual business performance.

## Repository structure
- `Dataset/banking_financial_dataset.csv` — source data for Power BI
- `PowerBI/` — save the completed Power BI Desktop report here as `Banking-Financial-Performance-Dashboard.pbix`
- `README.md` — project documentation and build guide

## Dataset
- 48 monthly records covering January 2023 to December 2026
- One row per monthly reporting period (with the relevant business dimensions)
- CSV format; import using **Home → Get data → Text/CSV** in Power BI Desktop
- Date column should be set to the Date data type; numeric fields should be set to whole number or decimal as appropriate

## Suggested report pages and visuals
Deposits vs loans clustered columns; NPA ratio trend line; branch performance bars; product mix donut; interest income vs operating cost waterfall.

## Suggested DAX measures
```DAX
Total Deposits = SUM(Banking[Deposits])
Total Loans = SUM(Banking[Loans])
NPA Ratio = DIVIDE(SUM(Banking[NPA_Amount]),SUM(Banking[Loans]))
Net Interest = SUM(Banking[Interest_Income])-SUM(Banking[Operating_Cost])
```

Replace table names in the measures with the name assigned during import. Create a proper Date table and relate it to the dataset Date column before building time-intelligence measures.

## Build the Power BI report
1. Open Power BI Desktop and import the CSV from `Dataset/`.
2. Set correct data types and check for blanks, duplicates, and invalid values.
3. Create a Date table and establish the relationship to the dataset.
4. Add the suggested measures and build the report pages using the chart plan above.
5. Apply an industry-appropriate theme and add slicers for Date and relevant business dimensions.
6. Validate totals against the source CSV.
7. Save the report as `PowerBI/Banking-Financial-Performance-Dashboard.pbix` and upload it to this repository.

## Tools
Power BI Desktop · Power Query · DAX · CSV

## Portfolio note
This repository currently provides the dataset and implementation guide. The `.pbix` report is **not included yet** until it has been created and saved from Power BI Desktop.