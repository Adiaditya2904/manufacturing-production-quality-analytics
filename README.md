# Manufacturing Production & Quality Analytics

An end-to-end data engineering pipeline on Databricks that turns raw manufacturing CSV files into trusted, analytics-ready tables and a 3-page AI/BI dashboard. Built with the Medallion architecture (Bronze, Silver, Gold), Lakeflow Spark Declarative Pipelines in PySpark, and Databricks Workflows.

**Tools:** Databricks, PySpark, Lakeflow Spark Declarative Pipelines, Unity Catalog, Databricks Workflows, Databricks AI/BI Dashboards

## Business problem

A manufacturing company records machines, production runs, quality inspections and machine downtime in separate files. Managers cannot easily see how much is produced, how many products fail inspection, or how much time is lost to downtime. The raw files also contain duplicates, missing values and invalid records, so the numbers cannot be trusted.

This project builds a repeatable pipeline that cleans the data, quarantines bad records, and produces reliable KPIs for production, quality and downtime.

## Architecture

![Architecture](Architecture.jpeg)

Source CSV files -> Bronze (raw) -> Silver (validated, with rejected records) -> Gold (business tables) -> AI/BI dashboard, orchestrated by a Databricks Workflow.

## Dataset

Four related CSV files:

| File | Description |
|---|---|
| `machines.csv` | Machine master data |
| Production data | Production runs and output (`<file name>`) |
| `quality_inspections.csv` | Inspection results and defects |
| `machine_downtime.csv` | Downtime events and durations |

## Pipeline layers

| Layer | What it does | Code |
|---|---|---|
| **Bronze** | Loads each CSV with Auto Loader exactly as received and adds ingestion metadata | [`Bronze_manfacturing_sdp.py`](Bronze_manfacturing_sdp.py) |
| **Silver** | Cleans and standardises text, dates and numbers, validates each record against business rules, and writes valid rows and rejected rows (with a reason) to separate tables | [`Silver_manfacturing_sdp.py`](Silver_manfacturing_sdp.py) |
| **Gold** | Builds business-ready summary tables for production, quality and downtime: `<list your Gold tables>` | `<Gold file name>` |

## Data quality and reconciliation

Every source row is accounted for: **Bronze rows = valid rows + rejected rows**.

| Source | Bronze | Valid | Rejected |
|---|---|---|---|
| machines | `<n>` | `<n>` | `<n>` |
| production | `<n>` | `<n>` | `<n>` |
| quality_inspections | `<n>` | `<n>` | `<n>` |
| machine_downtime | `<n>` | `<n>` | `<n>` |

Rejected records keep a reason code, so data issues can be reviewed and fixed at the source.

## Pipeline run

![Pipeline graph](Pipeline.jpeg)

![Pipeline run](Pipeline_run.jpeg)

## Orchestration

A Databricks Workflow runs the pipeline and the follow-up tasks in order, so the whole project refreshes with one click.

![Workflow](Workflow.jpeg)

## Dashboard

A 3-page Databricks AI/BI dashboard built only on the Gold tables.

### Production Overview

![Production Overview](Production%20Overview.jpeg)

### Quality and Downtime

![Quality and Downtime](Quality%20%26%20Downtime.jpeg)

## Key insights

- `<insight 1, for example the machine or line with the highest output>`
- `<insight 2, for example the main defect or downtime cause>`
- `<insight 3>`

## Repository structure

```
.
├── Bronze_manfacturing_sdp.py      # Bronze layer (Auto Loader ingestion)
├── Silver_manfacturing_sdp.py      # Silver layer (cleaning and validation)
├── src/                            # <describe what is inside>
├── machines.csv
├── quality_inspections.csv
├── machine_downtime.csv
├── Architecture.jpeg
├── Pipeline.jpeg
├── Pipeline_run.jpeg
├── Workflow.jpeg
├── Production Overview.jpeg
├── Quality & Downtime.jpeg
└── README.md
```

## How to run

1. Create a Unity Catalog catalog, schema and volume, and upload the four CSV files to the volume.
2. Create a Lakeflow Spark Declarative Pipeline (Python) and add the Bronze, Silver and Gold source files.
3. Set the default catalog and schema, then click **Run pipeline**.
4. Create a Databricks Workflow with the pipeline as a task.
5. Open the AI/BI dashboard and click **Refresh**.

## What I learned

- Keeping the raw Bronze layer makes cleaning mistakes easy to fix and re-run.
- Separating valid and rejected records, with a reason code, makes data quality visible.
- Reconciling row counts proves that no data was lost between layers.
- Workflows turn a set of notebooks and pipelines into a repeatable process.

## Author

`Aditya` · `www.linkedin.com/in/vinayak-aditya-8a5a01278`
