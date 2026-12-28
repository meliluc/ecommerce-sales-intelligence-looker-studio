# Data dictionary

Based on the transformation code in [01_Sales_Analysis.ipynb](../01_Sales_Analysis.ipynb). The original files are not included in the repository.

## Source tables

| File | Key | Fields used |
|---|---|---|
| sales.csv | ID_Venta | Fecha, ID_Cliente, ID_Producto, Cantidad, Estado, Método_Pago |
| customers.csv | ID_Cliente | Región |
| products.csv | ID_Producto | Nombre_producto, Categoría, Precio_Unitario |
| payment_methods.csv | ID_Metodo | Método |

## Consolidated dataset

| Field | Meaning / type |
|---|---|
| transaction_id | Unique transaction identifier |
| date | Transaction date |
| customer_id | Customer identifier |
| product_id | Product identifier |
| quantity | Positive unit count |
| status | Completed, Pending or Cancelled |
| region | Customer region |
| product | Product name |
| category | Standardized English product category |
| unit_price | Catalog unit price (ARS) |
| payment_method | Standardized payment method |
| order_value | Quantity × catalog unit price, rounded to two decimals (ARS) |
| completed_value | Order value for completed transactions; otherwise zero |
| completed_quantity | Quantity for completed transactions; otherwise zero |
| completed_flag | 1 for Completed; otherwise 0 |
| month | Year-month (YYYY-MM) |

Looker Studio additionally uses translated product labels and a payment grouping (Cash, Digital, Other). Exact report-specific field definitions should be checked against the final report configuration.
