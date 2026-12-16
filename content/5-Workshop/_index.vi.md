---
title: "Workshop"
date: 2024-01-01
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

Bài Workshop này hướng dẫn chi tiết từng bước triển khai và vận hành hệ thống **Serverless Urban Air Quality (AQI) & Weather Data Lakehouse** tại vùng **Asia Pacific (Sydney) — ap-southeast-2** cho 5 đô thị lớn tại Việt Nam (Hà Nội, TP. Hồ Chí Minh, Đà Nẵng, Hải Phòng và Cần Thơ).

### Nội dung Workshop

1. [Chuẩn bị (Preparation)](5.1-preparation/) — Thiết lập tài khoản AWS, phân quyền IAM và các yêu cầu chuẩn bị.
2. [Thu thập dữ liệu & Nạp lịch sử (Ingestion)](5.2-ingestion/) — Nạp dữ liệu lịch sử OpenAQ/Open-Meteo, EventBridge hằng giờ + Ingestion Lambda, SQS/DLQ và kiểm chứng trên AWS Console.
3. [Xử lý và kiểm tra chất lượng dữ liệu](5.3-etl-data-quality/) — Worker Lambda kiểm định dữ liệu, cảnh báo SNS, ghi Snappy Parquet tầng Silver và Lambda urban-aqi-gold hằng ngày.
4. [Public API, Giao diện Web & Thiết lập QuickSight](5.4-api-web/) — DynamoDB aqi_city, Query Lambda, REST API Gateway, Web tĩnh CloudFront OAC và thiết lập QuickSight đa tài khoản.
5. [Gold Star Schema, QuickSight BI & CloudWatch](5.5-analytics-ops/) — Amazon Athena Partition Projection, dựng vật lý Gold Star Schema (5 Dim + 3 Fact), QuickSight Dashboard 2 trang và giám sát CloudWatch.
6. [Kiểm thử, Ước tính chi phí & Demo](5.6-testing-cost-demo/) — Kiểm thử End-to-End, ước tính chi phí tại Sydney (calculator.aws), link Web thực tế và video demo.
7. [Dọn dẹp tài nguyên (Clean up)](5.7-cleanup/) — Thứ tự xóa tài nguyên an toàn sau khi hoàn tất chấm điểm (đặc biệt hủy đăng ký QuickSight).
