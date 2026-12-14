![Ana Nurkaromah](img/github-header-banner.png)


###### Data engineer with 6+ years in environmental engineering and industrial consulting. Skilled in Python, SQL, dbt, Docker, and Databricks, trained through DataTalksClub Zoomcamp 2026 and DataExpert.io
---

## Skills & Tools
- **Languages:** Python, SQL
- **Pipelines & Modeling:** ETL/ELT, Apache Airflow, dbt, Bruin, Data Modeling (Medallion, Dimensional), Data Quality
- **Databases & Cloud:** PostgreSQL, BigQuery, Google Cloud Platform (GCP), Terraform
- **DevOps & BI:** Docker, Git, GitHub Actions, Metabase, Looker Studio
- **Familiar with (training and early-stage projects):** Apache Spark/PySpark, Kafka, Kestra, dlt, Databricks, Supabase, pgvector, embeddings, RAG

---

## Projects & Portfolio

### - UK Property ELT Pipeline | uk-estate-pipeline 
<a href="https://github.com/ananurkaromah/uk-estate-pipeline">Repo</a>

**Tech Stack:** Apache Airflow, PostgreSQL, dbt, Docker, Metabase.
<br>**Highlights:**
- Built an Airflow + dbt ELT pipeline loading HM Land Registry Price Paid Data, ONS NSPL and postcodes.io into a bronze/silver/gold PostgreSQL warehouse of 5+ million transactions, with monthly updates and 2021-2025 backfill.
- Diagnosed data loss (row counts decreasing because the source file is not cumulative) and solved it with an idempotent UPSERT and an incremental dbt model.
- Found 965 stale gold rows (sales cancelled or amended at source) by reconciling bronze, silver and gold row counts, and fixed them with a dbt post-hook so gold always matches silver.
- Increased geographic coverage from 94.8% to 99.99% by fixing an ingestion defect (1 of 150 NSPL files) and adding ONS-first postcode reconciliation.
- Added 26 dbt data tests, GitHub Actions CI and Discord alerts, verified by a clean clone-and-run; delivered a three-tab Metabase dashboard on the gold layer with outlier flagging (>£10M) and minimum-sample rules.

### - Indonesian Regional Speech Intelligence Pipeline | suara-pipeline

<a href="https://github.com/ananurkaromah/suara-pipeline">Repo</a>

**Tech Stack:** Python, BigQuery, GCS, Terraform, Docker, Bruin, Faster-Whisper, Looker Studio
<br>**Highlights:**
- Provisioned a GCS data lake and a BigQuery warehouse using Terraform to process a 10GB+ speech dataset with 5 different Indonesian accents.
- Built a Bruin DAG that loads audio metadata into BigQuery, transcribes speech with faster-whisper and enforces NOT NULL and UNIQUE checks.
- Optimized the BigQuery warehouse with date partitioning and clustering by file name, and made GCS uploads idempotent by skipping files already uploaded.
- Visualized accent distribution and ingestion volume in Looker Studio from a 117-record transcribed sample.

### - Remote Data Engineer ETL Pipeline | remote-job-pipeline
<a href="https://github.com/ananurkaromah/remote-job-pipeline">Repo</a>

**Tech Stack:** Python, PostgreSQL (Supabase, pgvector), GCS, GitHub Actions
<br>**Highlights:**
- Automated daily ingestion from four job-board APIs with Python and GitHub Actions, using per-source failure isolation, quota-aware degradation and Discord monitoring that reports skipped records.
- Used content-addressed job IDs for upsert semantics, so reruns are deterministic and cross-source duplicates are removed.
- Designed a tri-state eligibility classifier (eligible, restricted, unknown) validated on a hand-labeled set covering geographic and visa restrictions.
- Added hybrid semantic and SQL job search with pgvector, a PostgreSQL RPC function and bge-small-en-v1.5 embeddings.
- Traced a 47-minute CI build hang to Docker Hub rate limiting and fixed it by switching to the AWS ECR Public base image and pinning ML dependencies.


### - AI-Powered Job Hunting Copilot | agentic-job-search |  DataExpert.io Capstone
<a href="https://github.com/ananurkaromah/agentic-job-search">Repo</a>

**Tech Stack:** Python, Databricks, Lakebase, Vector Search, RAG, AI Agents, REST API, MCP, Databricks Apps.
<br>**Highlights:**
- Built a prototype that loads job data with PySpark into Lakebase Postgres and embeds postings in pgvector for RAG-style job-to-skill matching.
- Deployed as Databricks Apps: a Flask dashboard and a tool server for job search and matching.

### - NYC Taxi-pipeline (GitHub Repo) | DataTalksClub Homework Project
<a href="https://github.com/ananurkaromah/nyc-taxi-data-pipeline-with-dlt">Repo</a>

**Tech Stack:** Python, DuckDB, Docker, dlt, Metabase
<br>**Highlights:**
- Built automated ELT workflows for ingesting and analyzing NYC Taxi data.
- Implemented incremental loading patterns and data transformations.
- Created analytics dashboards to support operational insights.
- Managed containerized environments using Docker Compose

*Continuously building more real-world data engineering projects...*

---
## Fun & Personal

- I enjoy **learning new technologies and exploring the data ecosystem**
- Problem solver — I enjoy debugging pipelines and solving technical challenges
- Always curious — constantly learning something new in **data engineering**

Open to Data Engineering Internships & Opportunities

---

## Connect with Me

- <a href="https://linkedin.com/in/ananurkaromah">LinkedIn</a>
- <a href="https://discord.com/users/1462129586459644118">Discord</a>
