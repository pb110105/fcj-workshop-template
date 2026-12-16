---
title: "CloudWatch Monitoring"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 5.5.3. </b> "
---

Amazon CloudWatch provides centralized monitoring (Metrics, Logs, Alarms, and Dashboards) to track the real-time operational health of every AWS resource in the pipeline.

## 1. Import the Unified CloudWatch Dashboard

{{% notice note %}}
**Why use a unified CloudWatch Dashboard?** Instead of inspecting Lambda, SQS, SNS, API Gateway, and DynamoDB separately, consolidating all 9 health panels across all 4 project tracks onto a single screen reveals processing errors or queue backlogs immediately. AWS Always Free includes 3 custom dashboards (up to 50 metrics each) and 10 standard alarms per month.
{{% /notice %}}

1. Open **Amazon CloudWatch → Dashboards → Create dashboard** in **Asia Pacific (Sydney) — ap-southeast-2**, name it **urban-aqi-pj-dashboard**, and cancel the initial widget prompt.
2. In the top-right corner, open **Actions → View/edit source**, paste 04-analytics-ops/monitoring/cloudwatch-dashboard.json (1 header banner + 9 symmetric 3×3 panels), click **Update**, and **Save**.
3. Switch the time selector to Vietnam local time (**Local timezone — UTC+07:00**), click **Apply**, and **Save**.

The 9 panels are organized into 3 clean rows:
* **Row 1 — Compute (4 Lambda Functions):** Invocations, Errors, and average Execution Time across Ingestion, ETL Worker, Gold Daily, and Query API.
* **Row 2 — Messaging & Data Quality:** Message traffic on the main SQS queue, Dead-Letter Queue alarm status (urban-aqi-ingestion-dlq-alarm), and Data Quality email alerts on Amazon SNS (displays No data available during clean windows because CloudWatch only records points when SNS publishes an alert).
* **Row 3 — Public API & Hot Storage:** Request count, 4XX/5XX errors, and response latency on REST API Gateway, alongside read/write capacity and latency on DynamoDB table aqi_city.

## 2. Operational Verification (12-Hour & 1-Day Views)

Inspecting the dashboard across both **12-hour (12h)** and **1-day (1d)** windows in Vietnam time confirms all 4 Lambda functions operate stably with zero errors (**Errors = 0**), the DLQ alarm remains **OK**, and both API Gateway and DynamoDB respond normally.

![CloudWatch Dashboard urban-aqi-pj-dashboard — 12-hour view (UTC+07:00)](/fcj-workshop-template/images/5-Workshop/5.5-Analytics-ops/07-cloudwatch-dashboard-12h.png)

![CloudWatch Dashboard urban-aqi-pj-dashboard — 1-day view (UTC+07:00)](/fcj-workshop-template/images/5-Workshop/5.5-Analytics-ops/07b-cloudwatch-dashboard-1d.png)

*Note: The dead-letter queue alarm (`urban-aqi-ingestion-dlq-alarm`) is provisioned via Terraform in Section 5.2.3, and cost guardrails (AWS Budgets & FinOps) are centrally managed on the Management Account in Section 5.4.6.*
