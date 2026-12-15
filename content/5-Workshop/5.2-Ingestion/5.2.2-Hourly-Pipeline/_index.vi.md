---
title : "Triển khai Pipeline Hàng giờ bằng Terraform (Hourly Near Real-Time)"
date : "2026-12-07"
weight : 2
chapter : false
pre : " <b> 5.2.2 </b> "
draft : true
---

Trong bước này, bạn sẽ triển khai toàn bộ hạ tầng **Hourly Near Real-Time Ingestion** bằng Terraform (`00-infrastructure/ingestion.tf`) và kiểm thử luồng thu thập dữ liệu hàng giờ cho 5 thành phố lớn của Việt Nam.

---

#### 1. Bảng tóm tắt 12 tài nguyên AWS (`00-infrastructure/ingestion.tf`)

File `ingestion.tf` tự động đóng gói `01-ingestion/lambda_ingestion/handler.py` và khởi tạo **12 tài nguyên AWS** theo nguyên tắc Least Privilege:

| STT | Loại tài nguyên Terraform | Tên / Định danh AWS | Chức năng chính |
| :---: | :--- | :--- | :--- |
| 1 | `aws_s3_bucket_lifecycle_configuration` | `bronze-to-glacier-90d` | Chuyển các object trong `bronze/` cũ hơn **90 ngày** sang lớp lưu trữ **GLACIER** |
| 2 | `aws_ssm_parameter` | `/urban-aqi/aqicn-api-key` | Lưu API Token AQICN dạng `SecureString` (truyền qua `$env:TF_VAR_aqi_api_key`) |
| 3 | `aws_sqs_queue` | `urban-aqi-ingestion-dlq` | Dead-Letter Queue lưu bản tin lỗi tối đa **14 ngày** (`1209600s`) |
| 4 | `aws_sqs_queue` | `urban-aqi-ingestion-queue` | Hàng đợi chính (`visibility_timeout_seconds = 180`, lưu **4 ngày**, `maxReceiveCount = 3`) |
| 5 | `aws_cloudwatch_metric_alarm` | `urban-aqi-ingestion-dlq-alarm` | Cảnh báo khi `ApproximateNumberOfMessagesVisible >= 1` trên DLQ (chu kỳ `300s`, `notBreaching`) |
| 6 | `aws_iam_role` | `urban-aqi-ingestion-lambda-role` | IAM Role thực thi cho Ingestion Lambda |
| 7 | `aws_iam_role_policy_attachment` | `AWSLambdaBasicExecutionRole` | Cấp quyền ghi log lên CloudWatch Logs |
| 8 | `aws_iam_role_policy` | `urban-aqi-ingestion-lambda-least-privilege` | Chỉ cấp `ssm:GetParameter` trên key SSM và `sqs:SendMessage` trên queue chính |
| 9 | `aws_lambda_function` | `urban-aqi-ingestion-lambda` | Lambda `python3.12` (`timeout = 30s`, `memory_size = 128 MB`, không gắn VPC để tránh phí NAT Gateway) |
| 10 | `aws_iam_role` | `urban-aqi-eventbridge-scheduler-role` | IAM Role cho EventBridge Scheduler |
| 11 | `aws_iam_role_policy` | `urban-aqi-scheduler-invoke-lambda` | Chỉ cấp `lambda:InvokeFunction` trên `urban-aqi-ingestion-lambda` |
| 12 | `aws_scheduler_schedule` | `urban-aqi-hourly-ingestion` | Lịch chạy tự động `rate(1 hour)` (`flexible_time_window = OFF`) |

---

#### 2. Thiết kế Ingestion Lambda (`handler.py`) & Cấu trúc JSON

Hàm `01-ingestion/lambda_ingestion/handler.py` sử dụng **Python 3.12 thuần (zero external dependencies)**, chỉ dùng thư viện chuẩn `urllib.request`, `json`, `os`, `datetime` cùng `boto3` tích hợp sẵn trên Lambda Runtime, giúp gói triển khai cực nhẹ và không cần Lambda Layer.

