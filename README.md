# Carlos Eduardo de Souza

**Senior Data Engineer** · Barretos, São Paulo, Brazil · [LinkedIn](https://www.linkedin.com/in/cadu96/)

I build data pipelines on Azure and Google Cloud. At **AMcom**, I turn JD Edwards ERP data into fact and dimension tables using Azure Databricks, PySpark and SQL. I use Delta Lake Change Data Feed and MERGE to process changes while keeping existing reports usable for analysts.

I work in English and Portuguese and am open to **remote roles from Brazil**.

## Selected projects

Each project includes local tests with synthetic data. You can run them without an AWS account.

### [Orchestrating a music analytics pipeline](https://github.com/cadu1996/sparkify-data-pipeline)

An [Airflow DAG](https://github.com/cadu1996/sparkify-data-pipeline/blob/main/dags/etl_dag.py) stages music streaming data from Amazon S3, loads fact and dimension tables in Redshift, then runs a [custom quality check](https://github.com/cadu1996/sparkify-data-pipeline/blob/main/plugins/operators/data_quality.py) that fails the task if a target table is empty. A [replay test](https://github.com/cadu1996/sparkify-data-pipeline/blob/main/tests/test_replay.py) checks that loading the same batch twice preserves the play count.

### [Building a data lake with PySpark](https://github.com/cadu1996/sparkify-data-lake)

The [ETL script](https://github.com/cadu1996/sparkify-data-lake/blob/main/etl.py) combines song metadata and listening events into analytics tables. It partitions song plays by year and month so date-based queries can skip unrelated Parquet files.

### [Analyzing IMDb ratings](https://github.com/cadu1996/capstone-project)

The pipeline validates compressed IMDb files before uploading them to S3. A [Redshift query](https://github.com/cadu1996/capstone-project/blob/main/sql/top_episodes.sql) finds the highest-rated episode of each series among episodes with at least 1,000 votes.

## Production experience

- **Raccoon** — Helped build a metadata-driven Airflow DAG generator. Analysts could add sources through BigQuery configuration. The system ran about 1,000 DAGs when I left and later grew to over 3,000.
- **Infosys** — Led a migration from Azure Data Factory Mapping Data Flows to PySpark on Databricks, bringing runtime down to about one hour. On a separate SAP integration, batching API calls cut processing time for the largest file from 25 minutes to about one minute.
- **NTT DATA** — Built Python and PySpark checks for commercial data across eight domains. Worked with international teams to investigate discrepancies against data contracts before release.

## Tools I use

- **Data processing** — Python, SQL, PySpark, Apache Spark, Delta Lake
- **Azure** — Databricks, Data Factory, Data Lake Storage, Functions, Unity Catalog
- **Orchestration and delivery** — Apache Airflow, Cloud Composer, BigQuery, GitHub Actions, Azure DevOps, Docker

## Credentials

- Microsoft Certified: Fabric Data Engineer Associate (DP-700), Azure Data Fundamentals (DP-900) and Azure Fundamentals (AZ-900)
- Microsoft Certified: Azure Data Engineer Associate (DP-203, retired)
- Data Engineering with AWS Nanodegree, Udacity
- MBA in Data Science & Analytics for Operations, University of São Paulo (in progress, expected 2027)
- Bachelor's degree in Engineering Physics, Federal University of São Carlos (2022)
