# Methodology

## Scope
Academic Business Intelligence case study for Talento Tech, subsequently refined for a professional portfolio. The notebook reports a coverage period of January 31–December 30, 2024. January is partial. Currency: ARS, confirmed by the project author.

## Preparation and validation
The [analysis notebook](../01_Sales_Analysis.ipynb) checks unique transaction IDs and dimension keys, missing sales values, date parsing, positive quantities and nonnegative catalog prices. It joins sales to customer, product and payment dimensions using left joins with many-to-one validation, checks row-count preservation and required joined fields, and standardizes statuses, categories and payment methods. Names and email addresses are excluded from the customer import.

## Metric construction
Catalog-based transaction value is quantity multiplied by unit price, rounded to two decimals. Completed value, quantity and flag are set to zero for other statuses. See [KPI definitions](kpi_definitions.md) and [data dictionary](data_dictionary.md).

## Reporting
Python/pandas supports reproducible preparation and exploratory analysis. Google Sheets supplies the consolidated data to Looker Studio. The redesigned report covers Executive Overview, Sales Performance, Category & Regional Analysis, and Payment Analysis. Final filter behavior, public viewing access and exported report consistency still require verification.

## Limitations
Catalog prices are not accounting revenue; margins, costs, acquisition and checkout conversion data are unavailable. A single year does not establish recurring seasonality. Dataset provenance and publication permission remain unconfirmed. Do not publish raw or individual-level data without authorization. Review the public repository's existing outputs for disclosure risk before promoting it.
