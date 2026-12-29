# KPI definitions

Full-period reference values for the 2024 academic case study. Monetary values are in Argentine pesos (ARS), based on catalog prices rather than verified accounting revenue.

| KPI | Calculation | Reference value |
|---|---|---:|
| Completed Sales | SUM(completed_value) | ARS 87,729.89 |
| Units Sold | SUM(completed_quantity) | 8,834 |
| Completed Orders | SUM(completed_flag) | 2,523 |
| Average Order Value | SUM(completed_value) / SUM(completed_flag) | ARS 34.77 |
| Order Completion Rate | SUM(completed_flag) / COUNT(transaction_id) | 84.10% |
| Digital Sales Share | SUM(CASE WHEN Payment Type = "Digital" THEN completed_value ELSE 0 END) / SUM(completed_value) | 81.84% |

The notebook validates unique transaction IDs, so summing the completed flag counts completed transactions. Completion rate requires all statuses in its denominator; do not apply a completed-only filter. Digital sales share is value-based and differs from the notebook's non-cash completed transaction share (81.45%), which is count-based. Ratios with no eligible denominator should be treated as unavailable.

All six reference KPI values were cross-checked against the four-page Looker Studio PDF export. The final static export's progress bar displays 84.10% on a 0–100% scale. Digital sales share classifies Mercado Pago, bank transfers and credit/debit cards as digital; cash is separate. The ratio reconciles to completed sales. Interactive filter behavior and reset controls remain to be verified. Static insights refer to the unfiltered full period.
