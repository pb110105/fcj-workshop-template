---
title: "QuickSight BI Dashboard"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 5.5.2. </b> "
---

Amazon QuickSight is AWS's serverless Business Intelligence (BI) service used to build interactive dashboards directly on top of the Data Lakehouse.

## 1. Authorize Athena and S3 Access

Before connecting datasets, the **Amazon QuickSight** user in **Asia Pacific (Sydney) — ap-southeast-2** must be granted access by the account administrator and authorized under **Manage QuickSight → Security & permissions** to query **Amazon Athena**, read from the shared S3 bucket (**urban-aqi-weather-lakehouse-<AWS_ACCOUNT_ID>**), and write temporary query results to athena-results/.

## 2. Create the Data Source and Three SPICE Datasets

{{% notice info %}}
**What is SPICE?** SPICE (Super-fast, Parallel, In-memory Calculation Engine) is QuickSight's in-memory calculation cache. Instead of sending a new SQL query to Amazon Athena every time a user clicks a filter (which adds latency and S3 scan costs), QuickSight loads the datasets into SPICE so filtering, slicing, and KPI updates respond almost instantaneously.
{{% /notice %}}

1. Open **Data → Data Sources → Create data source**, choose **Athena**, name the data source **Athena - Urban AQI** (**[ primary ]** workgroup), click **Validate connection** to verify connectivity (SSL enabled), and click **Create data source**.

![Creating Athena - Urban AQI data source and validating connection in QuickSight](/fcj-workshop-tempplate/images/5-Workshop/5.5-Analytics-ops/04b2-quicksight-datasource.png)

2. Switch to **Datasets → Create dataset**, choose the **Athena - Urban AQI** data source just created, and click **Select**.

![QuickSight Datasets overview and Create dataset button](/fcj-workshop-tempplate/images/5-Workshop/5.5-Analytics-ops/04c1-quicksight-datasets-list.png)

![Selecting Athena - Urban AQI data source to create a dataset](/fcj-workshop-tempplate/images/5-Workshop/5.5-Analytics-ops/04c2-quicksight-select-datasource.png)

3. In the **Choose your table** dialog, keep the default Catalog **AwsDataCatalog** (the AWS Glue metadata catalog storing the Athena tables created earlier) and select Database **urban_aqi_lakehouse**. QuickSight offers two options here: pick an existing single table directly from the list, or click **Use custom SQL** to write a custom query. We choose **Use custom SQL** (to join multiple Fact/Dim tables, derive helper columns, standardize all column names into clear English, and align filter keys City, Station, Season, Date for **Cross-dataset filtering**) to create three separate SPICE datasets:
   * **Hourly PM2.5 and Weather:** Joins hourly PM2.5 records with all dimensions, pre-bucketing 4 wind speed levels (Calm to Strong) and 3 rainfall levels (No Rain, Light Rain, Heavy Rain).
   * **Daily EPA AQI Tiers:** Reads validated 24-hour daily AQI tiers and adds binary flags for Clean Air Day (AQI <= 50) and Unhealthy Day (AQI > 100) for KPI percentages.
   * **Daily 5 Cities AQI:** Reads directly from gold_city_daily_summary and casts dates directly to DATE instead of relying on a static calendar bound, ensuring daily tracking continues automatically into future years.

![Selecting urban_aqi_lakehouse database and Use custom SQL in QuickSight](/fcj-workshop-tempplate/images/5-Workshop/5.5-Analytics-ops/04b3-quicksight-choose-table.png)

![Entering Custom SQL query in QuickSight](/fcj-workshop-tempplate/images/5-Workshop/5.5-Analytics-ops/04b4-quicksight-custom-sql.png)

4. After entering the SQL query, click **Edit/Preview data** to inspect the preview or click **Confirm query**. In the **Finish dataset creation** dialog, select **Import to SPICE for quicker analytics** and click **Visualize** to complete dataset creation and jump straight into **Analyses**.

![Selecting Import to SPICE for quicker analytics and clicking Visualize](/fcj-workshop-tempplate/images/5-Workshop/5.5-Analytics-ops/04b5-quicksight-finish-spice.png)

## 3. Configure Automated Incremental Refresh

{{% notice tip %}}
**Why Incremental Refresh, and why only on one dataset?**
* **Incremental vs. Full Refresh:** A **Full Refresh** reloads 100% of rows from scratch into SPICE every night. With **Incremental Refresh**, QuickSight queries and merges only records within the rolling 3-day lookback window into SPICE—keeping nightly updates fast and scalable as daily history accumulates over months and years.
* Here, the team applies **Incremental Refresh** only to the **Daily 5 Cities AQI** dataset, not the other two. **Daily 5 Cities AQI** receives new operational rows every night from the urban-aqi-gold Lambda (00:15 VN), so it needs an automated 00:45 daily refresh. By contrast, **Hourly PM2.5 and Weather** (476,716 rows) and **Daily EPA AQI Tiers** hold static 2024–2026 historical data that never changes daily—scheduling automatic refreshes on them would trigger unnecessary Athena scans, so they use manual refresh (**Refresh now**) only when historical updates or fixes are published.
{{% /notice %}}

1. Open the **Daily 5 Cities AQI** dataset, switch to the **Refresh** tab (showing active schedules and run history), and click **Add new schedule**.

