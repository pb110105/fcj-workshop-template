---
title: "Testing, Live Demo & Clean-up"
date: 2026-12-15
weight: 5
chapter: false
pre: " <b> 5.4.5. </b> "
---

## 1. Unit Testing Query Lambda

The module `03-api-web/tests/test_query_lambda.py` validates core Query Lambda logic offline using mock DynamoDB resources:

```powershell
python -m unittest 03-api-web/tests/test_query_lambda.py -v
```

Covered test scenarios:
* **`test_classify_aqi_us_epa_all_levels`:** Verifies all 6 US EPA thresholds (`0–50`, `51–100`, `101–150`, `151–200`, `201–300`, `301+`) plus `None`, negative, and boolean edge cases.
* **`test_get_city_v1_and_v2_decimal_and_null_safe`:** Confirms REST API v1 and HTTP API v2 event compatibility, `Decimal` to `int`/`float` conversion, safe `None` handling for missing pollutants, and ascending 24-hour capping.
* **`test_get_all_cities_and_missing_query_param`:** Ensures `city=all` (or omitted `city`) returns cities in canonical order.
* **`test_options_cors_preflight`, `test_invalid_city_returns_400`, `test_missing_city_data_returns_404`:** Validates CORS preflight headers and `400`/`404` error handling.

---

## 2. End-to-End Integration & Live HTTPS Demo

Once Member 1 (Ingestion) and Member 2 (ETL Worker) connected to `aqi_city`, the table stored **10 live items (~28.5 KB)** refreshed hourly. On the live CloudFront dashboard (`https://d3jno4jzd8ctqc.cloudfront.net`):

* **Measured Query Lambda execution time:** **`14.18 ms`** (well below our `< 50 ms` target), with **`208 ms`** total end-to-end load time.
* **Live KPI & Weather Panel:** Displays US EPA AQI status (`117 - Kém` in Hanoi at `06:29 15-12`, `updated_at: 09:51 15-12`), health recommendations, null-safe pollutant cards (`--` when a station lacks a sensor), and Open-Meteo meteorological metrics (`17.1 °C`, `86%` humidity, `9.4 km/h` wind).

![Live Web Dashboard - Current AQI KPI and Weather](/images/5-Workshop/5.4-Api-Web/website-1-kpi.png)

* **24-Hour AQI Trend Chart (Chart.js):** Plots 24 hourly timestamps in `UTC+7` with color-coded points matching US EPA categories and interactive hover tooltips.

![Live Web Dashboard - 24-Hour AQI Trend Chart](/images/5-Workshop/5.4-Api-Web/website-2-chart24h.png)

* **5-City Comparison Table & US EPA Legend:** Lets residents compare Hanoi, Ho Chi Minh City, Da Nang, Hai Phong, and Can Tho side by side and click any row to inspect its 24-hour chart.

![Live Web Dashboard - 5-City Comparison and US EPA Scale](/images/5-Workshop/5.4-Api-Web/website-3-comparison.png)

---

## 3. Resource Clean-up Order (Member 3)

After final grading and demonstration, delete Serving Layer resources in this exact sequence to avoid lingering charges or dependency errors:

1. **Amazon CloudFront:** Open the distribution → click **Disable** → wait until status becomes `Disabled` → click **Delete** (also remove the created OAC under **Origin access**).
2. **Amazon API Gateway:** Select `urban-aqi-public-api` → **Delete**.
3. **AWS Lambda:** Open `urban-aqi-query-lambda` → **Actions → Delete function**.
4. **Amazon S3 (Web Bucket):** Open `urban-aqi-web-<account-id>` → click **Empty** (confirm *permanently delete*) → click **Delete**.
5. **Amazon DynamoDB:** Open `aqi_city` → click **Delete** (confirm deletion).
6. **Amazon CloudWatch Logs & IAM:** Delete log group `/aws/lambda/urban-aqi-query-lambda` and IAM Role `urban-aqi-query-lambda-role`.
