---
title: "Environment Setup"
date: 2026-12-15
weight: 1
chapter: false
pre: " <b> 5.3.1. </b> "
---

#### 1. Check the Tools

Prepare Python, AWS CLI, Terraform, and the `urban-aqi-weather-lakehouse-aws` project source code.

Open PowerShell and check:

```powershell
python --version
aws --version
terraform -version
```

Each command should display the version of the corresponding tool.

![Check tool versions](/fcj-workshop-template/images/5-Workshop/5.3-ETL-Data-Quality/5.3.1/tools-version.png)

#### 2. Check the Source Code Directory

Navigate to the project directory. Replace the path below if your project is stored elsewhere.

```powershell
cd C:\Users\DELL\Downloads\urban-aqi-weather-lakehouse-aws
```

Check the data processing scripts:

```powershell
Get-ChildItem .\02-etl-dq\src
```

The main scripts used for historical data processing are:

- `process_history.py`: Clean historical data.
- `join_history_weather.py`: Join air quality data with weather data.
- `calculate_history_pm_aqi.py`: Calculate historical AQI from PM2.5 and PM10.

The directory also contains files for hourly data processing, quality validation, data transformation, writing to DynamoDB, and data aggregation. For historical processing, you only need to run the three main scripts above in order.

![ETL source code directory](/fcj-workshop-template/images/5-Workshop/5.3-ETL-Data-Quality/5.3.1/source-files.png)

#### 3. Check the Python Environment

With the environment already set up at `02-etl-dq\.venv`, check Python and the installed libraries:

```powershell
.\02-etl-dq\.venv\Scripts\python.exe --version
.\02-etl-dq\.venv\Scripts\python.exe -m pip list
```

Use the Python executable in the virtual environment directly to run the scripts in the next section.

{{% notice note %}}
If the `.venv` directory does not exist, create the environment and install all required libraries according to the source code instructions before continuing.
{{% /notice %}}

![Check the Python environment](/fcj-workshop-template/images/5-Workshop/5.3-ETL-Data-Quality/5.3.1/python-environment.png)

#### 4. Sign In and Verify AWS Access

Sign in using the project profile:

```powershell
aws login --profile urban-aqi --region ap-southeast-2
```

Complete the sign-in process in your browser, then verify your identity:

```powershell
aws sts get-caller-identity --profile urban-aqi --region ap-southeast-2 --no-cli-pager
```

Verify that the output shows the correct AWS account and the IAM user assigned to you.

![Verify AWS identity](/fcj-workshop-template/images/5-Workshop/5.3-ETL-Data-Quality/5.3.1/aws-identity.png)

#### 5. Prepare the Input Data

OpenAQ and weather data must be fully collected in the Ingestion section.

Sync the OpenAQ data from the Bronze layer to your local computer:

```powershell
aws s3 sync "s3://urban-aqi-weather-lakehouse-369904858402/bronze/openaq/" ".\data_bronze\openaq" --profile urban-aqi --region ap-southeast-2 --no-cli-pager
```

{{% notice note %}}
Replace `urban-aqi-weather-lakehouse-369904858402` with your S3 bucket name and `urban-aqi` with your configured AWS CLI profile. If you use a different region, replace `ap-southeast-2` with the corresponding region.

Run the command from the project root directory so that the data is downloaded to the correct location: `.\data_bronze\openaq`. Your AWS account must have permission to list and download objects under `bronze/openaq/`.

If you use the same bucket, profile, and region as this guide, you can keep the command unchanged.
{{% /notice %}}

Check the downloaded files:

```powershell
Get-ChildItem .\data_bronze\openaq -Recurse -File |
    Select-Object -First 10 Name, Length |
    Format-Table -AutoSize
```

Ensure that the weather data from the Ingestion section is also located at the path used by the data joining script.

![Synced OpenAQ data](/fcj-workshop-template/images/5-Workshop/5.3-ETL-Data-Quality/5.3.1/bronze-data.png)