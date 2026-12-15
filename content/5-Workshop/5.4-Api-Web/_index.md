---
title: "Public API, Web Dashboard & QuickSight Setup"
date: 2026-12-09
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
---

# Serving Layer & BI Enablement: DynamoDB, Public REST API, Static Web & QuickSight Setup

In our **Serverless Urban AQI & Weather Data Lakehouse** architecture, **Section 5.4 (Member 3 - Vu Duc Hoang)** implements the **Serving Layer** on **AWS Region `ap-southeast-2` (Sydney)** so residents can view near real-time air quality and weather readings in under 50ms without scanning raw files in Amazon S3, and sets up **Amazon QuickSight (AWS Quick)** multi-account SCP/IAM permissions and FinOps guardrails for Member 4's BI analytics.

### End-to-End Serving Architecture

```text
  [ETL Worker Lambda (Member 2)]
               |
               |  PutItem (CURRENT + HISTORY_24H)
               v
  [Amazon DynamoDB: aqi_city]  (On-Demand, PK=city, SK=type)
               ^
               |  Query / BatchGetItem (IAM Least Privilege)
               |
  [AWS Lambda: urban-aqi-query-lambda]  (Python 3.12, 256 MB, No VPC)
               ^
               |  Lambda Proxy Integration
               |
  [Amazon API Gateway: urban-aqi-public-api]  (REST API, GET /aqi, Throttling ON, Cache OFF)
               ^
               |  HTTPS Fetch (CORS)
               |
  [Browser] <--- [Amazon CloudFront (OAC)] <--- [Private S3 Bucket: urban-aqi-web]
```

### Cost & Security Design Decisions

* **Amazon DynamoDB On-Demand (`aqi_city`) instead of Athena per page load:** Serving pre-aggregated `CURRENT` and `HISTORY_24H` items gives `< 50 ms` warm Lambda query latency within AWS Always Free limits, avoiding slow S3 scans on every browser refresh.
* **No VPC / No NAT Gateway on Query Lambda:** Keeps the function out of a private VPC (saving ~$35/month in NAT Gateway fees) while enforcing strict **IAM Least Privilege** read-only access scoped to `table/aqi_city`.
* **API Gateway Cache OFF + Throttling ON:** Disables paid API Gateway caching (~$15/month saved) while enabling stage throttling (`Rate: 10 req/s`, `Burst: 20`) to protect against traffic spikes.
* **Private S3 + CloudFront Origin Access Control (OAC), WAF OFF:** Blocks all direct public S3 access while serving the static Chart.js dashboard over HTTPS via CloudFront, keeping WAF disabled to stay within Free Tier limits (~$5–15/month saved).
* **Multi-Account QuickSight SCP & FinOps Guardrails:** Opens only `quicksight:*` on the `us-east-1` control plane in the Organizations SCP while locking down QuickSight S3/Athena access, disabling Pro seats, Pixel-Perfect Reports, SPICE Auto-purchase, and Amazon Q toggles.

### Implementation Steps in Section 5.4

1. [Step 1: Create DynamoDB Table `aqi_city`, Schema Contract & Seed Sample Data](5.4.1-dynamodb/)
2. [Step 2: Create Least-Privilege IAM Role & `urban-aqi-query-lambda`](5.4.2-iam-lambda/)
3. [Step 3: Build Public REST API `GET /aqi` with Amazon API Gateway](5.4.3-api-gateway/)
4. [Step 4: Host Static Web Dashboard on Private S3 + CloudFront (OAC)](5.4.4-s3-cloudfront/)
5. [Step 5: Unit Testing, Live HTTPS Demo Verification & Clean-up Checklist](5.4.5-demo-testing-cleanup/)
6. [Step 6: Multi-Account Amazon QuickSight Setup, IAM Permissions & FinOps Controls](5.4.6-quicksight/)
