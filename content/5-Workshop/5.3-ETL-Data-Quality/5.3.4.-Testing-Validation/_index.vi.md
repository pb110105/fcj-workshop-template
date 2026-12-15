---
title: "Kiểm thử và xác minh kết quả"
date: 2026-12-15
weight: 4
chapter: false
pre: " <b> 5.3.4. </b> "
---

Trong phần này, bạn sẽ kiểm thử luồng ETL với dữ liệu hợp lệ và dữ liệu lỗi, sau đó kiểm tra kết quả trên Amazon S3, DynamoDB, CloudWatch và thông báo qua Amazon SNS.

#### 1. Chuẩn bị dữ liệu kiểm thử

Chuẩn bị hai message JSON theo cấu trúc đầu vào của Lambda worker:

- **Message hợp lệ:** Sử dụng dữ liệu mẫu từ phần Ingestion, đáp ứng các quy tắc trong `validation.py`.
- **Message lỗi:** Sao chép message hợp lệ và thay giá trị `aqi_data.aqi_time` thành `invalid-time`. Giữ nguyên các trường còn lại để kiểm tra riêng lỗi thời gian.

{{% notice note %}}
Sử dụng dữ liệu kiểm thử được nhóm thống nhất vì message hợp lệ có thể cập nhật dữ liệu trong DynamoDB. Không đưa API key hoặc thông tin đăng nhập vào message.
{{% /notice %}}

#### 2. Gửi message hợp lệ

Tại thư mục gốc của dự án, kiểm tra message mẫu:

```powershell
.\02-etl-dq\.venv\Scripts\python.exe .\02-etl-dq\src\validation.py --file .\02-etl-dq\sample_message.json
```

Kết quả cần hiển thị `PASS` và danh sách `errors` rỗng.

Sao chép nội dung JSON vào clipboard:

```powershell
Get-Content .\02-etl-dq\sample_message.json -Raw | Set-Clipboard
```
![Lấy message hợp lệ](/fcj-workshop-template/images/5-Workshop/5.3-ETL-Data-Quality/take-valid-message.png)

Quay lại SQS Console, dán vào ô **Message body** bằng `Ctrl + V`, giữ **Delivery delay = 0 Seconds**, để trống **Message group ID** và chọn **Send message**.

Mở Amazon SQS Console tại region `ap-southeast-2`:

1. Chọn queue `urban-aqi-ingestion-queue`.
2. Chọn **Send and receive messages**.
3. Trong **Message body**, dán message JSON hợp lệ đã được lấy ở phía trên.
4. Chọn **Send message**.
5. Chọn **View sent message details** và ghi lại **Message ID** và thời điểm gửi để đối chiếu kết quả.

Lambda worker sẽ nhận message thông qua trigger đã cấu hình.

![Gửi message hợp lệ vào SQS](/fcj-workshop-template/images/5-Workshop/5.3-ETL-Data-Quality/send-valid-message.png)

#### 3. Kiểm tra kết quả trên Amazon S3

Mở Amazon S3 Console và chọn bucket của dự án.

Kiểm tra các vị trí sau:

- `bronze/worker_messages/`: Message đầu vào được lưu lại.
- `reports/data_quality/`: Báo cáo kiểm tra chất lượng dữ liệu.
- `silver/api_weather`: Dữ liệu Parquet đầu ra theo đường dẫn được cấu hình trong worker.

Mở báo cáo tương ứng với message vừa gửi để kiểm tra kết quả xác thực. Đối chiếu thời gian cập nhật và mã định danh trong log hoặc báo cáo để tránh nhầm với dữ liệu từ các lần chạy trước.

![Kết quả Message đầu vào](/fcj-workshop-template/images/5-Workshop/5.3-ETL-Data-Quality/s3-bronze.png)
![Kết quả kiểm tra chất lượng dữ liệu](/fcj-workshop-template/images/5-Workshop/5.3-ETL-Data-Quality/s3-data-quality.png)
![Kết quả dữ liệu đầu ra](/fcj-workshop-template/images/5-Workshop/5.3-ETL-Data-Quality/s3-silver.png)
#### 4. Kiểm tra dữ liệu trong DynamoDB

