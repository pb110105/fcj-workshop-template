---
title: "Historical Data Processing"
date: 2026-12-15
weight: 2
chapter: false
pre: " <b> 5.3.2. </b> "
---

In this section, you will run three scripts in sequence to clean OpenAQ data, join weather data, and calculate historical AQI from PM2.5 and PM10.

#### 1. Prepare to Run

Open PowerShell at the project root directory:

```powershell
cd C:\Users\DELL\Downloads\urban-aqi-weather-lakehouse-aws
```

{{% notice note %}}
Replace the path above with your project location. Ensure that the Python environment and input data have been prepared as described in section 5.3.1.
{{% /notice %}}

#### 2. Clean OpenAQ Data

Run the historical data processing script:

```powershell
.\02-etl-dq\.venv\Scripts\python.exe .\02-etl-dq\src\process_history.py
```

The script validates and cleans the input data, then exports valid data, rejected records, and a data quality report.

Check the output files in `02-etl-dq/history_all_local/`:

- `openaq_clean.parquet`: Cleaned data.
- `quality_summary.json`: Data quality report.
- `openaq_quarantine.jsonl`: Records rejected during processing.

![Historical data cleaning results](/fcj-workshop-template/images/5-Workshop/5.3-ETL-Data-Quality/process-history.png)

#### 3. Join Weather Data

After the cleaning step is complete, run:

```powershell
.\02-etl-dq\.venv\Scripts\python.exe .\02-etl-dq\src\join_history_weather.py
```

The script joins air quality data with weather data by station and observation time.

The output files include:

- `openaq_weather_joined.parquet`: Air quality data joined with weather data.
- `join_quality_summary.json`: Data joining report.

![Weather data joining results](/fcj-workshop-template/images/5-Workshop/5.3-ETL-Data-Quality/join-history-weather.png)

#### 4. Calculate Historical AQI

Run the script to calculate AQI from PM2.5 and PM10 data:

```powershell
.\02-etl-dq\.venv\Scripts\python.exe .\02-etl-dq\src\calculate_history_pm_aqi.py
```

The script aggregates data by day and calculates AQI according to the data requirements defined in the source code.

The output files include:

- `openaq_pm_daily_aqi.parquet`: Daily AQI results.
- `pm_aqi_quality_summary.json`: Data quality and AQI calculation report.

![Historical AQI calculation results](/fcj-workshop-template/images/5-Workshop/5.3-ETL-Data-Quality/calculate-history-aqi.png)

#### 5. Check the Results

List the output files:

```powershell
Get-ChildItem .\02-etl-dq\history_all_local -File |
    Select-Object Name, Length |
    Format-Table -AutoSize
```

Read the reports to check record counts and processing results:

```powershell
Get-Content .\02-etl-dq\history_all_local\quality_summary.json
Get-Content .\02-etl-dq\history_all_local\join_quality_summary.json
Get-Content .\02-etl-dq\history_all_local\pm_aqi_quality_summary.json
```

![Historical data processing output files](/fcj-workshop-template/images/5-Workshop/5.3-ETL-Data-Quality/history-output.png)

{{% notice note %}}
The steps above run on your local computer and save the results locally. To view the results in Amazon S3, upload the output files to the bucket.
{{% /notice %}}