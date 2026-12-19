---
title: "Testing, Cost & Demo"
date: 2026-12-16
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

## 1. End-to-End Validation Checklist

1. **Live Ingestion & ETL Test:** Invoke urban-aqi-ingestion-lambda via the AWS Console **Test** tab (statusCode: 200 for 5 cities). Verify a new .parquet file appears in S3 silver/aqi_weather/city=hochiminh/date=<today>/ and DynamoDB table aqi_city updates CURRENT and HISTORY_24H.
2. **Data Quality Gate & SNS Alert Test:** Send an invalid JSON payload (02-etl-dq/sample_invalid.json, e.g., pm25 = -999) to SQS urban-aqi-ingestion-queue. Verify it is **not** written to silver/aqi_weather/, a FAIL report is written to reports/data_quality/, and an email alert (Urban AQI - Data Quality FAIL) arrives via SNS urban-aqi-data-quality-alerts.
3. **Public Web & REST API Test:** Open https://d3jno4jzd8ctqc.cloudfront.net, switch across all 5 cities, and test GET /aqi?city=hochiminh on API Gateway urban-aqi-public-api.
4. **Athena, QuickSight & CloudWatch Verification:** Run the 8-table row count query in Athena, test interactive filters (City, Season, View By) on QuickSight, and confirm Errors = 0 and OK DLQ alarm status on CloudWatch Dashboard urban-aqi-pj-dashboard.

## 2. Cost Estimation & Optimization (ap-southeast-2 Sydney)

Verified against official AWS pricing in **Asia Pacific (Sydney) (ap-southeast-2)** and [AWS Pricing Calculator](https://calculator.aws/):

| AWS Service | Monthly Usage (5 Cities) | Free Tier / Sydney Unit Price | Est. Cost / Month |
|---|---|---|---|
| **Amazon S3 (Standard)** | ~1 GB storage + ~10,000 PUT/GET | $0.025/GB; PUT $0.0055/1k; GET $0.00044/1k | $0.03 – $0.08 |
| **AWS Lambda (4 functions)** | ~10,000 invocations (~6,000 GB-s) | Always Free: 1M requests + 400,000 GB-s/mo | $0.00 |
| **EventBridge Scheduler** | 750 triggers (720 hourly + 30 daily) | Always Free: 14M invocations/mo | $0.00 |
| **Amazon SQS (Main + DLQ)** | ~150,000 – 250,000 requests (incl. Lambda polling) | Always Free: 1M requests/mo | $0.00 |
| **SSM Parameter Store & SNS** | 1 Standard parameter + < 50 emails | Always Free: Standard params + 1,000 emails/mo | $0.00 |
| **Amazon DynamoDB (On-Demand)** | < 10 MB, ~10,000 reads + 5,000 writes | 25 GB Always Free; $0.71/1M WRU, $0.1425/1M RRU | < $0.01 |
| **Amazon API Gateway (REST)** | ~5,000 requests (no cache) | 1M/mo free first 12 months, else $3.50/1M | $0.00 – $0.02 |
| **Amazon CloudFront (OAC)** | < 5 GB transfer + < 50,000 HTTPS | Always Free: 1 TB + 10M requests/mo | $0.00 |
| **Amazon Athena** | ~200 queries (~2–4 GB billed) | $5.00/TB scanned (10 MB min/query; DDL free) | $0.01 – $0.02 |
| **CloudWatch & AWS Budgets** | 1 dashboard, 1 alarm, 7-day logs, 2 budgets | Always Free: 3 dashboards, 10 alarms, 5 GB logs | $0.00 |
| **Core Infrastructure Subtotal (12 services)** | **Full pipeline, API, Web, Athena & monitoring** | | **~$0.05 – $0.13** |
| **Amazon QuickSight / AWS Quick** | 1 Author + 10 GB SPICE (or Author Pro) | $24.00/mo (Author) / $40.00/mo (Author Pro) | $24.00 – $40.00 |
| **TOTAL SYSTEM ESTIMATE** | | | **~$24.05 – $40.13** |

**Cost Optimization Strategies Applied:**
* No VPC NAT Gateway (~$32/month saved) and no AWS Glue Crawler (Partition Projection used on Athena instead).
* API Gateway caching disabled and S3 stored in Snappy-compressed Parquet to minimize Athena scan volume.

### Actual Billing Verification (AWS Billing — as of Dec 17, 2026)

Actual charges recorded in **AWS Billing and Cost Management** as of **December 17, 2026** after running all 4 stages live in `ap-southeast-2` (Sydney) confirm a **total pre-tax bill of `$0.00` (USD 0.00)** *(note: metered usage continues to accrue daily while resources remain active)*:

* **Amazon S3:** `14,919` PUT/LIST requests (`$0.08`) + `22,359` GET requests (`$0.01`) + `0.029 GB-Month` storage = **`$0.09`** pre-credit, fully covered by AWS Free Tier Credit → **`$0.00`**.
* **AWS Lambda:** `1,847` invocations (`2,857.38 GB-seconds`) → **`$0.00`** (Always Free).
* **Amazon SQS & SNS:** `84,295` SQS requests + `65` SNS alert emails → **`$0.00`** (Always Free).
* **Amazon EventBridge & CloudWatch:** `239` scheduled invocations, `1` Dashboard, `1` Alarm, `0.001 GB` logs → **`$0.00`** (Always Free).
* **Amazon DynamoDB, API Gateway & CloudFront:** `2,389` RRUs + `5,961` WRUs, `381` API requests, `164` CloudFront requests → **`$0.00`**.
* **Amazon Athena & Glue Data Catalog:** Only **`0.001 TB` (~1 GB)** scanned in Athena and `668` Glue Catalog requests → **`$0.00`**.
* **Amazon QuickSight (as of Dec 17, 2026 — ~7 days / `0.231` months):** `QuickSuite-Index` (`0.058 GB-Month` at the 0.25 GB minimum tier) shows **`$0.29`** pre-discount and **continues accruing daily** (~`$0.04/day` in `GB-Month`), but is 100% offset by the **Bundled discount (`-$0.29`)** and the **30-day Free Trial** → **`$0.00`** net payable *(monitored daily on AWS Billing and scheduled for Unsubscribe immediately post-grading)*.

## 3. Live Production & Demo

* **Live Public Web App:** <https://d3jno4jzd8ctqc.cloudfront.net>
* **End-to-End Demo Video:** <https://www.youtube.com/watch?v=l-N-rnUIaPk>
