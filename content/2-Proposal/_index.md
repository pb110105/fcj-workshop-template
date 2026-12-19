---
title: "Proposal"
date: 2026-12-16
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# Serverless Urban Air Quality (AQI) & Weather Data Lakehouse
## A Unified AWS Serverless Solution for Multi-City Air Quality Monitoring & Analytics

### 1. Executive Summary
The **Serverless Urban Air Quality (AQI) & Weather Data Lakehouse** is built in the **Asia Pacific (Sydney) — ap-southeast-2** region to collect, validate, store, and analyze air quality and weather data across **5 major cities in Vietnam**: Hanoi, Ho Chi Minh City, Da Nang, Hai Phong, and Can Tho. The platform combines multi-year historical data (2024–2026) from OpenAQ and Open-Meteo with hourly updates from AQICN and Open-Meteo Forecast. Using a 100% AWS Serverless Medallion architecture, it provides fast public AQI lookups for citizens via CloudFront and API Gateway, while enabling multi-year historical and weather-correlation analytics for analysts via Amazon Athena (Gold Star Schema) and Amazon QuickSight.

### 2. Problem Statement

#### What’s the Problem?
Urban air quality and weather data in Vietnam come from separate public sources (OpenAQ, AQICN, Open-Meteo) with inconsistent formats, missing values, and different update schedules. Combining multi-year historical datasets with hourly updates manually is error-prone, while running 24/7 servers just for hourly polling creates unnecessary fixed costs. In addition, serving real-time AQI on a public website and running multi-year BI analytics require two very different storage and query patterns.

#### The Solution
The platform uses a decoupled **AWS Serverless Medallion Data Lakehouse** organized into Bronze, Silver, and Gold layers:
* **Real-Time & 24-Hour Web Path:** Every hour, Amazon EventBridge triggers the Ingestion Lambda (which reads the API key securely from SSM Parameter Store) to fetch AQI and weather data for all 5 cities and push raw JSON into Amazon SQS. The Worker Lambda validates each message through a Data Quality Gate—saving raw payloads to `bronze/worker_messages/`, writing `FAIL` reports to `reports/data_quality/`, sending email alerts via Amazon SNS, and routing failed messages to the SQS DLQ—while writing clean records to S3 Silver (Parquet) and updating the latest 24-hour records in Amazon DynamoDB for instant queries via API Gateway and a static CloudFront + S3 website.
* **Historical & BI Analytics Path:** Historical 2024–2026 datasets from OpenAQ and Open-Meteo are uploaded to S3 Bronze and processed into Silver. Every day at 00:15 (Vietnam time), EventBridge triggers the Gold Lambda to aggregate 5-city daily summaries into S3 Gold. Amazon Athena (using Partition Projection instead of paid Glue Crawlers) builds the physical **Gold Star Schema (5 Dimensions + 3 Facts)**, which feeds a 2-sheet Amazon QuickSight BI Dashboard refreshed automatically at 00:45 daily.

#### Benefits and Return on Investment
The system eliminates manual data collection, catches corrupted upstream data automatically, and separates public web traffic from analytical queries. Because almost all core workloads stay within AWS Always Free tiers, the **12 core infrastructure services cost only $0.05 – $0.13 per month** ($0.60 – $1.56 per year) in Sydney, while Amazon QuickSight ($24.00/month for Author) is only subscribed during active BI authoring and demo evaluation.

### 3. Solution Architecture
The architecture runs entirely in **ap-southeast-2 (Sydney)** and is divided into three clear parts:
1. **Hourly Ingestion & Quality Gate:** EventBridge Scheduler, SSM Parameter Store, Ingestion Lambda, Amazon SQS (Main Queue + Dead-Letter Queue), Worker Lambda, and Amazon SNS.
2. **Medallion Storage, Web Serving & BI Analytics:** Amazon S3 (Bronze, Silver, Gold, Reports — with S3 Lifecycle archiving old data to Glacier), Amazon DynamoDB, Query Lambda, API Gateway, CloudFront + S3 Static Web for End Users, and Gold Lambda, Amazon Athena, and Amazon QuickSight for Analysts.
3. **Monitoring & Cost Control:** Amazon CloudWatch Dashboard (9 panels in a 3×3 grid in Vietnam time, plus a DLQ Alarm) and AWS Budgets.

