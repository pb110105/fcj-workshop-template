---
title: "Phần 4: Gold Star Schema, QuickSight & Giám sát"
date: 2024-01-01
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
---

Sau khi dữ liệu lịch sử (2024–2026) và luồng dữ liệu hàng giờ đã được làm sạch, kiểm định và lưu thành file Parquet trên S3 ở các phần trước, Phần 4 đảm nhận luồng phân tích tầng Vàng, BI Dashboard và giám sát vận hành như sơ đồ dưới đây:

![Kiến trúc Phần 4: S3 Lakehouse, Athena, QuickSight, CloudWatch & AWS Budgets](/fcj-workshop-template/images/5-Workshop/5.5-Analytics-ops/00-part4-architecture.png)

Phần này gồm 3 bước chính:

1. [Amazon Athena & Gold Star Schema](5.5.1-athena-star-schema/) — Khai báo 4 bảng nguồn (bật Partition Projection) và xây dựng vật lý tầng **Gold Star Schema** (5 bảng Dimension, 3 bảng Fact) dạng Snappy Parquet trên S3.
2. [Amazon QuickSight BI Dashboard](5.5.2-quicksight-bi/) — Kết nối QuickSight SPICE vào tầng Gold, cấu hình Incremental Refresh tự động lúc 00:45 giờ VN và dựng Dashboard 2 trang.
3. [Giám sát CloudWatch](5.5.3-cloudwatch-budgets/) — Import CloudWatch Dashboard 9 biểu đồ (urban-aqi-pj-dashboard) theo dõi vận hành toàn hệ thống theo giờ Việt Nam.

> **Lưu ý về Region:** Toàn bộ dịch vụ trong phần này triển khai tại **Asia Pacific (Sydney) — ap-southeast-2**, sử dụng chung bucket S3 urban-aqi-weather-lakehouse-<AWS_ACCOUNT_ID>. Không chỉnh sửa các tài nguyên Terraform ở phần 1 (00-infrastructure/) và phần 2 (02-etl-dq/terraform/).
