# EODIP · Sales, purchasing and delivery analytics

[Français](README.md) · [Run locally](#run-locally) · [Pipeline code](run_pipeline.py) · [Quality checks](src/validation/validate_pipeline.py)

## Why do the monthly totals disagree?

A sales manager wants to compare revenue and purchasing activity. A logistics lead needs to identify suppliers with late deliveries. The information is spread across six exports for customers, suppliers, products, warehouses, sales and purchases.

A product can appear on several orders on both sides. Joining those orders directly can multiply the amounts, while an unknown product identifier can make a sale disappear from a category report. How can a team trace a dashboard figure back to the transactions behind it?

## A worked example of double counting

Consider one product at one warehouse on one date. Two sales are worth 100 and 150 MAD. Three purchases cost 40, 60 and 80 MAD.

| Calculation | Sales | Purchases |
| --- | ---: | ---: |
| Match each sale to every purchase | 750 MAD | 360 MAD |
| Aggregate each side first | **250 MAD** | **180 MAD** |

A direct join creates six combinations. Each sale appears three times and each purchase twice. The [supply chain SQL view](sql/bi/vw_supply_chain_performance.sql) aggregates each side by date, product and warehouse before combining them.

## Decisions supported by the dashboard

EODIP (*Enterprise Operational Data Intelligence Platform*) brings the files into a PostgreSQL warehouse and exposes reporting views to Power BI.

- **Sales managers** can examine trends by period and identify products that account for a change in units sold or sales amount.
- **Buyers** can compare spending and quantities by supplier. The [purchasing view](sql/bi/vw_purchase_performance.sql) exposes order, expected and received dates.
- **Logistics teams** can examine both delivery frequency and delay duration. A delivery due on the 10th and received on the 13th contributes a three-day delay.

## Results from a synthetic dataset

The example dashboard covers **98,315 sales** and **19,646 purchases** after cleaning. It tracks seven indicators, including the late delivery rate and average delay. The figures describe a demonstration dataset and do not represent a company's operating results.

![Power BI report showing sales and purchases by date, product rankings and supplier delays](docs/images/EODIP_Sales_SupplyChain_Dashboard.png.png)

## Why separate sales from purchases?

A sale involves a customer while a purchase involves a supplier. Two fact tables preserve these different relationships. Both share date, product and warehouse dimensions. Customer and supplier bring the total to five dimensions in the [star schema](docs/images/star-schema.svg).

## How the data reaches Power BI

| Stage | Responsibility | Source |
| --- | --- | --- |
| Raw data | Load suppliers, products, customers, warehouses, purchases and sales into PostgreSQL. | [CSV ingestion](src/ingestion/load_raw.py) |
| Staging | Standardize values, remove duplicates and check references before loading the warehouse. | [Data preparation](src/transformation/build_staging.py) |
| Warehouse | Build two fact tables and five dimensions for dates, products, warehouses, customers and suppliers. | [Dimensional model](src/warehouse/build_dwh.py) |
| Reporting | Expose sales, purchasing and supply chain views for Power BI. | [BI views](src/bi/build_bi.py) |
| Validation | Check for empty tables, missing critical values, broken relationships and empty reporting views. | [Validation script](src/validation/validate_pipeline.py) |

[View the architecture](docs/images/architecture.svg) · [View the warehouse schema](docs/images/star-schema.svg)

## How to check a figure

[Preparation](src/transformation/build_staging.py) removes complete duplicates, checks positive quantities and valid references, and rejects receipts that predate orders. [Validation](src/validation/validate_pipeline.py) checks for empty tables, orphan transactions, missing critical keys and empty reporting views.

Choose a period, product and warehouse in the dashboard. Compare the result with the [sales view](sql/bi/vw_sales_performance.sql) or purchasing view using the same filters. If the totals differ, compare identifiers and row counts at each stage.

**Delivery status caveat.** The current rule marks positive delays as `LATE`. If a date is missing, an unmeasurable delay can fall into `ON_TIME`, potentially understating the late delivery rate. Operational use would require a separate pending or unknown status and a documented denominator.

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