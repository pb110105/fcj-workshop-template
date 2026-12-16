---
title: "Clean up"
date: 2024-01-01
weight: 7
chapter: false
pre: " <b> 5.7. </b> "
---

> **Important:** Keep all live AWS resources running until grading and demo verification are complete. Only execute this teardown sequence afterward to avoid recurring charges — **especially Amazon QuickSight** ($24/month for Author or $40/month for Author Pro).

1. **Unsubscribe from Amazon QuickSight (highest priority):**
   * Open **Manage Quick / Manage QuickSight → Account settings → Manage**.
   * Turn **Account termination protection** OFF.
   * Type confirm and click **Unsubscribe**.
2. **Delete the CloudWatch Dashboard:**
   * Open **CloudWatch → Dashboards** in ap-southeast-2, select urban-aqi-pj-dashboard, and click **Delete**.
3. **Drop the Athena Database and S3 Gold Star Schema outputs:**
   ```sql
   DROP DATABASE IF EXISTS urban_aqi_lakehouse CASCADE;
   ```
   Remove gold/star_schema/ and athena-results/ in bucket urban-aqi-weather-lakehouse-<AWS_ACCOUNT_ID> (or let Part 1's terraform destroy remove the bucket since force_destroy = true is configured).
4. **Tear down Parts 3, 2, and 1 in reverse order:**
   * Remove CloudFront distribution, S3 web bucket, API Gateway (urban-aqi-public-api), Query Lambda, and DynamoDB table aqi_city (Part 3).
   * Run terraform destroy inside 02-etl-dq/terraform/ (Part 2).
   * Run terraform destroy inside 00-infrastructure/ (Part 1).
