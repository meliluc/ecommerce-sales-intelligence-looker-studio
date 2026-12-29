<div align="center">

<img src="assets/sales_cover.webp" alt="E-commerce sales intelligence case study" width="100%" />

# E-commerce Sales Intelligence & Executive Dashboard

**CASE STUDY 05 · Business Intelligence & Retail Analytics**

![Looker Studio](https://img.shields.io/badge/Looker%20Studio-0F4C5C?style=flat-square) ![Python](https://img.shields.io/badge/Python-16857D?style=flat-square) ![Pandas](https://img.shields.io/badge/Pandas-64748B?style=flat-square)

[Results](#key-findings) · [Workflow](#analysis-workflow) · [Dashboard](#dashboard) · [Dashboard PDF](reports/ecommerce_sales_dashboard_2024.pdf) · [Executive summary](reports/sales_executive_summary.pdf)

</div>

## Business question

How can a retail business monitor completed orders, identify revenue concentration and prioritize operational improvements through executive reporting?

Originally developed as the final project for the Business Intelligence course at Talento Tech, this academic case study was subsequently refined for my professional portfolio using Python-based data validation, integration and executive reporting. It is a practice project, not a commercial client engagement. The dataset covers January 31 to December 30, 2024. Monetary values are expressed in Argentine pesos (ARS), as confirmed by the project author. The project author confirmed permission to share the aggregate dashboard PDF and page images for portfolio use. Original source files are not distributed.

## Key findings

| Registered transactions | Completed transactions | Completion rate |
|---:|---:|---:|
| 3,000 | 2,523 | 84.10% |

| Completed order value | Average completed ticket | Completed units |
|---:|---:|---:|
| ARS 87,729.89 | ARS 34.77 | 8,834 |

- Meat accounts for 26.8% of completed order value; Buenos Aires accounts for 36.5%.
- Pending orders represent ARS 14,985.96 in catalog-based value across 467 transactions.
- Non-cash methods account for 81.45% of completed transactions (including cards, bank transfer and Mercado Pago).
- All 326 observed customers have more than one completed transaction; this is a dataset observation, not a retention estimate.

### Monthly performance
![Monthly completed order value](visualizations/monthly_sales.webp)

January is partial; December has the highest observed completed value, but one year does not establish recurring seasonality.

### Category and regional concentration
![Category performance](visualizations/category_sales.webp)
![Regional performance](visualizations/regional_sales.webp)

### Payment mix
![Payment performance](visualizations/payment_sales.webp)

Mercado Pago leads completed order value. Payment preferences should be evaluated alongside fees and checkout performance, which are unavailable here.

## Analysis workflow

1. Validate unique transaction IDs, date parsing and dimension keys.
2. Join four source tables with many-to-one validation; exclude names and email addresses.
3. Calculate catalog-based order value and separate completed, pending and cancelled orders.
4. Produce reproducible KPI summaries and compressed visualizations.
5. Prepare a consolidated source for Looker Studio.

[Analysis notebook](01_Sales_Analysis.ipynb) · [Dependencies](requirements.txt)

To reproduce locally, install `pip install -r requirements.txt` and place authorized original files in `raw/` as `sales.csv`, `customers.csv`, `products.csv` and `payment_methods.csv`. Run the notebook from the repository root. Raw data and the consolidated source are excluded from version control.

## Dashboard

[**View the complete four-page dashboard (PDF)**](reports/ecommerce_sales_dashboard_2024.pdf)

![Executive Overview dashboard with five KPIs](dashboard/01_executive_overview.png)

The redesigned Looker Studio report uses a consolidated Google Sheets source and covers four pages: Executive Overview, Sales Performance, Category & Regional Analysis, and Payment Analysis. The final four-page PDF export has been reviewed against the notebook's reference totals. The dashboard includes a dynamic Order Completion Rate and a value-based Digital Sales Share (81.84%), distinct from the count-based non-cash transaction share above. All reference KPIs are calculated for the full available observation period, not a complete calendar year.

| Dashboard page | Analytical focus |
|---|---|
| [Executive Overview](dashboard/01_executive_overview.png) | Completed sales, units, orders, average order value and completion rate |
| [Sales Performance](dashboard/02_sales_performance.png) | Monthly sales trend and ranking; top and bottom products |
| [Category & Regional Analysis](dashboard/03_category_regional_analysis.png) | Category sales, regional revenue share and consolidated performance |
| [Payment Analysis](dashboard/04_payment_analysis.png) | Digital sales share, payment-method mix and monthly payment-type trends |

The report is complete as a static presentation. Public viewing access, interactive filters and reset behavior still require a live test. The published PDF and four page images contain aggregate results only. Static insights describe the unfiltered observation period.

## Technical documentation

- [Data dictionary](documentation/data_dictionary.md)
- [KPI definitions](documentation/kpi_definitions.md)
- [Methodology and validation](documentation/methodology.md)

## Recommendations

- Investigate pending orders before treating their value as realized sales.
- Monitor category and regional concentration and test targeted offers.
- Evaluate payment costs and checkout friction before incentivizing a specific method.

## Limitations

Order value uses catalog prices, not verified accounting revenue. Full dataset provenance and redistribution rights for original files remain unconfirmed. Existing notebook charts may retain legacy currency labels. No cost, margin, acquisition or conversion data are available. Customer IDs are pseudonymous; do not publish individual-level data without permission. The repository is currently public. No original datasets are committed in the current tree; the notebook outputs are aggregate. Permission to share this aggregate dashboard and its page images was confirmed by the project author; raw and individual-level data remain excluded.
