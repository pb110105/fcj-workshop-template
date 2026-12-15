---
title : "Data Ingestion & Bronze Zone"
date : "2026-12-07"
weight : 2
chapter : false
pre : " <b> 5.2. </b> "
draft : true
---

Stage 1 builds the **Ingestion & Raw Zone (Bronze)** layer for the **Serverless Urban Air Quality (AQI) & Weather Data Lakehouse on AWS** following the Medallion architecture (**Bronze → Silver → Gold**), deployed in **`ap-southeast-2`** using **Terraform**, **Python**, and the **AWS CLI**.

Data is ingested through two complementary paths:

1. **Historical Batch (2024–2026):** Collects air quality measurements from the **OpenAQ API v3** and **OpenAQ Public S3 Archive** (`s3://openaq-data-archive`, anonymous `UNSIGNED` access) alongside hourly meteorology from the **Open-Meteo Historical Weather API**, audits data quality, and syncs all raw files to `s3://urban-aqi-weather-lakehouse-<ACCOUNT_ID>/bronze/`.
2. **Hourly Near Real-Time Pipeline:** Runs automatically every hour via **EventBridge Scheduler** (`rate(1 hour)`) invoking an **AWS Lambda** function (`python3.12`, zero external dependencies) that reads the API token from **SSM Parameter Store** (`SecureString`), queries **AQICN/WAQI** and the **Open-Meteo Forecast API** for 5 Vietnamese cities, and pushes merged JSON payloads to **Amazon SQS** (backed by a **Dead-Letter Queue** and **CloudWatch Alarm**).

{{% notice info %}}
**Prerequisites:**
- **AWS CLI** configured with credentials and default region **`ap-southeast-2`**.
- **Terraform** `>= 1.5` (using provider `hashicorp/aws ~> 5.0`).
- **Python** `3.10+` with local packages: `requests`, `boto3`, `pandas`, `python-dotenv`.
- An **OpenAQ API Key** (for historical batch scripts) and an **AQICN (WAQI) API Token** (for the hourly pipeline).
{{% /notice %}}

#### Section Contents

| Section | Description | Primary Tools |
| :--- | :--- | :--- |
| [5.2.1 Historical Batch Ingestion & Data Audit](5.2.1-historical-batch/) | Download 2024–2026 OpenAQ & Open-Meteo data, generate `bronze_audit_report.csv`, document 5 Silver cleaning rules, provision the S3 bucket, and sync 9,858 objects | Python, Terraform (`main.tf`), AWS CLI |
| [5.2.2 Hourly Near Real-Time Pipeline with Terraform](5.2.2-hourly-pipeline/) | Provision 12 AWS resources (`ingestion.tf`), deploy the zero-dependency Lambda (`handler.py`), run PowerShell deployment and Smoke Tests | Terraform (`ingestion.tf`), PowerShell, AWS CLI |
| [5.2.3 Read-Only Verification on AWS Console](5.2.3-console-verification/) | Perform read-only inspection across EventBridge Scheduler, Lambda, CloudWatch Logs, SQS, and CloudWatch Alarm | AWS Management Console |

{{% notice tip %}}
**Stage 1 Hand-off Scope:** This module concludes once raw historical files are synced to S3 `bronze/` and live hourly JSON payloads arrive in **Amazon SQS** (`urban-aqi-ingestion-queue`). Silver/Gold ETL transformations, API/Web serving, and Athena/QuickSight analytics are covered in subsequent workshop modules.
{{% /notice %}}
