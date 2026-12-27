# EODIP

[Français](README.md)

**Enterprise Operational Data Intelligence Platform**

EODIP turns six operational CSV files into a PostgreSQL warehouse and a Power BI dashboard. The dashboard shows how sales and purchases change over time and which suppliers have the longest delivery delays.

[Run locally](#run-locally) · [Pipeline code](run_pipeline.py) · [Quality checks](src/validation/validate_pipeline.py) · [Star schema](docs/images/star-schema.svg)

## Results from a synthetic dataset

The example dashboard covers **98,315 sales** and **19,646 purchases** after cleaning. It tracks seven indicators, including the late delivery rate and average delay. The figures describe a demonstration dataset and do not represent a company's operating results.

![Power BI report showing sales and purchases by date, product rankings and supplier delays](docs/images/EODIP_Sales_SupplyChain_Dashboard.png.png)

## How the data reaches Power BI

| Stage | Responsibility | Source |
| --- | --- | --- |
| Raw data | Load suppliers, products, customers, warehouses, purchases and sales into PostgreSQL. | [CSV ingestion](src/ingestion/load_raw.py) |
| Staging | Standardize values, remove duplicates and check references before loading the warehouse. | [Data preparation](src/transformation/build_staging.py) |
| Warehouse | Build two fact tables and five dimensions for dates, products, warehouses, customers and suppliers. | [Dimensional model](src/warehouse/build_dwh.py) |
| Reporting | Expose sales, purchasing and supply chain views for Power BI. | [BI views](src/bi/build_bi.py) |
| Validation | Check for empty tables, missing critical values, broken relationships and empty reporting views. | [Validation script](src/validation/validate_pipeline.py) |

[View the architecture](docs/images/architecture.svg) · [View the warehouse schema](docs/images/star-schema.svg)

## Run locally

Use Git, Python with a virtual environment, and Docker with Compose. Power BI Desktop is only needed to explore the report interactively.

**Use an isolated development database.** The pipeline replaces project tables and rebuilds views. The sample generator writes six CSV files to `data/raw/`. Keep any data you want to retain outside this demo environment.

### 1. Prepare the project

```bash
git clone https://github.com/MedByteSystems/Enterprise-operational-data-intelligence-platform.git
cd Enterprise-operational-data-intelligence-platform
python -m venv .venv
```

Activate the environment with `.\.venv\Scripts\Activate.ps1` in PowerShell or `source .venv/bin/activate` in a POSIX shell.

```bash
python -m pip install -r requirements.txt
```

Copy `.env.example` to `.env` in the project root. Check that the database settings match the [Compose configuration](docker-compose.yml). The Python scripts connect to localhost on port **5433**. Keep local credentials out of version control.

### 2. Start PostgreSQL and prepare the inputs

```bash
docker compose up -d
docker compose exec postgres pg_isready -U postgres
```

Wait until PostgreSQL reports that it accepts connections. If the six input files are missing, run the [synthetic data generator](src/data_generation/generate_data.py) before starting the pipeline.

```bash
python src/data_generation/generate_data.py
```

### 3. Run the pipeline and verify the result

```bash
python run_pipeline.py
```

A successful run ends with `EODIP PIPELINE COMPLETED SUCCESSFULLY`. To repeat only the checks, run `python src/validation/validate_pipeline.py`.

Compare the warehouse counts to the report with all filters cleared. Counts can vary with the input dataset.

```sql
SELECT
  (SELECT COUNT(*) FROM dwh.fact_sales) AS sales,
  (SELECT COUNT(*) FROM dwh.fact_purchases) AS purchases;
```

Power BI reads `bi.vw_sales_performance`, `bi.vw_purchase_performance` and `bi.vw_supply_chain_performance`. Stop the local database with `docker compose down` when finished.

## Scope

This is a batch pipeline. The inputs contain purchases and sales, but no stock movements or inventory snapshots. The model therefore does not report stock on hand.
