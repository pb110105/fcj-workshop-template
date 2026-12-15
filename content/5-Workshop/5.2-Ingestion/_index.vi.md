---
title : "Thu thập Dữ liệu & Tầng Bronze (Ingestion)"
date : "2026-12-07"
weight : 2
chapter : false
pre : " <b> 5.2. </b> "
draft : true
---

Giai đoạn 1 xây dựng **Tầng Thu thập & Dữ liệu Thô (Ingestion & Raw Zone / Bronze)** cho hệ thống **Serverless Urban Air Quality (AQI) & Weather Data Lakehouse trên AWS** theo kiến trúc Medallion (**Bronze → Silver → Gold**), triển khai tại Region **`ap-southeast-2`** bằng **Terraform**, **Python** và **AWS CLI**.

Hệ thống thu thập dữ liệu theo hai luồng song song:

1. **Historical Batch (2024–2026):** Khai thác dữ liệu chất lượng không khí từ **OpenAQ API v3** kết hợp **OpenAQ Public S3 Archive** (`s3://openaq-data-archive`, tải ẩn danh `UNSIGNED`) và dữ liệu khí tượng từ **Open-Meteo Historical Weather API**, kiểm toán chất lượng và đồng bộ lên `s3://urban-aqi-weather-lakehouse-<ACCOUNT_ID>/bronze/`.
2. **Hourly Near Real-Time Pipeline:** Vận hành tự động mỗi giờ thông qua **EventBridge Scheduler** (`rate(1 hour)`) kích hoạt **AWS Lambda** (`python3.12`, không phụ thuộc thư viện ngoài), đọc API Token từ **SSM Parameter Store** (`SecureString`), gọi **AQICN/WAQI** và **Open-Meteo Forecast API** cho 5 thành phố Việt Nam rồi đẩy thông điệp JSON hợp nhất vào **Amazon SQS** (kèm **Dead-Letter Queue** và **CloudWatch Alarm**).

{{% notice info %}}
**Điều kiện tiên quyết (Prerequisites):**
- **AWS CLI** đã cấu hình credentials với Region mặc định **`ap-southeast-2`**.
- **Terraform** phiên bản `>= 1.5` (sử dụng provider `hashicorp/aws ~> 5.0`).
- **Python** phiên bản `3.10+` cùng các thư viện chạy local: `requests`, `boto3`, `pandas`, `python-dotenv`.
- **OpenAQ API Key** (dùng cho bước tải lịch sử) và **AQICN (WAQI) API Token** (dùng cho pipeline hàng giờ).
{{% /notice %}}

#### Nội dung phần 5.2

| Mục | Nội dung | Công cụ chính |
| :--- | :--- | :--- |
| [5.2.1 Thu thập & Kiểm toán Dữ liệu Lịch sử](5.2.1-historical-batch/) | Tải dữ liệu 2024–2026 từ OpenAQ & Open-Meteo, kiểm toán `bronze_audit_report.csv`, 5 quy tắc làm sạch cho tầng Silver, tạo S3 Bucket và đồng bộ 9.858 objects | Python, Terraform (`main.tf`), AWS CLI |
| [5.2.2 Triển khai Pipeline Hàng giờ bằng Terraform](5.2.2-hourly-pipeline/) | Dựng 12 tài nguyên AWS (`ingestion.tf`), Lambda `handler.py` không thư viện ngoài, triển khai PowerShell và Smoke Test | Terraform (`ingestion.tf`), PowerShell, AWS CLI |
| [5.2.3 Kiểm tra & Xác minh Tài nguyên trên AWS Console](5.2.3-console-verification/) | Kiểm tra chỉ-đọc (read-only) trên EventBridge Scheduler, Lambda, CloudWatch Logs, SQS và CloudWatch Alarm | AWS Management Console |

{{% notice tip %}}
**Phạm vi bàn giao của Giai đoạn 1:** Phần hướng dẫn này dừng lại ở dữ liệu thô trong S3 `bronze/` và hàng đợi **Amazon SQS** (`urban-aqi-ingestion-queue`). Các bước ETL làm sạch lên tầng Silver/Gold, API/Web và phân tích trên Athena/QuickSight sẽ được thực hiện ở các phần tiếp theo của Workshop.
{{% /notice %}}
