---
title: "Athena & Gold Star Schema"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 5.5.1. </b> "
---

## 1. Configure the Query Result Location

Amazon Athena queries Parquet files directly on Amazon S3 without storing data internally, so it requires an S3 output prefix for temporary CSV query results.

1. Open the AWS Management Console and switch to **Asia Pacific (Sydney) — ap-southeast-2**.
2. Navigate to **Amazon Athena → Query editor → Settings → Manage**.
3. Set **Location of query result** to s3://urban-aqi-weather-lakehouse-<AWS_ACCOUNT_ID>/athena-results/ and click **Save**.

![Amazon Athena query result location settings](/fcj-workshop-tempplate/images/5-Workshop/5.5-Analytics-ops/01-athena-settings.png)

## 2. Create the Database and Source External Tables

{{% notice info %}}
**What are External Tables & Partition Projection?** An External Table in Amazon Athena stores only table metadata pointing to existing S3 files without duplicating data. Instead of running an AWS Glue Crawler (which incurs DPU charges on every scan), **Partition Projection** lets Athena compute city=/date= folder paths automatically from predefined rules—faster and completely free.
{{% /notice %}}

1. Open the **Editor** tab in Amazon Athena and create the logical database **urban_aqi_lakehouse**.
2. Execute the external table declarations in 04-analytics-ops/athena/01_create_tables.sql to read the clean Silver and Gold datasets from Part 2:
   * **silver_aqi_weather:** Reads hourly air quality and weather records across 5 cities (from AQICN and Open-Meteo). Enables **Partition Projection** by city and date with a +1 day upper bound (NOW+1DAYS) so current-day partitions are never truncated by UTC lagging 7 hours behind Vietnam time.
   * **gold_city_daily_summary:** Reads the nightly 5-city summary written at 00:15 VN time by urban-aqi-gold.
   * **silver_openaq_weather_history:** Reads the full 2024–2026 historical dataset joined with weather (pointing directly to all/ covering 31 Hanoi and 2 Ho Chi Minh City stations to avoid double-counting).
   * **silver_openaq_pm_daily_aqi:** Reads daily US EPA PM2.5 and PM10 subindices.

{{% notice warning %}}
**Parquet Schema Mapping Note (HIVE_BAD_DATA Prevention):** When daily air quality and weather summaries are combined via an outer join in Python/Pandas, dates without weather observations cause **weather_observation_count** to be stored as DOUBLE while **aqi_observation_count** remains BIGINT. Explicitly matching both types in the Athena External Table definition ensures stable Parquet reads without HIVE_BAD_DATA errors.
{{% /notice %}}

![Athena database urban_aqi_lakehouse and created tables](/fcj-workshop-tempplate/images/5-Workshop/5.5-Analytics-ops/01b-athena-tables.png)

## 3. Build the Physical Gold Star Schema (5 Dim, 3 Fact)

{{% notice tip %}}
**What are Snappy Parquet & Athena CTAS?** Apache Parquet is a columnar storage format paired with fast Snappy compression, reducing storage footprint and allowing Athena to read only the columns needed by a query. **CTAS** (CREATE TABLE AS SELECT) creates a table while materializing query results as physical Parquet files on S3—avoiding logical Views that would re-scan 2.1M+ raw Silver rows on every dashboard filter.
{{% /notice %}}

Clean Silver data spans 3 distinct granularities (hourly per sensor, 24h-validated daily per pollutant, and daily per city) and 2 different units (physical µg/m³ concentration vs. AQI index), so it cannot be merged into a single flat table. We materialize 8 physical **Snappy-compressed Parquet** tables at s3://urban-aqi-weather-lakehouse-<AWS_ACCOUNT_ID>/gold/star_schema/, keeping a clean storage boundary that never overwrites Part 2 outputs.

![Gold Star Schema ERD (5 Dim + 3 Fact)](/fcj-workshop-tempplate/images/2-Proposal/gold-star-schema.png)

1. Run the 5 **Dimension** CTAS queries in 04-analytics-ops/athena/02_build_gold_star_schema.sql first:
   * **dim_city:** 5 Vietnamese cities (Hanoi, Ho Chi Minh City, Da Nang, Hai Phong, Can Tho) with Vietnamese/English names, North/Central/South region, and center coordinates.
   * **dim_date:** 1,096 calendar days (2024-01-01 to 2026-12-31) with quarter, month, day of week, weekend flag, and Vietnam climate season (Dry/Winter Nov–Apr, Rainy/Summer May–Oct), cast explicitly to DATE for Athena v3 Parquet compatibility.
   * **dim_time_slot:** 24 hourly slots (0–23h) with period labels and rush-hour flags (7–9 AM and 5–7 PM).
   * **dim_aqi_category:** 6 latest US EPA air quality tiers with HEX color codes and health advisories.
   * **dim_station:** 41 deduplicated monitoring stations combined from OpenAQ historical and AQICN hourly sources.
2. Run the 3 **Fact** CTAS queries sequentially:
   * **fact_history_pm25_weather:** Hourly PM2.5 records (476,716 rows) with 6 weather variables, 4 wind speed buckets, and 3 rain states, partitioned by city_code.
   * **fact_history_pm_daily_aqi:** Daily PM2.5 and PM10 AQI subindices (10,862 rows), filtered strictly to 24-hour validated days (status = PASS).
   * **fact_daily_city_summary:** Daily 5-city summary (12+ rows) linked with city, date, and AQI category keys.
3. Run the row-count verification query across all 8 Gold tables and inspect the materialized Parquet folders on S3.

![Row counts across all 8 Gold Star Schema tables in Athena](/fcj-workshop-tempplate/images/5-Workshop/5.5-Analytics-ops/02-athena-star-schema-counts.png)

![Materialized Parquet folders under s3://.../gold/star_schema/](/fcj-workshop-tempplate/images/5-Workshop/5.5-Analytics-ops/03-s3-gold-star-schema.png)