![Serverless Urban AQI & Weather Data Lakehouse Architecture](/images/2-Proposal/aws-architecture.png)

![Gold Star Schema ERD (5 Dim + 3 Fact)](/images/2-Proposal/gold-star-schema.png)

#### AWS Services Used
* **Amazon EventBridge Scheduler:** Runs the Ingestion Lambda every hour and the Gold Lambda every day at 00:15 VN time.
* **AWS Systems Manager (SSM) Parameter Store:** Stores the AQICN API key securely as an encrypted Standard parameter.
* **AWS Lambda (4 functions):** Ingestion Lambda (fetches APIs), Worker Lambda (cleans data and enforces the Data Quality Gate), Gold Lambda (builds daily 5-city summaries), and Query Lambda (reads DynamoDB and returns 6-tier US EPA health advice).
* **Amazon SQS (Main Queue + DLQ):** Buffers raw JSON messages between ingestion and processing, with a Dead-Letter Queue for failed messages.
* **Amazon SNS:** Sends instant email alerts whenever invalid data fails the Data Quality Gate.
* **Amazon S3:** Stores all Medallion data layers in Snappy-compressed Parquet alongside static website files, with Block Public Access enabled and S3 Lifecycle rules automatically transitioning older Bronze data to Glacier cold storage.
* **Amazon DynamoDB:** Stores current and latest 24-hour AQI data in On-Demand mode for millisecond web responses.
* **Amazon API Gateway & Amazon CloudFront (OAC):** Exposes the REST endpoint GET /aqi?city= and serves the static HTTPS website securely without making S3 public.
* **Amazon Athena:** Queries S3 Parquet directly using Partition Projection and builds the 8-table **Gold Star Schema** via CTAS queries.
* **Amazon QuickSight (SPICE):** Hosts the 2-sheet BI Dashboard with automated nightly Incremental Refresh at 00:45 VN time.
* **Amazon CloudWatch & AWS Budgets:** Monitors all 4 Lambdas, SQS/DLQ, API Gateway, and DynamoDB on a 9-panel dashboard and tracks monthly spending limits.

#### Component Design
* **Data Ingestion:** Historical 2024–2026 OpenAQ and Open-Meteo records are uploaded once to S3 Bronze; ongoing hourly updates are fetched by Ingestion Lambda and queued in SQS.
* **ETL & Data Quality Gate:** Worker Lambda validates schemas and value ranges, stores raw payloads under `bronze/worker_messages/`, writes `FAIL` reports to `reports/data_quality/`, sends SNS alerts, and routes failed messages to SQS DLQ; clean records are written as Snappy Parquet to S3 Silver and synced to DynamoDB.
* **Daily Aggregation & Gold Star Schema:** Gold Lambda aggregates daily city summaries at 00:15 VN; Athena CTAS materializes 5 Dimension tables (dim_date, dim_time_slot, dim_city, dim_station, dim_aqi_category) and 3 Fact tables (fact_history_pm25_weather, fact_history_pm_daily_aqi, fact_daily_city_summary).
* **Web Serving & BI Analytics:** Citizens view live 24-hour AQI on the CloudFront web app via API Gateway and Query Lambda; analysts explore multi-year PM2.5 trends, station rankings, weather impacts, and 5-city scorecards in QuickSight.
* **Monitoring & Cost Governance:** CloudWatch tracks operational health and DLQ alarms, while two AWS Budgets prevent unexpected billing.

### 4. Technical Implementation