![Refresh tab in Daily 5 Cities AQI showing schedule and execution history](/fcj-workshop-tempplate/images/5-Workshop/5.5-Analytics-ops/04c-quicksight-datasets.png)

2. In **Create a refresh schedule**, select **Incremental refresh**, set Timezone to **UTC+07:00** (Asia/Ho_Chi_Minh), Start time to **00:45** (30 minutes after urban-aqi-gold completes at 00:15), and Frequency to **Daily**. Click the **Configure incremental refresh** button that appears.

![Create a refresh schedule dialog selecting Incremental refresh](/fcj-workshop-tempplate/images/5-Workshop/5.5-Analytics-ops/04c3-quicksight-schedule-modal.png)

3. In **Configure incremental refresh**, set **Date column** to **Date**, **Window size (number)** to **3**, and **Window size (unit)** to **Day**, then click **Continue** and **Save**.

![Configuring Date column and 3-Day window in Configure incremental refresh](/fcj-workshop-tempplate/images/5-Workshop/5.5-Analytics-ops/04c4-quicksight-config-incremental.png)

4. Keep the two 2024–2026 historical datasets (**Hourly PM2.5 and Weather** and **Daily EPA AQI Tiers**) on manual refresh (**Refresh now**).

## 4. Design the Two-Sheet Dashboard

### Creating the Analysis and Adding All 3 SPICE Datasets

1. Open **Analyses** and click **Create analysis**.

![Analyses overview and Create analysis button](/fcj-workshop-tempplate/images/5-Workshop/5.5-Analytics-ops/04d1-quicksight-analyses.png)

2. Select one initial dataset (QuickSight allows selecting only one dataset on initial creation) and click **Select**.

![Selecting the initial dataset in Create Analysis](/fcj-workshop-tempplate/images/5-Workshop/5.5-Analytics-ops/04d2-quicksight-create-analysis.png)

3. Inside the analysis workspace, open the **Data** dropdown at the top-left and click **Add data** to attach the remaining two datasets.

![Opening the Data dropdown and clicking Add data inside the analysis](/fcj-workshop-tempplate/images/5-Workshop/5.5-Analytics-ops/04d3-quicksight-add-data-menu.png)

4. Select the dataset to add (e.g., **Daily EPA AQI Tiers**) and click **Select**. In **Manage data**, click **Add data** to add the selected dataset (repeat for the third dataset, **Hourly PM2.5 and Weather**), then apply the **Rainier** theme for clean card contrast.

![Selecting an additional dataset to add to the analysis](/fcj-workshop-tempplate/images/5-Workshop/5.5-Analytics-ops/04d4-quicksight-add-data-select.png)

![Manage data dialog confirming added datasets and Add data button](/fcj-workshop-tempplate/images/5-Workshop/5.5-Analytics-ops/04d5-quicksight-manage-data.png)

The dashboard is organized into two independent sheets:

### Sheet 1 — Historical PM2.5 Analysis (2024–2026)
Long-term historical analysis across **33 stations** (**31 in Hanoi and 2 in Ho Chi Minh City** — the two project cities with historical OpenAQ station data), powered by **Hourly PM2.5 and Weather** and **Daily EPA AQI Tiers**.

![QuickSight Dashboard — Historical Analytics Sheet](/fcj-workshop-tempplate/images/5-Workshop/5.5-Analytics-ops/05-quicksight-sheet1.png)

* **Key Interactions & Visuals:** Cross-dataset filters (City, Station, Season, Date) paired with a **ViewBy** parameter (truncDate) switching across Year/Month/Week/Day; 4 KPI cards; PM2.5 trend line with WHO (15 µg/m³) & US EPA (35.4 µg/m³) reference lines; 5-tier US EPA Donut chart across 6,098 validated 24h station-days; top polluted stations ranking; and wind speed & rainfall impact charts.
* **Key Insights:** In Hanoi, Dry/Winter PM2.5 (47.12–47.19 µg/m³) is ~**1.6× higher** than Rainy/Summer (29.51–30.08 µg/m³) and ~**10 µg/m³** higher than Ho Chi Minh City; weekday and weekend averages are nearly identical (indicating strong regional meteorological influence), while stronger winds and heavy rain clearly reduce PM2.5.

### Sheet 2 — 5-City Daily Air Quality Tracker
Cumulative daily air quality tracking across all **5 cities** from **2026-12-07** onward using **Daily 5 Cities AQI** (auto-refreshed nightly at 00:45, complementing Part 3's rolling 24-hour citizen web app).

![QuickSight Dashboard — Live 5-City Daily Operations Sheet](/fcj-workshop-tempplate/images/5-Workshop/5.5-Analytics-ops/06-quicksight-sheet2.png)

* **Key Interactions & Visuals:** Date and cascading **Region → City** filters; 4 pure-AQI KPI cards; 5-city trend line with Good (50) & Sensitive (100) reference lines; Min/Avg/Max volatility chart; North–Central–South regional comparison; and a conditionally formatted **Daily AQI Scorecard**.
* **Early Observation:** Even in the initial multi-day window, the tracker clearly distinguishes Good-tier cities (Da Nang steady around 37–40) from Moderate cities (Hai Phong, Can Tho) and cities spiking past 90–120 (Hanoi, Ho Chi Minh City).

## 5. Publish the Dashboard

Once layout and cross-dataset interactions are verified on both sheets, click **Publish** in the top-right corner and name the dashboard **Urban AQI & Weather BI Dashboard**.