- Lambda cache API Token trong biến toàn cục `_cached_api_key` để tái sử dụng giữa các lần warm invocation.
- Mỗi lần chạy, Lambda gọi **AQICN/WAQI** (`https://api.waqi.info/feed/geo:{lat};{lon}/`) và **Open-Meteo Forecast** (`https://api.open-meteo.com/v1/forecast`, `timezone=Asia/Ho_Chi_Minh`) cho **5 thành phố**: `hanoi`, `hochiminh`, `danang`, `haiphong`, `cantho`, sau đó đẩy 5 bản tin JSON hợp nhất vào `urban-aqi-ingestion-queue`.

{{% notice warning %}}
**Lưu ý quan trọng về Schema cho tầng Silver (TV2):**
1. Các trường chất ô nhiễm trong `aqi_data` (`pm25`, `pm10`, `o3`, `no2`, `so2`, `co`) là **chỉ số phụ AQI (sub-index)** lấy từ `data.iaqi.*.v` của AQICN, **không phải nồng độ thô** (`µg/m³`).
2. Trường `weather_data.weather_time` sử dụng múi giờ **`UTC+7` (`Asia/Ho_Chi_Minh`)** nhưng chuỗi trả về không kèm hậu tố `+07:00` (ví dụ `"2026-12-07T13:00"`), trong khi `timestamp` và `aqi_data.aqi_time` có kèm `+07:00`.
{{% /notice %}}

Mẫu bản tin JSON đẩy vào SQS (`01-ingestion/sample_message.json`):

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

#### 3. Triển khai bằng PowerShell & Terraform

Tại thư mục `00-infrastructure/`, truyền AQICN Token qua biến môi trường `$env:TF_VAR_aqi_api_key` (không nhập tay hoặc lưu cứng trong file `.tf`):

```powershell
cd 00-infrastructure

# Truyền AQICN (WAQI) API Token cho biến nhạy cảm aqi_api_key
$env:TF_VAR_aqi_api_key = "<YOUR_AQICN_API_KEY>"

terraform init -upgrade
terraform plan
terraform apply -auto-approve
```

Sau khi `terraform apply` hoàn tất, các outputs quan trọng sẽ hiển thị:
- `s3_bronze_uri`
- `sqs_queue_url`
- `sqs_queue_arn`
- `sqs_dlq_arn`
- `ingestion_lambda_name`

Cấu hình S3 Lifecycle Rule (`bronze-to-glacier-90d`) và SSM Parameter Store (`/urban-aqi/aqicn-api-key`) được khởi tạo tự động như sau:

![S3 Lifecycle Glacier](/images/2-Ingestion/02-s3-lifecycle-glacier.png)

![SSM Parameter Store](/images/2-Ingestion/03-ssm-parameter-store.png)

---

#### 4. Kiểm thử nhanh (Smoke Test) với AWS CLI

Gọi thử Lambda trực tiếp và kiểm tra số lượng bản tin vừa được đẩy vào SQS:

```powershell
$LAMBDA_NAME = terraform output -raw ingestion_lambda_name
$SQS_URL     = terraform output -raw sqs_queue_url

# Gọi đồng bộ Ingestion Lambda và xem phản hồi JSON
aws lambda invoke --function-name $LAMBDA_NAME --region ap-southeast-2 response.json
Get-Content response.json

# Kiểm tra số lượng bản tin trong hàng đợi SQS (kỳ vọng tăng thêm 5)
aws sqs get-queue-attributes `
  --queue-url $SQS_URL `
  --attribute-names ApproximateNumberOfMessages ApproximateNumberOfMessagesNotVisible `
  --region ap-southeast-2
```

Kết quả mong đợi: `response.json` trả về `"statusCode": 200` với cả 5 thành phố nằm trong danh sách `"success"` (`"failed": []`), và `ApproximateNumberOfMessages` trong SQS tăng thêm **5** bản tin.
