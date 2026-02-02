Data Engineering Project: Automated NYC Taxi Data Pipeline
This repository contains the implementation of a scalable data orchestration pipeline built during the Data Engineering Zoomcamp. The project focuses on automating the ingestion, transformation, and loading (ETL) of massive NYC Taxi datasets into a modern data warehouse.

Architecture
The pipeline follows a robust data engineering architecture:

Orchestration: Managed via Kestra to handle complex task dependencies and scheduling.

Infrastructure as Code (IaC): Provisioned Google Cloud resources using Terraform.

Storage: Raw data is extracted and staged in Google Cloud Storage (GCS).

Data Warehouse: Processed data is loaded into BigQuery using both External Tables for flexibility and Native Tables for query performance.

Key Features & Learnings
Automated Data Ingestion: Developed Kestra flows to handle large-scale CSV extraction and GCS uploads.

Dynamic Backfilling: Utilized Kestra's backfill feature to process historical data (e.g., full years of 2020 and 2021) efficiently.

Advanced BigQuery Querying: Implemented prefix-based and wildcard querying to aggregate metrics across tens of millions of rows (e.g., 24.6M+ Yellow Taxi records for 2020).

Timezone-Aware Scheduling: Configured schedule triggers using the America/New_York IANA standard to ensure accurate data synchronization.

Infrastructure Management: Deployed resources in specific GCP regions (e.g., europe-west2) while managing cross-region data governance and query execution settings.

Skills Demonstrated
Data Orchestration | GCP (BigQuery, GCS) | Kestra | SQL | Data Warehousing | ETL/ELT
