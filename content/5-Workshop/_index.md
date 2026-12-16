---
title: "Workshop"
date: 2024-01-01
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

This workshop provides a complete, step-by-step guide to building and operating the **Serverless Urban Air Quality (AQI) & Weather Data Lakehouse** in **Asia Pacific (Sydney) — ap-southeast-2** across five major cities in Vietnam (Hanoi, Ho Chi Minh City, Da Nang, Hai Phong, and Can Tho).

### Workshop Contents

1. [Preparation](5.1-preparation/) — AWS account setup, IAM users/roles, and project prerequisites.
2. [Data Ingestion & Historical Batch](5.2-ingestion/) — Historical OpenAQ/Open-Meteo upload, hourly EventBridge + Ingestion Lambda, SQS/DLQ, and console verification.
3. [Data Processing and Quality Validation](5.3-etl-data-quality/) — Worker Lambda validation, SNS alerts, Snappy Parquet output to S3 Silver, and daily urban-aqi-gold aggregation.
4. [Public API, Web Dashboard & QuickSight Setup](5.4-api-web/) — DynamoDB aqi_city, Query Lambda, REST API Gateway, CloudFront OAC static web app, and QuickSight multi-account setup.
5. [Gold Star Schema, QuickSight BI & CloudWatch](5.5-analytics-ops/) — Amazon Athena Partition Projection, physical Gold Star Schema (5 Dim + 3 Fact), 2-sheet QuickSight BI Dashboard, and CloudWatch monitoring.
6. [Testing, Cost Estimation & Demo](5.6-testing-cost-demo/) — End-to-end validation, Sydney cost estimation (calculator.aws), live web link, and demo video.
7. [Clean up](5.7-cleanup/) — Safe post-evaluation teardown order (including QuickSight unsubscribe).
