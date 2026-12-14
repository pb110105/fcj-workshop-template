---
title: "Worklog Tuần 3"
date: 2026-10-19
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu tuần 3:

- Tìm hiểu dữ liệu điện năng theo giờ từ EIA Open Data.
- Xây dựng và kiểm thử pipeline PowerShell có thể thay đổi cấu hình.
- Phác thảo kiến trúc AWS và lập dự toán chi phí.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu dữ liệu điện năng CISO theo giờ và thu thập 25 bản ghi nhu cầu điện.<br>- Tạo `check_data.ps1` để kiểm tra trường bắt buộc, bản ghi trùng, giá trị số và tính đầy đủ theo giờ. | 19/10/2026 | 19/10/2026 | https://www.eia.gov/opendata/documentation.php |
| 3 | - Thu thập 2.160 bản ghi tháng 9/2026, gồm D, DF và NG.<br>- Kiểm thử phát hiện bản ghi trùng và thiếu.<br>- Bổ sung phân tích sai số dự báo và chạy toàn bộ pipeline bằng một lệnh. | 20/10/2026 | 20/10/2026 | https://www.eia.gov/electricity/gridmonitor/ |
| 4 | - Tìm hiểu kiến trúc phân tích dữ liệu serverless và data lake cho dữ liệu điện năng.<br>- Phác thảo phương án triển khai dự án trên AWS. | 21/10/2026 | 21/10/2026 | https://aws.amazon.com/blogs/big-data/aws-serverless-data-analytics-pipeline-reference-architecture/ <br> https://aws.amazon.com/blogs/industries/aws-releases-smart-meter-data-analytics-platform/ |
| 5 | - Sao lưu các script và chuyển thông số dùng chung sang file cấu hình JSON.<br>- Kiểm thử dữ liệu tháng và tuần mà không cần sửa mã nguồn. | 22/10/2026 | 22/10/2026 | https://www.eia.gov/opendata/documentation.php |
| 6 | - Kiểm thử `-ConfigPath` và xử lý trường hợp thiếu file cấu hình.<br>- Đẩy mã nguồn và README lên GitHub.<br>- Cài đặt AWS CLI và SAM CLI.<br>- Lập dự toán chi phí AWS tại khu vực Singapore. | 23/10/2026 | 23/10/2026 | https://github.com/pb110105/electricity-data-pipeline <br> https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/what-is-sam.html <br> https://calculator.aws/#/estimate?id=b15d336bada5c522a1ed6521fac734952eeb4469 |

### Kết quả đạt được trong tuần 3:

- Xây dựng bốn script PowerShell để thu thập dữ liệu, kiểm tra chất lượng, phân tích sai số dự báo và điều phối pipeline.
- Thu thập dữ liệu CISO theo giờ, gồm nhu cầu điện thực tế (D), dự báo nhu cầu điện ngày hôm trước (DF) và sản lượng phát điện ròng (NG).
- Xác nhận bộ kiểm tra phát hiện được bản ghi trùng, bản ghi thiếu và pipeline dừng khi một bước xử lý thất bại.
- Bổ sung file cấu hình JSON và tham số `-ConfigPath` để thay đổi khoảng dữ liệu mà không cần sửa mã nguồn.
- Kiểm thử thành công hai bộ dữ liệu:

| Khoảng dữ liệu | Số bản ghi | Số giờ so sánh | Kiểm tra chất lượng | MAE (MWh) | WAPE |
| --- | ---: | ---: | --- | ---: | ---: |
| 01–30/09/2026 | 2.160 | 720 | PASS | 2.580,79 | 8,53% |
| 01–07/09/2026 | 504 | 168 | PASS | 2.567,07 | 8,92% |

- Xuất bảng so sánh theo giờ và báo cáo sai số từ dữ liệu dự báo do EIA cung cấp; chưa xây dựng mô hình dự báo riêng.
- Đưa mã nguồn lên GitHub và cài đặt AWS CLI, SAM CLI.
- Phác thảo kiến trúc và lập dự toán bằng AWS Pricing Calculator khoảng **0,32 USD/tháng**, theo khối lượng sử dụng đã cấu hình và ưu đãi Free Tier được áp dụng.
- Hoàn thành pipeline chạy trên máy; chưa triển khai tài nguyên dự án lên AWS.