Mở Amazon DynamoDB Console:

1. Chọn **Tables**.
2. Chọn bảng `aqi_city`.
3. Chọn **Explore table items**.
4. Tìm dữ liệu của thành phố trong message kiểm thử.
5. Kiểm tra các bản ghi `CURRENT` và `HISTORY_24H`, đối chiếu thời gian và giá trị với dữ liệu đã gửi.

Bạn cũng có thể xem dữ liệu bằng PowerShell:

```powershell
aws dynamodb scan --table-name aqi_city --consistent-read --profile urban-aqi --region ap-southeast-2 --no-cli-pager
```

{{% notice note %}}
Nếu worker có quy tắc bỏ qua dữ liệu cũ hoặc trùng lặp, message gửi lại có thể không làm thay đổi bản ghi hiện tại. Đối chiếu log và quy tắc trong mã nguồn khi kiểm tra.
{{% /notice %}}

![Dữ liệu sau xử lý trong DynamoDB](/fcj-workshop-template/images/5-Workshop/5.3-ETL-Data-Quality/dynamodb-results.png)

#### 5. Kiểm thử dữ liệu lỗi và cảnh báo SNS

Quay lại trang **Send and receive messages** của queue `urban-aqi-ingestion-queue`.

1. Dán message lỗi đã chuẩn bị ở bước 1.
2. Kiểm tra `aqi_data.aqi_time` có giá trị `invalid-time`.
3. Chọn **Send message**.
4. Mở báo cáo mới trong `reports/data_quality/` trên S3.
5. Kiểm tra báo cáo ghi nhận lỗi thời gian.
6. Kiểm tra hộp thư đã đăng ký nhận cảnh báo SNS.

Thông báo cần thể hiện thông tin lỗi và đường dẫn đến message gốc, báo cáo chất lượng để hỗ trợ kiểm tra.

{{% notice note %}}
Địa chỉ email phải được đăng ký với topic `urban-aqi-data-quality-alerts` và đã xác nhận subscription. Nếu chưa nhận thông báo, kiểm tra trạng thái subscription và thư mục Spam.
{{% /notice %}}

![Báo cáo phát hiện dữ liệu lỗi](/fcj-workshop-template/images/5-Workshop/5.3-ETL-Data-Quality/invalid-data-report.png)

![Email cảnh báo chất lượng dữ liệu từ SNS](/fcj-workshop-template/images/5-Workshop/5.3-ETL-Data-Quality/sns-quality-alert.png)

#### 6. Đối chiếu nhật ký và kết quả kiểm thử

Xem log của Lambda worker:

```powershell
aws logs tail /aws/lambda/urban-aqi-etl-worker --since 30m --format short --profile urban-aqi --region ap-southeast-2 --no-cli-pager
```

Đối chiếu log, báo cáo chất lượng và dữ liệu đầu ra theo từng message.

| Trường hợp | Kết quả cần kiểm tra |
| --- | --- |
| Message hợp lệ | Có báo cáo chất lượng, dữ liệu Parquet trên S3 và cập nhật DynamoDB theo quy tắc của worker |
| Message có thời gian không hợp lệ | Báo cáo ghi nhận lỗi tại `aqi_data.aqi_time`, dữ liệu lỗi không được ghi vào đầu ra hợp lệ |
| Cảnh báo chất lượng dữ liệu | Email SNS chứa thông tin lỗi và đường dẫn liên quan |

![Logs Lambda](/fcj-workshop-template/images/5-Workshop/5.3-ETL-Data-Quality/log-lambda.png)

{{% notice note %}}
Dòng log `Processed message` cho biết worker đã xử lý message theo mã nguồn. Cần kiểm tra thêm báo cáo chất lượng và dữ liệu đầu ra để xác định message hợp lệ hay bị từ chối.
{{% /notice %}}