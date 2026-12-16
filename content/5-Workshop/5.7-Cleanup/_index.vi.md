---
title: "Dọn dẹp tài nguyên"
date: 2024-01-01
weight: 7
chapter: false
pre: " <b> 5.7. </b> "
---

> **Lưu ý quan trọng:** Chỉ thực hiện các bước xóa tài nguyên dưới đây **sau khi đã hoàn tất nộp bài, quay video demo và chấm điểm xong** để tránh phát sinh chi phí duy trì hằng tháng — **đặc biệt là gói Amazon QuickSight** ($24/tháng cho Author hoặc $40/tháng cho Author Pro).

1. **Hủy đăng ký Amazon QuickSight (quan trọng nhất):**
   * Vào **Manage Quick / Manage QuickSight → Account settings → Manage**.
   * Tắt **Account termination protection** (gạt sang OFF).
   * Nhập confirm và bấm **Unsubscribe**.
2. **Xóa CloudWatch Dashboard:**
   * Vào **CloudWatch → Dashboards** tại ap-southeast-2, chọn urban-aqi-pj-dashboard và bấm **Delete**.
3. **Xóa bảng và Database trong Amazon Athena:**
   ```sql
   DROP DATABASE IF EXISTS urban_aqi_lakehouse CASCADE;
   ```
   Sau đó xóa thư mục gold/star_schema/ và athena-results/ trong bucket urban-aqi-weather-lakehouse-<AWS_ACCOUNT_ID> (hoặc để bước terraform destroy ở Phần 1 xóa toàn bộ bucket vì bucket đã bật force_destroy = true).
4. **Dọn dẹp tài nguyên Phần 3, Phần 2 và Phần 1 theo thứ tự ngược lại:**
   * Xóa CloudFront distribution, S3 web bucket, API Gateway (urban-aqi-public-api), Query Lambda và bảng DynamoDB aqi_city (Phần 3).
   * Chạy terraform destroy trong 02-etl-dq/terraform/ (Phần 2).
   * Chạy terraform destroy trong 00-infrastructure/ (Phần 1).
