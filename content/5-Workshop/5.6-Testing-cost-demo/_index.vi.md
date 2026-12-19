---
title: "Kiểm thử, Chi phí & Demo"
date: 2026-12-16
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
| **Amazon SQS (Main + DLQ)** | ~150.000 – 250.000 yêu cầu (gồm Lambda polling) | Always Free: 1M yêu cầu/tháng | $0.00 |
| **SSM Parameter Store & SNS** | 1 tham số Standard + < 50 email | Always Free: tham số Standard + 1.000 email/tháng | $0.00 |
| **Amazon DynamoDB (On-Demand)** | < 10 MB, ~10.000 reads + 5.000 writes | 25 GB Always Free; $0.71/1M WRU, $0.1425/1M RRU | < $0.01 |
| **Amazon API Gateway (REST)** | ~5.000 lượt gọi (không bật Cache) | Miễn phí 1M lượt/tháng năm đầu, sau đó $3.50/1M | $0.00 – $0.02 |
| **Amazon CloudFront (OAC)** | < 5 GB băng thông + < 50.000 HTTPS | Always Free: 1 TB + 10M yêu cầu/tháng | $0.00 |
| **Amazon Athena** | ~200 truy vấn (~2–4 GB tính phí) | $5.00/TB quét (tối thiểu 10 MB/truy vấn; DDL miễn phí) | $0.01 – $0.02 |
| **CloudWatch & AWS Budgets** | 1 dashboard, 1 alarm, log 7 ngày, 2 budgets | Always Free: 3 dashboards, 10 alarms, 5 GB logs | $0.00 |
| **Tổng hạ tầng lõi (12 dịch vụ)** | **Toàn bộ pipeline, API, Web, Athena & giám sát** | | **~$0.05 – $0.13** |
| **Amazon QuickSight / AWS Quick** | 1 Author + 10 GB SPICE (hoặc Author Pro) | $24.00/tháng (Author) / $40.00/tháng (Author Pro) | $24.00 – $40.00 |
| **TỔNG ƯỚC TÍNH TOÀN HỆ THỐNG** | | | **~$24.05 – $40.13** |

**Các kỹ thuật tối ưu chi phí đã áp dụng:**
* Không sử dụng VPC NAT Gateway (tiết kiệm ~$32/tháng) và không dùng AWS Glue Crawler (thay bằng **Partition Projection** trực tiếp trên Athena).
* Tắt API Gateway Cache và lưu trữ toàn bộ tầng Silver/Gold bằng **Snappy Parquet** để giảm tối đa dung lượng quét của Athena.

### Đối chiếu chi phí thực tế trên AWS Billing (Tính đến ngày 17/12/2026)

Số liệu ghi nhận trực tiếp từ **AWS Billing and Cost Management** tính đến ngày **17/12/2026** sau khi toàn bộ 4 giai đoạn vận hành thực tế tại `ap-southeast-2` (Sydney) xác nhận **tổng hóa đơn thực trả là `$0.00` (USD 0.00)** *(lưu ý: các chỉ số sử dụng vẫn tiếp tục tăng nhẹ theo từng ngày khi hệ thống còn chạy)*:

* **Amazon S3:** `14.919` yêu cầu PUT/LIST (`$0.08`) + `22.359` yêu cầu GET (`$0.01`) + `0,029 GB-Month` lưu trữ = **`$0.09`** trước ưu đãi, được khấu trừ hoàn toàn bởi AWS Free Tier Credit → **`$0.00`**.
* **AWS Lambda:** `1.847` lượt chạy (`2.857,38 GB-giây`) → **`$0.00`** (Always Free).
* **Amazon SQS & SNS:** `84.295` yêu cầu SQS + `65` email cảnh báo SNS → **`$0.00`** (Always Free).
* **Amazon EventBridge & CloudWatch:** `239` lượt kích hoạt, `1` Dashboard, `1` Alarm, `0,001 GB` log → **`$0.00`** (Always Free).
* **Amazon DynamoDB, API Gateway & CloudFront:** `2.389` RRUs + `5.961` WRUs, `381` lượt API, `164` lượt CloudFront → **`$0.00`**.
* **Amazon Athena & Glue Data Catalog:** Chỉ quét **`0,001 TB` (~1 GB)** trên Athena và `668` lượt đọc Glue Catalog → **`$0.00`**.
* **Amazon QuickSight (tính đến 17/12/2026 — ~7 ngày / `0,231` tháng):** Mục `QuickSuite-Index` (`0,058 GB-Month` ở mức trần 0,25 GB) phát sinh mức ghi nhận **`$0.29`** trước ưu đãi và **còn tăng dần mỗi ngày** (~`$0.04/ngày` theo đơn vị `GB-Month`), nhưng hiện được khấu trừ 100% bởi **Bundled discount (`-$0.29`)** cùng gói **Free Trial 30 ngày** → thực trả **`$0.00`** *(nhóm theo dõi hằng ngày trên Billing Console và sẽ Unsubscribe ngay sau khi nghiệm thu)*.

## 3. Sản phẩm thực tế & Video Demo

* **Trang Web công khai (Production):** <https://d3jno4jzd8ctqc.cloudfront.net>
* **Video Demo End-to-End:** <https://www.youtube.com/watch?v=l-N-rnUIaPk>
