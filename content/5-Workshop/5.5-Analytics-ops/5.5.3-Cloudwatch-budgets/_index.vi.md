---
title: "Giám sát CloudWatch"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 5.5.3. </b> "
---

Amazon CloudWatch là dịch vụ giám sát tập trung (Metrics, Logs, Alarms, Dashboards) giúp theo dõi tình trạng vận hành theo thời gian thực của toàn bộ tài nguyên AWS trong hệ thống.

## 1. Import bảng giám sát tập trung CloudWatch Dashboard

{{% notice note %}}
**Tại sao cần CloudWatch Dashboard tập trung?** Thay vì phải mở kiểm tra rời rạc từng trang dịch vụ (Lambda, SQS, SNS, API Gateway, DynamoDB), gom toàn bộ 9 biểu đồ theo dõi sức khỏe của cả 4 phần về một màn hình duy nhất giúp phát hiện ngay lỗi xử lý hoặc tắc nghẽn hàng đợi. AWS Always Free cung cấp miễn phí 3 custom dashboard (tối đa 50 metrics/dashboard) và 10 cảnh báo chuẩn mỗi tháng.
{{% /notice %}}

1. Truy cập **Amazon CloudWatch → Dashboards → Create dashboard** tại vùng **Asia Pacific (Sydney) — ap-southeast-2**, đặt tên **urban-aqi-pj-dashboard** và bấm **Cancel** ở hộp thoại thêm widget ban đầu.
2. Ở góc trên bên phải, chọn **Actions → View/edit source**, dán nội dung tệp 04-analytics-ops/monitoring/cloudwatch-dashboard.json (gồm 1 thanh tiêu đề và 9 biểu đồ đối xứng 3×3), bấm **Update** rồi **Save**.
3. Chuyển trục thời gian sang giờ địa phương Việt Nam (**Local timezone — UTC+07:00**), bấm **Apply** và **Save**.

9 biểu đồ được chia thành 3 hàng rõ ràng:
* **Hàng 1 — Compute (4 hàm Lambda):** Số lượt chạy (Invocations), số lỗi (Errors) và thời gian thực thi trung bình (Execution Time) của 4 hàm: Ingestion, ETL Worker, Gold Daily và Query API.
* **Hàng 2 — Messaging & Data Quality:** Lưu lượng tin nhắn trên hàng đợi chính SQS, trạng thái cảnh báo của Dead-Letter Queue (urban-aqi-ingestion-dlq-alarm), và thống kê email cảnh báo dữ liệu bẩn trên Amazon SNS (ô SNS hiển thị No data available khi dữ liệu sạch vì CloudWatch chỉ ghi nhận điểm dữ liệu vào đúng lúc SNS gửi thư).
* **Hàng 3 — Public API & Hot Storage:** Tổng lượt truy cập, tỷ lệ lỗi 4XX/5XX, độ trễ phản hồi của REST API Gateway, cùng công suất đọc/ghi và độ trễ của bảng aqi_city trên Amazon DynamoDB.

## 2. Kiểm tra vận hành thực tế (khung 12 giờ & 1 ngày)

Kiểm tra Dashboard trên cả 2 khung thời gian **12 giờ (12h)** và **1 ngày (1d)** theo giờ Việt Nam xác nhận toàn bộ 4 hàm Lambda chạy ổn định không phát sinh lỗi (**Errors = 0**), cảnh báo hàng đợi lỗi ở trạng thái an toàn (**OK**), cổng REST API và DynamoDB phản hồi bình thường.

![CloudWatch Dashboard urban-aqi-pj-dashboard — khung 12 giờ (UTC+07:00)](/fcj-workshop-template/images/5-Workshop/5.5-Analytics-ops/07-cloudwatch-dashboard-12h.png)

![CloudWatch Dashboard urban-aqi-pj-dashboard — khung 1 ngày (UTC+07:00)](/fcj-workshop-template/images/5-Workshop/5.5-Analytics-ops/07b-cloudwatch-dashboard-1d.png)

*Lưu ý: Cảnh báo hàng đợi lỗi `urban-aqi-ingestion-dlq-alarm` đã được triển khai bằng Terraform ở Mục 5.2.3, và các lớp kiểm soát ngân sách (AWS Budgets & FinOps) được quản trị tập trung trên Management Account ở Mục 5.4.6.*
