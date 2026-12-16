---
title: "Part 4: Gold Star Schema, QuickSight & Operations"
date: 2024-01-01
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
---

After historical data (2024–2026) and hourly streams are cleaned, validated, and stored as Parquet files on Amazon S3 in the previous sections, Part 4 covers the analytics, BI, and operational monitoring flow shown below:

![Part 4 Architecture: S3 Lakehouse, Athena, QuickSight, CloudWatch & AWS Budgets](/fcj-workshop-template/images/5-Workshop/5.5-Analytics-ops/00-part4-architecture.png)

This section covers three sub-parts:

1. [Amazon Athena & Gold Star Schema](5.5.1-athena-star-schema/) — Defining 4 source External Tables (with Partition Projection) and materializing a physical **Gold Star Schema** (5 Dimension tables and 3 Fact tables) as Snappy Parquet files on S3.
2. [Amazon QuickSight BI Dashboard](5.5.2-quicksight-bi/) — Connecting QuickSight SPICE to the Gold layer, configuring nightly Incremental Refresh at 00:45 VN time, and building the 2-sheet dashboard.
3. [CloudWatch Monitoring](5.5.3-cloudwatch-budgets/) — Importing the 9-panel CloudWatch Dashboard (urban-aqi-pj-dashboard) for unified operations monitoring in Vietnam time.

> **Region Note:** All resources in this section are deployed in **Asia Pacific (Sydney) — ap-southeast-2** using the shared bucket urban-aqi-weather-lakehouse-<AWS_ACCOUNT_ID>. Do not modify Terraform stacks in Part 1 (00-infrastructure/) or Part 2 (02-etl-dq/terraform/).