#### Implementation Phases
The project is planned and executed collaboratively by the 4-member team across 5 weeks (Weeks 8–12):
1. **Architecture Design & Cost Estimation (Weeks 8–9):** Survey OpenAQ, AQICN, and Open-Meteo APIs; finalize the Sydney Medallion architecture, 4-track team ownership (Ingestion, ETL & DQ Gate, Hot Serving & Web, Analytics & Ops), Gold Star Schema design, and initial cost estimation on the AWS Pricing Calculator.
2. **Core Pipeline & Web Deployment (Weeks 9–10):** Provision core infrastructure using **Terraform (Infrastructure as Code)** including S3 Medallion buckets (with S3 Lifecycle Glacier), SSM Parameter Store, EventBridge schedules, SQS/DLQ, SNS alerts, all 4 Lambda functions, DynamoDB, API Gateway, and the CloudFront OAC static web app; upload 2024–2026 historical batches.
3. **Analytics, BI & Observability Build (Week 10):** Declare Athena External Tables with Partition Projection, materialize the 8 Gold Star Schema tables, publish the 2-sheet QuickSight Dashboard with 00:45 Incremental Refresh, and deploy the 9-panel CloudWatch Dashboard and AWS Budgets.
4. **Security Audit, Cost Reconciliation & Finalization (Weeks 11–12):** Mask Account IDs, audit all team repositories for zero leaked credentials, polish Web and QuickSight UIs, run end-to-end 4-stage integration tests, reconcile actual AWS spending against budgets, record the team demo video, and deploy bilingual documentation.

#### Technical Requirements
* **Data Sources & Standards:** OpenAQ and Open-Meteo (2024–2026 historical), AQICN and Open-Meteo Forecast (hourly), aligned with US EPA 2024+ 6-tier AQI thresholds and Vietnam Time (UTC+07:00).
* **AWS Stack & IaC:** Terraform (IaC for ingestion & ETL), EventBridge, SSM Parameter Store, Lambda (Python 3.12 + AWSSDKPandas), SQS/DLQ, SNS, S3 (Parquet + Snappy + Lifecycle Glacier), DynamoDB On-Demand, API Gateway, CloudFront OAC, Athena v3 (Partition Projection + CTAS), QuickSight (SPICE Custom SQL), and CloudWatch.
* **Security & Cost Controls:** Least-privilege IAM roles per service, zero hardcoded secrets, S3 Block Public Access enabled, and continuous team budget monitoring.

### 5. Timeline & Milestones

#### Project Timeline
* **Pre-Project (Weeks 1–7):** Team members build core AWS fundamentals (IAM, VPC, EC2, S3, RDS, CloudWatch) through First Cloud Journey and AWS Cloud Practitioner Essentials.
* **Capstone Project (Weeks 8–12):**
  * **Week 8:** Team ideation, 5-city scope alignment, 4-track task allocation, and Proposal drafting.
  * **Week 9:** Joint team planning, shared Git repository setup, core infrastructure provisioning, historical data upload, Gold Star Schema & CloudWatch design, and initial cost estimation on AWS Pricing Calculator.
  * **Week 10:** Full deployment across all 4 tracks: Ingestion + SQS/DLQ, ETL Worker + DQ Gate + Gold Lambda, DynamoDB + API Gateway + CloudFront Web, and Athena Gold Star Schema + QuickSight BI + CloudWatch Dashboard.
  * **Week 11:** Team-wide repo security audit, Web & QuickSight UI polish, architecture diagram finalization, actual cost summary & budget reconciliation, and 4-stage end-to-end integration testing.
  * **Week 12:** Bilingual Workshop website deployment, team end-to-end demo recording, FCAJ Portal & FCAJ Submission, and post-grading cleanup.

