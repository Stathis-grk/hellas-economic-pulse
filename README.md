# Hellas-Economic-Pulse

Interactive dashboard tracking the pulse of the Greek economy with Eurostat data: inflation, GDP, unemployment, retail sales, industrial production and producer prices.

**[Open the live dashboard](https://stathis-grk.github.io/hellas-economic-pulse/)**

Or copy this link: https://stathis-grk.github.io/hellas-economic-pulse/

## The dashboard

The page has one tab per dataset. In every tab you can choose the category, measure and seasonal adjustment, set the time period with sliders, add a second series for comparison and see a ranking snapshot for any date.

| Tab | Eurostat dataset | Frequency | What you can explore |
|---|---|---|---|
| Inflation | `prc_hicp_minr` | Monthly | HICP by COICOP category, annual and monthly rates, index levels |
| GDP | `namq_10_gdp` | Quarterly | GDP and its components (consumption, investment, exports, imports), growth rates, volumes, current prices |
| Unemployment | `une_rt_m` | Monthly | By sex and age group, as a % of the active population or in thousands |
| Retail sales | `sts_trtu_m` | Monthly | Turnover and sales volume by retail sector |
| Industrial production | `sts_inpr_m` | Monthly | Volume index by industrial sector |
| Producer prices | `sts_inpp_m` | Monthly | Producer price index and changes by sector |

# Repository Structure 

## Step 1: Collect the data (Python notebook)

The notebook `data_collection/Greece_Economic_Database.ipynb` does the following:

1. Installs the packages `requests`, `openpyxl` and `eurostat`.
2. Defines the project settings: the country code (`EL` for Greece), the output folder `Greece_Economic_Data/` and the Excel file name.
3. Defines `get_eurostat_data()`, which downloads one dataset with `eurostat.get_data_df()`, filtered to Greece, and returns it as a pandas DataFrame. Errors are caught, so one failing dataset does not stop the others.
4. Defines `save_to_excel()`, which writes a DataFrame to a named sheet. If the workbook already exists, the sheet is replaced, so re-running the notebook updates the data without duplicating anything.
5. Lists the six indicators in a dictionary (sheet name, Eurostat dataset code, source).
6. Runs `download_all_indicators()`, which loops over the dictionary, downloads each dataset, saves it and returns a status report with the number of rows per dataset.

The result is `Greece_Economic_Data/Greece_Economic_Database.xlsx` with six sheets: `Inflation`, `PPI`, `GDP`, `Unemployment`, `Retail_Sales` and `Industrial_Production`.

## Step 2: Build the dashboard

`build/build_dashboard.py` reads the Excel workbook and produces `index.html`:

1. **Read:** loads every sheet of the workbook.
2. **Select:** keeps the dimensions that make sense for the dashboard (for example the main COICOP categories, the main GDP components, and the main industrial sectors) and gives each code a readable English name.
3. **Compress:** for each series, drops empty values at the start and end and rounds the numbers, so the page stays small.

Values are shown as published by Eurostat. Combinations that Eurostat does not publish (for example some seasonal adjustments for some measures) show a "No data for this combination" message in the dashboard.

## Datasets

Inflation (HICP), GDP and components, unemployment, retail sales, industrial production and producer prices for Greece.

## Source

Eurostat, geo = Greece (EL).
