---
title : "Historical Batch Ingestion & Data Audit"
date : "2026-12-07"
weight : 1
chapter : false
pre : " <b> 5.2.1 </b> "
draft : true
---

In this section, you will collect **2024–2026** historical data from two open sources, audit the raw dataset locally with Python, provision the S3 Lakehouse bucket using Terraform, and sync all files to the **Bronze** zone in **`ap-southeast-2`**.

---

#### 1. Two Historical Data Sources (2024–2026)

1. **OpenAQ API v3 + OpenAQ Public S3 Archive:**
   - Queries Vietnamese monitoring stations (`iso=VN`) from `https://api.openaq.org/v3/locations`, filtering for stations active from `2024-01-01` onward with at least 30 active days (`MIN_ACTIVE_DAYS = 30`).
   - Downloads `.csv.gz` measurement files covering `2024-01` through `2026-11` directly from the public **`s3://openaq-data-archive`** bucket (`us-east-1`) using anonymous `UNSIGNED` access (`botocore.UNSIGNED`), incurring zero AWS account requirements or request signing overhead.
2. **Open-Meteo Historical Weather API:**
   - Queries `https://archive-api.open-meteo.com/v1/archive` for each station's `(lat, lon)` across 6 hourly meteorological variables: `temperature_2m`, `relative_humidity_2m`, `wind_speed_10m`, `wind_direction_10m`, `precipitation`, and `surface_pressure`.
   - Requests data in **`UTC`** and splits downloads into three yearly partitions (`2024`, `2025`, `2026`) to avoid timeouts. Notably, the `year=2024` partition **shifts the start date back to `2023-12-31`** (`2023-12-31` → `2024-12-31`) to compensate for the `+07:00` local timezone offset when joining with OpenAQ; `2025` covers `2025-01-01` → `2025-12-31`; and `2026` covers `2026-01-01` → `2026-11-25`.

---

#### 2. Running the 4 Python Ingestion & Audit Scripts Sequentially

Navigate to `01-ingestion/` and set the `OPENAQ_API_KEY` environment variable in PowerShell before running the first script.

{{% notice warning %}}
**Credential Hygiene:** Never hard-code `OPENAQ_API_KEY` in source files or commit `.env` to Git. Always pass it via environment variables or a `.gitignore`-excluded `.env` file.
{{% /notice %}}

```powershell
cd 01-ingestion

# Set OpenAQ API Key via PowerShell environment variable (or store in project-root .env)
$env:OPENAQ_API_KEY = "<YOUR_OPENAQ_API_KEY>"

# Step 1: Fetch valid stations (>= 30 active days) -> data_bronze/openaq/metadata/stations_vn.json
python 01_get_stations.py

# Step 2: Download OpenAQ (.csv.gz) from s3://openaq-data-archive (anonymous UNSIGNED)
python 02_download_openaq.py

# Step 3: Download hourly weather JSONs from Open-Meteo Archive API (with retry & backoff)
python 03_download_open_meteo.py

# Step 4: Audit the local Bronze dataset -> generates bronze_audit_report.csv at project root
python 04_audit_bronze.py
```

{{% notice tip %}}
**Parallel Team Downloads:** Both `02_download_openaq.py` and `03_download_open_meteo.py` support `--part <1..N> --total-parts <N>` (plus `--dry-run` to preview assigned stations) so multiple team members can download shards in parallel.
{{% /notice %}}

---

#### 3. Audit Results from `bronze_audit_report.csv`

Running `04_audit_bronze.py` produces `bronze_audit_report.csv` with the following verified Bronze dataset metrics:

| Audit Metric | Verified Value | Notes |
| :--- | :--- | :--- |
| **Valid Stations** | **34 stations** | Active `>= 30` days since `2024-01-01` |
| **OpenAQ Files (`.csv.gz`)** | **9,755 files** | **2,224,104 rows**, **0 null rows** |
| **Open-Meteo Files (`.json`)** | **102 files** | 34 stations × 3 years (`2024`, `2025`, `2026`) |
| **Metadata File** | **1 file** | `data_bronze/openaq/metadata/stations_vn.json` |
| **Total S3 Objects & Size** | **9,858 objects (~59.5 MB)** | Synced to `s3://urban-aqi-weather-lakehouse-<ACCOUNT_ID>/bronze/` |

