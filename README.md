# energy_lakehouse

End-to-end energy consumption lakehouse project using Databricks, PySpark, SQL, Delta Lake, and dimensional modeling.

## Overview
This pipeline ingests raw meter readings from 120 buildings, reference meter and location data, and weather CSVs into a Medallion Architecture (Bronze → Silver → Gold). Using the Databricks jobs feature, the pipeline runs the ETL code from the Medallion Architecture as well as data quality checks, which powers a Databricks AI/BI dashboard.

## Repository Structure
- `data/` — Raw CSV files ([meter readings](https://github.com/aidankyle/energy_lakehouse/tree/main/data/meter_readings), [reference](https://github.com/aidankyle/energy_lakehouse/tree/main/data/reference), [weather](https://github.com/aidankyle/energy_lakehouse/tree/main/data/weather))
- `notebooks/` — Databricks notebooks ([Bronze Ingestion](https://github.com/aidankyle/energy_lakehouse/blob/main/notebooks/Energy_01_Bronze_Ingest.ipynb) to [Gold Analytics](https://github.com/aidankyle/energy_lakehouse/blob/main/notebooks/Energy_05_Gold_Analytics.ipynb))
- `pipeline/` — Exported Databricks Workflow job ([Databricks Job](https://github.com/aidankyle/energy_lakehouse/blob/main/pipeline/energy_consumption_pipeline.json))
- `dashboard/` — AI/BI dashboard report ([Dashboard](https://github.com/aidankyle/energy_lakehouse/blob/main/dashboard/Energy%20Dashboard.pdf)) and star schema diagram ([ERD](https://github.com/aidankyle/energy_lakehouse/blob/main/dashboard/gold_star_schema.png))

## Pipeline Flow
1. [Energy_01_Bronze_Ingest.ipynb](https://github.com/aidankyle/energy_lakehouse/blob/main/notebooks/Energy_01_Bronze_Ingest.ipynb) — Ingests raw CSV files into Bronze tables with subsequent files loaded via incremental merge
2. [Energy_02_Bronze_Data_Quality.ipynb](https://github.com/aidankyle/energy_lakehouse/blob/main/notebooks/Energy_02_Bronze_Data_Quality.ipynb) — Validates the quality of ingested Bronze data
3. [Energy_03_Silver_Transform.ipynb](https://github.com/aidankyle/energy_lakehouse/blob/main/notebooks/Energy_03_Silver_Transform.ipynb) — Cleans and transforms Bronze tables 
4. [Energy_04_Gold_Model.ipynb](https://github.com/aidankyle/energy_lakehouse/blob/main/notebooks/Energy_04_Gold_Model.ipynb) — Builds the Gold star schema (`fct_energy_consumption`, `dim_meter`, `dim_date`, `dim_weather`) from Silver tables
5. [Energy_05_Gold_Analytics.ipynb](https://github.com/aidankyle/energy_lakehouse/blob/main/notebooks/Energy_05_Gold_Analytics.ipynb) — Creates basic analytics and SQL views for BI dashboard reporting

**Automation:** Scheduled daily at 1:00 PM (Asia/Singapore) via [Databricks Job](https://github.com/aidankyle/energy_lakehouse/blob/main/pipeline/energy_consumption_pipeline.json)

## Data Model
![Gold Star Schema](dashboard/gold_star_schema.png)

## Dashboard
- [View Dashboard PDF](dashboard/Energy%20Dashboard.pdf)
- [Importable Dashboard JSON](dashboard/Energy%20Dashboard.lvdash.json)