### 6. Budget Estimation
All estimates are calculated for **Asia Pacific (Sydney) — ap-southeast-2** using the [AWS Pricing Calculator](https://calculator.aws/) and current AWS pricing (including the 50% DynamoDB On-Demand price reduction).

#### Infrastructure Costs
* **Amazon S3 (Standard):** **$0.03 – $0.08/month** (~1 GB storage across Bronze/Silver/Gold/Web and ~10,000 PUT/GET requests; 5 GB free in 12-month Free Tier for new accounts).
* **AWS Lambda (4 functions):** **$0.00/month** (~10,000 invocations and ~6,000 GB-seconds/month; Always Free includes 1,000,000 requests and 400,000 GB-seconds/month).
* **Amazon EventBridge Scheduler:** **$0.00/month** (750 triggers/month: 720 hourly + 30 daily; Always Free includes 14,000,000 triggers/month).
* **Amazon SQS (Main + DLQ):** **$0.00/month** (~150,000 – 250,000 requests/month incl. Lambda polling; Always Free includes 1,000,000 requests/month).
* **SSM Parameter Store & Amazon SNS:** **$0.00/month** (1 Standard parameter and < 50 alert emails/month; both within Always Free limits).
* **Amazon DynamoDB (On-Demand):** **< $0.01/month** (< 10 MB storage, ~10,000 reads + 5,000 writes/month; 25 GB storage is Always Free, and Sydney On-Demand pricing is $0.71/1M writes and $0.1425/1M reads).
* **Amazon API Gateway (REST):** **$0.00 – $0.02/month** (~5,000 requests/month without caching; 1M requests/month free in the first 12 months, otherwise $3.50/1M).
* **Amazon CloudFront (OAC):** **$0.00/month** (< 5 GB transfer and < 50,000 HTTPS requests/month; Always Free includes 1 TB transfer and 10,000,000 requests/month).
* **Amazon Athena:** **$0.01 – $0.02/month** (~200 queries/month, ~2–4 GB billed at the 10 MB/query minimum and $5.00/TB; DDL statements are free).
* **Amazon CloudWatch & AWS Budgets:** **$0.00/month** (1 dashboard, 1 DLQ alarm, 7-day logs, 2 budgets; Always Free includes 3 dashboards, 10 alarms, 5 GB logs, and 2 budgets).
* **Core Infrastructure Subtotal (12 services):** **$0.05 – $0.13/month** (**$0.60 – $1.56/12 months**).
* **Amazon QuickSight / AWS Quick (BI):** **$24.00/month** (1 Author + 10 GB SPICE) or **$40.00/month** (Author Pro with AI/Amazon Q).
* **Total Estimated Cost:** **$24.05 – $24.13/month** (with Author) or **$40.05 – $40.13/month** (with Author Pro). Note that in shared AWS Organizations, the 30-day QuickSight Free Trial applies only once per Payer Account, so QuickSight should be unsubscribed immediately after grading to stop recurring monthly charges.

### 7. Risk Assessment

#### Risk Matrix
* **Upstream API Outages / Invalid Payloads:** Medium impact, medium probability.
* **Parquet Schema Mismatches Across ETL Batches:** Medium impact, medium probability.
* **Unexpected Cost Overruns (QuickSight / Athena):** High impact, low probability.
* **Accidental Credential Exposure on GitHub:** High impact, low probability.

#### Mitigation Strategies
* **Data Quality:** Worker Lambda validates schemas and thresholds, saving raw payloads to `bronze/worker_messages/`, writing `FAIL` reports to `reports/data_quality/`, sending SNS alerts, and routing failed messages to SQS DLQ.
* **Schema Consistency:** Align Athena External Table types (BIGINT vs. DOUBLE) and normalize via CAST in CTAS queries.
* **Cost Control:** Use Snappy Parquet and Partition Projection on Athena, enforce two AWS Budgets ($20 limit and monthly cost budget), and check current spending in AWS Billing and Cost Management on the AWS Console at the start of every work session.
* **Security:** Store API keys in SSM Parameter Store (SecureString), mask Account IDs, and audit all files before pushing.

#### Contingency Plans
* Replay failed SQS messages from the Dead-Letter Queue (DLQ) after resolving upstream or parser issues.
* If AWS Budgets alerts trigger, inspect AWS Billing immediately, pause non-essential ad-hoc Athena queries, and consider shutting down / unsubscribing from Amazon QuickSight right away to stop recurring charges.

### 8. Expected Outcomes

#### Technical Improvements
* Automated serverless ingestion, cleansing, and Gold Star Schema modeling replace manual data processing across 5 Vietnamese cities.
* Clean separation between millisecond web serving (DynamoDB + API Gateway + CloudFront) and low-cost historical analytics (S3 + Athena + QuickSight).

#### Long-Term Value
* A standardized, US EPA 2024+ compliant urban air quality and weather dataset spanning 2024–2026+ ready for further research.
* A reusable serverless Data Lakehouse blueprint that can easily scale to more cities, physical IoT sensors, or future Machine Learning forecasting workloads.
