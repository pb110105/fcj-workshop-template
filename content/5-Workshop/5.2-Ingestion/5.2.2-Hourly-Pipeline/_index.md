---
title : "Deploying the Hourly Pipeline with Terraform"
date : "2026-12-07"
weight : 2
chapter : false
pre : " <b> 5.2.2 </b> "
draft : true
---

In this section, you will deploy the complete **Hourly Near Real-Time Ingestion** infrastructure with Terraform (`00-infrastructure/ingestion.tf`) and run a smoke test for 5 major cities in Vietnam.

---

#### 1. Summary of the 12 AWS Resources (`00-infrastructure/ingestion.tf`)

`ingestion.tf` automatically packages `01-ingestion/lambda_ingestion/handler.py` and provisions **12 AWS resources** following the principle of least privilege:

| # | Terraform Resource Type | AWS Name / Identifier | Purpose |
| :---: | :--- | :--- | :--- |
| 1 | `aws_s3_bucket_lifecycle_configuration` | `bronze-to-glacier-90d` | Transitions objects under `bronze/` older than **90 days** to **GLACIER** storage class |
| 2 | `aws_ssm_parameter` | `/urban-aqi/aqicn-api-key` | Stores the AQICN API token as a `SecureString` (passed via `$env:TF_VAR_aqi_api_key`) |
| 3 | `aws_sqs_queue` | `urban-aqi-ingestion-dlq` | Dead-Letter Queue retaining failed messages for **14 days** (`1209600s`) |
| 4 | `aws_sqs_queue` | `urban-aqi-ingestion-queue` | Main queue (`visibility_timeout_seconds = 180`, retention **4 days**, `maxReceiveCount = 3`) |
| 5 | `aws_cloudwatch_metric_alarm` | `urban-aqi-ingestion-dlq-alarm` | Triggers when `ApproximateNumberOfMessagesVisible >= 1` on the DLQ (`300s` period, `notBreaching`) |
| 6 | `aws_iam_role` | `urban-aqi-ingestion-lambda-role` | Execution IAM Role for the Ingestion Lambda |
| 7 | `aws_iam_role_policy_attachment` | `AWSLambdaBasicExecutionRole` | Grants permission to write logs to CloudWatch Logs |
| 8 | `aws_iam_role_policy` | `urban-aqi-ingestion-lambda-least-privilege` | Scoped strictly to `ssm:GetParameter` on the API key and `sqs:SendMessage` on the main queue |
| 9 | `aws_lambda_function` | `urban-aqi-ingestion-lambda` | Lambda `python3.12` (`timeout = 30s`, `memory_size = 128 MB`, outside VPC to avoid NAT Gateway costs) |
| 10 | `aws_iam_role` | `urban-aqi-eventbridge-scheduler-role` | Execution IAM Role for EventBridge Scheduler |
| 11 | `aws_iam_role_policy` | `urban-aqi-scheduler-invoke-lambda` | Scoped strictly to `lambda:InvokeFunction` on `urban-aqi-ingestion-lambda` |
| 12 | `aws_scheduler_schedule` | `urban-aqi-hourly-ingestion` | Hourly schedule `rate(1 hour)` (`flexible_time_window = OFF`) |

---

#### 2. Ingestion Lambda Design (`handler.py`) & JSON Payload

`01-ingestion/lambda_ingestion/handler.py` is written in **pure Python 3.12 (zero external dependencies)** using only standard library modules (`urllib.request`, `json`, `os`, `datetime`) and the built-in `boto3` SDK, eliminating Lambda Layers and keeping deployments lightweight.

- The function caches the decrypted SSM token in `_cached_api_key` across warm invocations.
- On each run, it queries **AQICN/WAQI** (`https://api.waqi.info/feed/geo:{lat};{lon}/`) and **Open-Meteo Forecast** (`https://api.open-meteo.com/v1/forecast`, `timezone=Asia/Ho_Chi_Minh`) for **5 cities** (`hanoi`, `hochiminh`, `danang`, `haiphong`, `cantho`), then sends 5 merged JSON messages to `urban-aqi-ingestion-queue`.

