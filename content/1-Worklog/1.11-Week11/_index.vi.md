---
title: "Worklog Tuần 11"
date: 2026-12-14
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Mục tiêu tuần 11:

- Hoàn thiện phần xử lý và kiểm tra chất lượng dữ liệu cho dự án Urban AQI & Weather Data Lakehouse.
- Kiểm tra kết nối giữa các thành phần Ingestion, ETL và API/Web.
- Thực hành theo dõi lỗi, kiểm tra dữ liệu và cảnh báo trên AWS.
- Bổ sung hướng dẫn workshop, bài blog và thông tin sự kiện.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Rà soát mã nguồn ETL và cấu trúc message đầu vào. Trao đổi với các thành viên về tên trường dữ liệu, định dạng thời gian và đường dẫn lưu trên S3. | 14/12/2026 | 14/12/2026 | Mã nguồn dự án và trao đổi trong nhóm |
| 3 | Chạy các script làm sạch dữ liệu OpenAQ, ghép dữ liệu thời tiết và tính AQI lịch sử. Đọc báo cáo chất lượng, kiểm tra các file Parquet đầu ra. | 15/12/2026 | 15/12/2026 | Các script trong `02-etl-dq/src` và báo cáo xử lý dữ liệu |
| 4 | Kiểm tra cấu hình Terraform, kết nối SQS với Lambda worker. Gửi message hợp lệ và message sai thời gian để kiểm tra dữ liệu trên S3, DynamoDB và cảnh báo SNS. | 16/12/2026 | 16/12/2026 | Terraform, AWS Console và dữ liệu kiểm thử |
| 5 | Kiểm tra log Lambda trên CloudWatch và đối chiếu với kết quả xử lý. Xem lại cách IAM Role và STS cấp quyền tạm thời; bổ sung nội dung cho bài blog kỹ thuật. | 17/12/2026 | 17/12/2026 | CloudWatch Logs, mã nguồn worker và tài liệu AWS IAM |
| 6 | Kiểm tra lại luồng xử lý cùng nhóm. Bổ sung ảnh và các bước thực hiện trong workshop; sửa đường dẫn ảnh, cập nhật ba sự kiện đã tham gia và rà soát bản tiếng Anh. | 18/12/2026 | 18/12/2026 | Website workshop, mã nguồn báo cáo và các bài thu hoạch sự kiện |

### Kết quả đạt được trong tuần 11:

- Chạy được ba bước xử lý dữ liệu lịch sử và kiểm tra các file kết quả.
- Kiểm tra được luồng SQS → Lambda, dữ liệu lưu trên S3 và các bản ghi trong DynamoDB.
- Thử dữ liệu sai định dạng thời gian và kiểm tra báo cáo lỗi, email cảnh báo SNS.
- Biết cách đối chiếu log với dữ liệu đầu ra khi kiểm tra một lần chạy.
- Bổ sung hướng dẫn phần ETL/DQ và sửa một số lỗi hiển thị ảnh trên website.
- Cập nhật nội dung ba sự kiện và tiếp tục hoàn thiện các bài blog kỹ thuật.