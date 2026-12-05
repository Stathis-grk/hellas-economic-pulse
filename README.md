# Hellas-Economic-Pulse

Interactive dashboard tracking the pulse of the Greek economy with Eurostat data: inflation, GDP, unemployment, retail sales, industrial production and producer prices.

**[Open the live dashboard](https://stathis-grk.github.io/hellas-economic-pulse/)**

Or copy this link: https://stathis-grk.github.io/hellas-economic-pulse/

## Datasets

Inflation (HICP), GDP and components, unemployment, retail sales, industrial production and producer prices for Greece.

## Source

Eurostat, geo = Greece (EL).


## What this project does

The project covers the whole path from raw data to a published, interactive web page:
1. Collect: a Python notebook downloads six Eurostat datasets for Greece and saves each one as a sheet in an Excel workbook.
2. Build: a Python script reads that workbook, cleans and labels the series.