{{% notice warning %}}
**Important Schema Notes for Silver ETL (Member 2):**
1. Pollutant values under `aqi_data` (`pm25`, `pm10`, `o3`, `no2`, `so2`, `co`) are **AQI sub-indices** from AQICN `data.iaqi.*.v`, **not raw concentrations** (`µg/m³`).
2. `weather_data.weather_time` is in **`UTC+7` (`Asia/Ho_Chi_Minh`)** without an explicit `+07:00` suffix (e.g., `"2026-12-07T13:00"`), whereas `timestamp` and `aqi_data.aqi_time` include `+07:00`.
{{% /notice %}}

Sample JSON message pushed to SQS (`01-ingestion/sample_message.json`):

```json
{
  "city": "hochiminh",
  "lat": 10.8231,
  "lon": 106.6297,
  "timestamp": "2026-12-07T13:00:00+07:00",
  "partition": {
    "year": "2026",
    "month": "12",
    "day": "07",
    "file_id": "2026120713"
  },
  "aqi_data": {
    "station_id": "8688",
    "station_name": "Ho Chi Minh City US Consulate, Vietnam",
    "aqi": 95,
    "pm25": 95.0,
    "pm10": 42.0,
    "o3": 18.5,
    "no2": 12.1,
    "so2": 4.3,
    "co": 6.2,
    "aqi_time": "2026-12-07T13:00:00+07:00"
  },
  "weather_data": {
    "temperature_2m": 32.4,
    "relative_humidity_2m": 62,
    "wind_speed_10m": 11.5,
    "wind_direction_10m": 145,
    "precipitation": 0.0,
    "surface_pressure": 1009.2,
    "weather_time": "2026-12-07T13:00"
  },
  "source": "aqicn+open-meteo"
}
```

---

#### 3. Deployment via PowerShell & Terraform

From `00-infrastructure/`, pass your AQICN API token through `$env:TF_VAR_aqi_api_key` (never hard-code secrets in `.tf` files):

```powershell
cd 00-infrastructure

# Pass AQICN (WAQI) API Token to the sensitive variable aqi_api_key
$env:TF_VAR_aqi_api_key = "<YOUR_AQICN_API_KEY>"

terraform init -upgrade
terraform plan
terraform apply -auto-approve
```

Once `terraform apply` completes, Terraform prints the outputs:
- `s3_bronze_uri`
- `sqs_queue_url`
- `sqs_queue_arn`
- `sqs_dlq_arn`
- `ingestion_lambda_name`

The S3 Lifecycle Rule (`bronze-to-glacier-90d`) and SSM Parameter Store (`/urban-aqi/aqicn-api-key`) are provisioned automatically:

![S3 Lifecycle Glacier](/images/2-Ingestion/02-s3-lifecycle-glacier.png)

![SSM Parameter Store](/images/2-Ingestion/03-ssm-parameter-store.png)

---

#### 4. Smoke Test with AWS CLI

Invoke the Lambda function manually and verify that 5 messages arrive in SQS:

```powershell
$LAMBDA_NAME = terraform output -raw ingestion_lambda_name
$SQS_URL     = terraform output -raw sqs_queue_url

# Invoke Ingestion Lambda synchronously and inspect response
aws lambda invoke --function-name $LAMBDA_NAME --region ap-southeast-2 response.json
Get-Content response.json

# Check SQS queue message count (expected to increase by 5)
aws sqs get-queue-attributes `
  --queue-url $SQS_URL `
  --attribute-names ApproximateNumberOfMessages ApproximateNumberOfMessagesNotVisible `
  --region ap-southeast-2
```

Expected result: `response.json` returns `"statusCode": 200` with all 5 cities in `"success"` (`"failed": []`), and `ApproximateNumberOfMessages` increases by **5**.
