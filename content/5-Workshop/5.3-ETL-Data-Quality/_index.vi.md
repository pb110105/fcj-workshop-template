---
title: "Xử lý và kiểm tra chất lượng dữ liệu"
date: 2026-12-15
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
---

#### Xử lý dữ liệu và kiểm tra chất lượng

Trong phần này, bạn sẽ làm sạch dữ liệu chất lượng không khí, ghép dữ liệu thời tiết và tính AQI cho dữ liệu lịch sử. Đồng thời, bạn sẽ sử dụng Terraform để triển khai luồng ETL theo giờ, trong đó Lambda nhận message từ SQS, kiểm tra dữ liệu, lưu kết quả trên S3 và cập nhật DynamoDB. Cuối cùng, bạn sẽ kiểm thử dữ liệu hợp lệ, dữ liệu lỗi và kiểm tra cảnh báo qua SNS.

![Tổng quan Lambda ETL worker nhận dữ liệu từ Amazon SQS](/fcj-workshop-template/images/5-Workshop/5.3-ETL-Data-Quality/overview.png)
#### Nội dung

- [Chuẩn bị môi trường](5.3.1-Environment-Setup/)
- [Xử lý dữ liệu lịch sử](5.3.2-Historical-Processing/)
- [Triển khai ETL theo giờ](5.3.3-Hourly-ETL/)
- [Kiểm thử và xác minh kết quả](5.3.4-Testing-Validation/)