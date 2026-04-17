This project implements a data pipeline in a single Jupyter Notebook (`sales_pipeline.ipynb`) to ingest, clean, validate, and standardize sales data from multiple B2B vendors. Since vendor data often arrives in inconsistent formats and schemas, the pipeline ensures uniformity and produces a consolidated daily sales table with the schema:

- `date`
- `product_identifier (sku)`
- `total_units`
- `total_revenue`
- `data_source`
--

The pipeline is organized into modular functions:

1. Ingestion Functions
   - Read data from multiple sources (CSV, Excel, JSON, Parquet).
   - Assign a `data_source` tag for traceability.

2. Processing Functions
   - Cleaning: Handle missing values, normalize column names, remove duplicates.
   - Validation: Ensure required fields (`date`, `sku`, `units`, `revenue`) are present and correctly typed.
   - Standardization:
     - Normalize product identifiers (trim spaces, lowercase).
     - Ensure numeric fields are valid and non-negative.

3. Output Function
   - Aggregate daily sales by `date` and `sku`.
   - Export the final standardized dataset as `final_sales.csv`.

---

Open the notebook:
   jupyter notebook sales_pipeline.ipynb