Summary of station-level anomalies identified during the audit:

| `station_id` | Station Name | Anomaly Detected in `bronze_audit_report.csv` |
| :--- | :--- | :--- |
| `7440` | US Diplomatic Post: Ho Chi Minh City | `100.0%` negative values (`-999`) |
| `7441`, `2161292`, `2161306` | Hanoi, Số 46 phố Lưu Quang Vũ, Minh Khai - Bắc Từ Liêm | Partial negative sensor readings (`14.17%`, `2.51%`, `0.02%`) |
| `3276359`, `6068138`, `6123215` | CMT8, Care Centre, Dragon | Low-cost sensors emitting extra parameters (`pm1`, `relativehumidity`, `temperature`, `um003`) and missing `city_raw` |
| `7441` | Hanoi | `N/A` in `city_raw` |
| `4946811`, `4946812`, `4946813` | 556 Nguyễn Văn Cừ, Công viên Nhân Chính, Số 1 Giải Phóng | Sub-hourly off-minute timestamps totaling **1,556,642 rows** (**69.99%** of all rows) |

---

#### 4. Five (5) Cleaning Rules Handed Off to the Silver Layer

The Bronze audit establishes **5 mandatory cleaning rules** for the Stage 2 Silver ETL pipeline:

1. **Filter negative values (`value >= 0`):** Drop invalid negative sensor readings (station `7440` is 100% `-999`; stations `7441`, `2161292`, and `2161306` contain partial negative values).
2. **Hard-filter pollutants before pivoting:** Restrict to `parameter IN ('pm25', 'pm10', 'o3', 'no2', 'so2', 'co')` prior to pivoting (the 3 low-cost stations `3276359`, `6068138`, and `6123215` also emit `pm1`, `relativehumidity`, `temperature`, and `um003`).
3. **Normalize OpenAQ timestamps to hourly `UTC`:** Convert OpenAQ timestamps (`+07:00`) to `UTC`, apply `date_trunc('hour')`, and compute `AVG(value)` grouped by `(station_id, hour_utc, parameter)` (cluster `4946811–4946813` logs at non-zero minutes and accounts for **69.99%** of total rows).
4. **Remap `city` from `(lat, lon)`:** Populate missing `city` values for the 4 `NULL`/`N/A` stations (`7441`, `3276359`, `6068138`, `6123215`).
5. **Handle the 5-day end-of-November 2026 gap:** OpenAQ extends to `2026-11-30` while Open-Meteo stops at `2026-11-25` → use a `LEFT JOIN` or filter records to `<= 2026-11-25`.

---

#### 5. Provision S3 Bucket with Terraform (`main.tf`) & Sync to `bronze/`

`00-infrastructure/main.tf` provisions the `urban-aqi-weather-lakehouse-<ACCOUNT_ID>` S3 bucket with `aws_s3_bucket_public_access_block` in `ap-southeast-2` and exposes the `s3_bronze_uri` output.

Run the following PowerShell commands to create the S3 bucket (using `-target` so it does not require the hourly pipeline variables yet) and sync `data_bronze`:

```powershell
cd ..\00-infrastructure

terraform init
terraform apply `
  -target=aws_s3_bucket.bronze_lakehouse `
  -target=aws_s3_bucket_public_access_block.bronze_lakehouse `
  -auto-approve

$BRONZE_URI = terraform output -raw s3_bronze_uri
Write-Output "Bronze URI: $BRONZE_URI"

aws s3 sync ..\data_bronze $BRONZE_URI --region ap-southeast-2
```

Verify the total object count and size in S3:

```powershell
aws s3 ls $BRONZE_URI --recursive --summarize --region ap-southeast-2 | Select-Object -Last 2
```

The output should report **`Total Objects: 9858`** (~59.5 MiB), matching the AWS S3 Console view below:

![S3 Bronze Objects](/images/2-Ingestion/01-s3-bronze-objects.png)
