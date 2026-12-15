---
title: "Public API, Giao diện Web & Thiết lập QuickSight"
date: 2026-12-09
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
---

# Tầng Serving & Thiết lập BI: DynamoDB, Public REST API, Giao diện Web & QuickSight

Trong kiến trúc hệ thống **Serverless Urban AQI & Weather Data Lakehouse**, **Phần 5.4 (Thành viên 3 - Vũ Đức Hoàng)** phụ trách triển khai **Tầng Serving** trên **AWS Region `ap-southeast-2` (Sydney)** để người dân tra cứu chất lượng không khí và thời tiết theo thời gian gần thực với độ trễ dưới 50ms mà không phải quét trực tiếp dữ liệu trên Amazon S3, đồng thời cấu hình phân quyền **Amazon QuickSight (AWS Quick)** đa tài khoản (SCP/IAM) và kiểm soát chi phí (FinOps) cho Thành viên 4 làm Dashboard BI.

### Kiến trúc luồng phục vụ dữ liệu (Serving Layer)

```text
  [ETL Worker Lambda (Thành viên 2)]
               |
               |  PutItem (CURRENT + HISTORY_24H)
               v
  [Amazon DynamoDB: aqi_city]  (On-Demand, PK=city, SK=type)
               ^
               |  Query / BatchGetItem (IAM Least Privilege)
               |
  [AWS Lambda: urban-aqi-query-lambda]  (Python 3.12, 256 MB, Không gắn VPC)
               ^
               |  Lambda Proxy Integration
               |
  [Amazon API Gateway: urban-aqi-public-api]  (REST API, GET /aqi, Bật Throttling, Tắt Cache)
               ^
               |  Gọi HTTPS Fetch (CORS)
               |
  [Trình duyệt] <--- [Amazon CloudFront (OAC)] <--- [S3 Bucket riêng tư: urban-aqi-web]
```

### Các quyết định tối ưu chi phí & bảo mật

* **Dùng Amazon DynamoDB On-Demand (`aqi_city`) thay vì gọi Athena mỗi lần tải trang:** Lưu sẵn bản ghi nóng `CURRENT` và mảng `HISTORY_24H` giúp Lambda đọc phản hồi dưới 50ms trong hạn mức Always Free, tránh quét S3 liên tục.
* **Không đặt Query Lambda trong VPC có NAT Gateway:** Tránh phát sinh khoảng ~35 USD/tháng tiền NAT Gateway mà vẫn bảo đảm an toàn qua **IAM Role theo nguyên tắc quyền tối thiểu (Least Privilege)** chỉ cho phép đọc đúng bảng `aqi_city`.
* **Tắt API Gateway Cache và bật Throttling:** Tránh phí API Cache (~15 USD/tháng), đồng thời giới hạn tốc độ (`Rate: 10 req/s`, `Burst: 20`) để chống spam.
* **S3 chặn Public Access kết hợp CloudFront OAC (tắt WAF):** Toàn bộ file Web trên S3 được khóa riêng tư, chỉ cho phép truy cập thông qua CloudFront HTTPS bằng **Origin Access Control (OAC)** và tắt WAF để tránh phí ~5–15 USD/tháng.
* **Phân quyền QuickSight đa tài khoản & Kiểm soát FinOps:** Chỉ mở đúng `quicksight:*` trên vùng điều khiển `us-east-1` trong SCP của Organizations, giới hạn QuickSight đọc đúng S3 Lakehouse + Athena, không dùng ghế Pro và tắt các tính năng tự động tính phí.

### Các bước triển khai chi tiết trong Phần 5.4

1. [Bước 1: Tạo bảng DynamoDB `aqi_city`, chốt Schema Contract & Nạp dữ liệu mẫu](5.4.1-dynamodb/)
2. [Bước 2: Tạo IAM Role quyền tối thiểu & hàm `urban-aqi-query-lambda`](5.4.2-iam-lambda/)
3. [Bước 3: Tạo Public REST API `GET /aqi` với Amazon API Gateway](5.4.3-api-gateway/)
4. [Bước 4: Hosting Web tĩnh trên S3 riêng tư + CloudFront (OAC)](5.4.4-s3-cloudfront/)
5. [Bước 5: Kiểm thử Unit Test, Nghiệm thu Live Demo HTTPS & Checklist Clean-up](5.4.5-demo-testing-cleanup/)
6. [Bước 6: Thiết lập Amazon QuickSight đa tài khoản, Phân quyền IAM & Kiểm soát FinOps](5.4.6-quicksight/)
