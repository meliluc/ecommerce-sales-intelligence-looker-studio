# Methodology

## Scope
Academic Business Intelligence case study for Talento Tech, subsequently refined for a professional portfolio. The notebook reports a coverage period of January 31–December 30, 2024. January is partial. Currency: ARS, confirmed by the project author.

## Preparation and validation
The [analysis notebook](../01_Sales_Analysis.ipynb) checks unique transaction IDs and dimension keys, missing sales values, date parsing, positive quantities and nonnegative catalog prices. It joins sales to customer, product and payment dimensions using left joins with many-to-one validation, checks row-count preservation and required joined fields, and standardizes statuses, categories and payment methods. Names and email addresses are excluded from the customer import.

## Metric construction
Catalog-based transaction value is quantity multiplied by unit price, rounded to two decimals. Completed value, quantity and flag are set to zero for other statuses. See [KPI definitions](kpi_definitions.md) and [data dictionary](data_dictionary.md).

## Reporting
Python/pandas supports reproducible preparation and exploratory analysis. Google Sheets supplies the consolidated data to Looker Studio. The redesigned report covers Executive Overview, Sales Performance, Category & Regional Analysis, and Payment Analysis. The final four-page static PDF was reviewed: the completed sales and units totals agree with the category/regional grand total, payment-method rows reconcile to completed sales and orders, and both displayed ratios agree with the underlying aggregate arithmetic. Interactive filter behavior, reset controls and public viewing access still require live verification. The [published PDF](../reports/ecommerce_sales_dashboard_2024.pdf) is a snapshot, not evidence that interactive controls work. [Four page images](../dashboard/) accompany it for portfolio review.

## Limitations
Catalog prices are not accounting revenue; margins, costs, acquisition and checkout conversion data are unavailable. A single year does not establish recurring seasonality. Full dataset provenance and redistribution rights for original files remain unconfirmed. The project author confirmed permission to share the aggregate dashboard PDF and its four page images for portfolio use. Do not publish raw or individual-level data without authorization. Review the public repository's existing outputs for disclosure risk before promoting it.
