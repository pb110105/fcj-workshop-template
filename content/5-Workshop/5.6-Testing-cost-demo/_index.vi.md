---
title: "Kiểm thử, Chi phí & Demo"
date: 2024-01-01
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

## 1. Kiểm thử hệ thống End-to-End (Testing & Validation)

1. **Kiểm thử luồng thu thập & ETL sống:** Chạy **Test** trên Lambda urban-aqi-ingestion-lambda (statusCode: 200 cho cả 5 thành phố). Kiểm tra thấy file .parquet mới trong S3 silver/aqi_weather/city=hochiminh/date=<hôm_nay>/ và bảng DynamoDB aqi_city cập nhật CURRENT + HISTORY_24H.
2. **Kiểm thử Data Quality Gate & cảnh báo SNS:** Gửi 1 bản tin JSON lỗi (02-etl-dq/sample_invalid.json, ví dụ pm25 = -999) vào SQS urban-aqi-ingestion-queue. Xác nhận bản tin bẩn **không** đi vào silver/aqi_weather/, báo cáo FAIL được ghi tại reports/data_quality/, và email cảnh báo Urban AQI - Data Quality FAIL được gửi về từ SNS urban-aqi-data-quality-alerts.
3. **Kiểm thử Web công khai & REST API:** Truy cập https://d3jno4jzd8ctqc.cloudfront.net, chuyển đổi giữa 5 thành phố và gọi thử GET /aqi?city=hochiminh trên API Gateway urban-aqi-public-api.
4. **Kiểm chứng Athena, QuickSight & CloudWatch:** Chạy câu SQL đếm 8 bảng Gold Star Schema trên Athena, kiểm tra lọc liên động (City, Season, View By) trên QuickSight và xác nhận Errors = 0, DLQ Alarm OK trên CloudWatch Dashboard urban-aqi-pj-dashboard.

## 2. Ước tính & Tối ưu chi phí (ap-southeast-2 Sydney)

Số liệu đối chiếu theo bảng giá chính thức của AWS tại vùng **Asia Pacific (Sydney) (ap-southeast-2)** và [AWS Pricing Calculator](https://calculator.aws/):

| Dịch vụ AWS | Quy mô sử dụng / tháng (5 thành phố) | Đơn giá chuẩn tại Sydney & Free Tier | Chi phí / tháng (USD) |
|---|---|---|---|
| **Amazon S3 (Standard)** | ~1 GB lưu trữ + ~10.000 PUT/GET | $0.025/GB; PUT $0.0055/1k; GET $0.00044/1k | $0.03 – $0.08 |
| **AWS Lambda (4 hàm)** | ~10.000 lượt chạy (~6.000 GB-giây) | Always Free: 1M lượt + 400.000 GB-giây/tháng | $0.00 |
| **EventBridge Scheduler** | 750 lượt (720 theo giờ + 30 theo ngày) | Always Free: 14M lượt/tháng | $0.00 |
| **Amazon SQS (Main + DLQ)** | ~15.000 yêu cầu | Always Free: 1M yêu cầu/tháng | $0.00 |
| **SSM Parameter Store & SNS** | 1 tham số Standard + < 50 email | Always Free: tham số Standard + 1.000 email/tháng | $0.00 |
| **Amazon DynamoDB (On-Demand)** | < 10 MB, ~10.000 reads + 5.000 writes | 25 GB Always Free; $0.71/1M WRU, $0.1425/1M RRU | < $0.01 |
| **Amazon API Gateway (REST)** | ~5.000 lượt gọi (không bật Cache) | Miễn phí 1M lượt/tháng năm đầu, sau đó $3.50/1M | $0.00 – $0.02 |
| **Amazon CloudFront (OAC)** | < 5 GB băng thông + < 50.000 HTTPS | Always Free: 1 TB + 10M yêu cầu/tháng | $0.00 |
| **Amazon Athena** | ~200 truy vấn (quét ~2–4 GB) | $5.00/TB quét (lệnh DDL miễn phí) | $0.01 – $0.02 |
| **CloudWatch & AWS Budgets** | 1 dashboard, 1 alarm, log 7 ngày, 2 budgets | Always Free: 3 dashboards, 10 alarms, 5 GB logs | $0.00 |
| **Tổng hạ tầng lõi (11 dịch vụ)** | **Toàn bộ pipeline, API, Web, Athena & giám sát** | | **~$0.05 – $0.13** |
| **Amazon QuickSight / AWS Quick** | 1 Author + 10 GB SPICE (hoặc Author Pro) | $24.00/tháng (Author) / $40.00/tháng (Author Pro) | $24.00 – $40.00 |
| **TỔNG ƯỚC TÍNH TOÀN HỆ THỐNG** | | | **~$24.05 – $40.13** |

**Các kỹ thuật tối ưu chi phí đã áp dụng:**
* Không sử dụng VPC NAT Gateway (tiết kiệm ~$32/tháng) và không dùng AWS Glue Crawler (thay bằng **Partition Projection** trực tiếp trên Athena).
* Tắt API Gateway Cache và lưu trữ toàn bộ tầng Silver/Gold bằng **Snappy Parquet** để giảm tối đa dung lượng quét của Athena.

## 3. Sản phẩm thực tế & Video Demo

* **Trang Web công khai (Production):** <https://d3jno4jzd8ctqc.cloudfront.net>
* **Video Demo 12 phút:** *(Gắn link YouTube / Google Drive video demo End-to-End tại đây)*
