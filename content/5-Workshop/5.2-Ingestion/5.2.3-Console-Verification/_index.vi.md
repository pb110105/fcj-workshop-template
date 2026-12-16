---
title : "Kiểm tra & Xác minh Tài nguyên trên AWS Console"
date : "2026-12-07"
weight : 3
chapter : false
pre : " <b> 5.2.3 </b> "
draft : false
---

Sau khi triển khai thành công bằng Terraform và chạy Smoke Test, bạn cần đối chiếu trạng thái thực tế của toàn bộ pipeline trên AWS Management Console tại Region **Asia Pacific (Sydney) ap-southeast-2**.

{{% notice warning %}}
**Nguyên tắc chỉ-đọc (Read-Only):** Tất cả tài nguyên ở phần này đều được quản lý bằng Terraform (`00-infrastructure/`). **Tuyệt đối không chỉnh sửa, xóa hoặc đổi cấu hình trực tiếp trên AWS Console** để tránh gây sai lệch trạng thái (**Terraform State Drift**).
{{% /notice %}}

---

#### 1. Amazon EventBridge Scheduler

1. Truy cập dịch vụ **Amazon EventBridge → Schedules** (chọn Region **ap-southeast-2**).
2. Mở schedule **urban-aqi-hourly-ingestion** (nhóm default) và xác nhận:
   - **State:** Enabled
   - **Schedule expression:** `rate(1 hour)`
   - **Flexible time window:** OFF
   - **Target:** urban-aqi-ingestion-lambda (sử dụng role urban-aqi-eventbridge-scheduler-role).

![EventBridge Scheduler](/fcj-workshop-tempplate/images/5-Workshop/5.2-Ingestion/04-eventbridge-scheduler.png)

---

#### 2. AWS Lambda Configuration & CloudWatch Logs

1. Truy cập **AWS Lambda → Functions → urban-aqi-ingestion-lambda**.
2. Kiểm tra tab **Configuration**:
   - **Runtime:** Python 3.12
   - **Timeout:** 30 sec | **Memory:** 128 MB
   - **Environment variables:** SSM_API_KEY_PARAM (`/urban-aqi/aqicn-api-key`) và SQS_QUEUE_URL
   - **Execution role:** urban-aqi-ingestion-lambda-role | **VPC:** Không gắn VPC.

![Lambda Configuration](/fcj-workshop-tempplate/images/5-Workshop/5.2-Ingestion/05-lambda-config.png)

3. Chuyển sang tab **Monitor → View CloudWatch logs** (Log group `/aws/lambda/urban-aqi-ingestion-lambda`) để kiểm tra log lần chạy gần nhất có dòng:
   Ingestion summary: {"success": ["hanoi", "hochiminh", "danang", "haiphong", "cantho"], "failed": []}.

![Lambda CloudWatch Logs](/fcj-workshop-tempplate/images/5-Workshop/5.2-Ingestion/06-lambda-logs.png)

---

#### 3. Amazon SQS Queues & Sample JSON Message

1. Truy cập **Amazon SQS → Queues** và kiểm tra đồng thời hai hàng đợi:
   - **urban-aqi-ingestion-queue:** Có bản tin khả dụng (Messages available), `Visibility timeout = 180 seconds`, **Dead-letter queue** trỏ về urban-aqi-ingestion-dlq với `Maximum receives = 3`.
   - **urban-aqi-ingestion-dlq:** Số bản tin lỗi bằng **0**.

![SQS Queues](/fcj-workshop-tempplate/images/5-Workshop/5.2-Ingestion/07-sqs-queues.png)

2. Chọn urban-aqi-ingestion-queue → nhấn **Send and receive messages → Poll for messages**, bấm vào một bản tin để kiểm tra cấu trúc JSON gồm city, partition, aqi_data, weather_data và source.

{{% notice warning %}}
**Không bấm Delete sau khi Poll:** Chỉ xem nội dung bản tin rồi đóng cửa sổ. Việc bấm **Delete** sẽ xóa mất dữ liệu mẫu đang chờ tầng Silver ETL (Thành viên 2) tiêu thụ.
{{% /notice %}}

![SQS Sample Message](/fcj-workshop-tempplate/images/5-Workshop/5.2-Ingestion/08-sqs-sample-message.png)

---

#### 4. Amazon CloudWatch Alarm

1. Truy cập **Amazon CloudWatch → Alarms → All alarms**.
2. Mở **urban-aqi-ingestion-dlq-alarm** và xác nhận trạng thái là **OK** (ngưỡng cảnh báo `ApproximateNumberOfMessagesVisible >= 1` trong 1 chu kỳ 5 phút, xử lý thiếu dữ liệu notBreaching).

![CloudWatch Alarm](/fcj-workshop-tempplate/images/5-Workshop/5.2-Ingestion/09-cloudwatch-alarm.png)

---

{{% notice tip %}}
**Hoàn tất Giai đoạn 1 (Ingestion & Bronze):** Bạn đã hoàn thành toàn bộ phần Ingestion gồm **9.858 objects** lịch sử trên S3 `bronze/` và pipeline hàng giờ đẩy bản tin JSON vào SQS. Toàn bộ s3_bronze_uri, sqs_queue_url và **5 quy tắc làm sạch** ở Mục 5.2.1 đã sẵn sàng bàn giao cho **Giai đoạn 2: Silver/Gold ETL**.
{{% /notice %}}
