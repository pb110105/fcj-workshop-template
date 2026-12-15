---
title: "Triển khai ETL theo giờ"
date: 2026-12-15
weight: 3
chapter: false
pre: " <b> 5.3.3. </b> "
---

Trong phần này, bạn sẽ sử dụng Terraform để triển khai thành phần ETL trên AWS. Lambda worker nhận message từ Amazon SQS, kiểm tra chất lượng dữ liệu, lưu kết quả trên Amazon S3 và cập nhật DynamoDB. Dữ liệu không hợp lệ được ghi nhận để kiểm tra và gửi cảnh báo qua Amazon SNS.

#### 1. Chuẩn bị cấu hình triển khai

Mở PowerShell tại thư mục gốc của dự án và thiết lập AWS profile, region:

```powershell
$env:AWS_PROFILE = "urban-aqi"
$env:AWS_REGION = "ap-southeast-2"
```

Kiểm tra danh tính AWS:

```powershell
aws sts get-caller-identity --no-cli-pager
```

Kiểm tra các file cấu hình Terraform:

```powershell
Get-ChildItem .\02-etl-dq\terraform
```

{{% notice note %}}
Thay profile và region bằng thông tin của bạn. Kiểm tra các biến cấu hình trong thư mục Terraform, đặc biệt là tên bucket, SQS queue, bảng DynamoDB và thông tin nhận cảnh báo.

Nếu triển khai vào hệ thống dùng chung của nhóm, sử dụng đúng cấu hình backend và Terraform state của nhóm để quản lý các tài nguyên hiện có.
{{% /notice %}}

![Kiểm tra cấu hình Terraform](/fcj-workshop-template/images/5-Workshop/5.3-ETL-Data-Quality/terraform-config.png)

#### 2. Khởi tạo và kiểm tra Terraform

Khởi tạo Terraform để tải provider và thiết lập backend theo cấu hình dự án:

```powershell
terraform -chdir=02-etl-dq/terraform init
```

Kiểm tra tính hợp lệ của cấu hình:

```powershell
terraform -chdir=02-etl-dq/terraform validate
```

Kết quả kiểm tra cần hiển thị:

```text
Success! The configuration is valid.
```

![Khởi tạo và kiểm tra Terraform](/fcj-workshop-template/images/5-Workshop/5.3-ETL-Data-Quality/terraform-init-validate.png)

#### 3. Xem và áp dụng kế hoạch triển khai

Tạo kế hoạch từ cấu hình hiện tại:

```powershell
terraform "-chdir=02-etl-dq/terraform" plan "-out=hourly-etl.tfplan"
```

Đọc danh sách tài nguyên sẽ được tạo, cập nhật hoặc xóa. Đảm bảo các thay đổi phù hợp với cấu hình ETL trước khi tiếp tục.

Áp dụng kế hoạch vừa tạo:

```powershell
terraform -chdir=02-etl-dq/terraform apply hourly-etl.tfplan
```

Sau khi hoàn tất, Terraform hiển thị `Apply complete!` cùng số lượng tài nguyên đã thay đổi.

{{% notice note %}}
Nếu dự án sử dụng file biến riêng, thêm `-var-file="ten-file.tfvars"` vào lệnh `plan`.

Nếu các tài nguyên đã được triển khai và kế hoạch hiển thị `No changes`, bạn có thể chuyển sang bước kiểm tra trên AWS Console.
{{% /notice %}}

![Kết quả triển khai Terraform](/fcj-workshop-template/images/5-Workshop/5.3-ETL-Data-Quality/terraform-apply.png)

#### 4. Kiểm tra kết nối SQS và Lambda

Mở Amazon SQS Console tại region `ap-southeast-2`:

1. Chọn queue `urban-aqi-ingestion-queue`.
2. Mở tab **Lambda triggers**.
3. Kiểm tra queue được liên kết với function `urban-aqi-etl-worker`.
4. Đảm bảo trạng thái trigger là **Enabled**.

![SQS liên kết với Lambda worker](/fcj-workshop-template/images/5-Workshop/5.3-ETL-Data-Quality/sqs-lambda-trigger.png)

Tiếp theo, mở AWS Lambda Console và chọn function `urban-aqi-etl-worker`.

Trong **Function overview**, kiểm tra Amazon SQS xuất hiện ở phía nguồn kích hoạt.

![Tổng quan Lambda ETL worker](/fcj-workshop-template/images/5-Workshop/5.3-ETL-Data-Quality/overview.png)

{{% notice note %}}
Lambda worker được kích hoạt khi có message trong SQS. Nhịp xử lý theo giờ phụ thuộc vào lịch thu thập và gửi message của phần Ingestion; kết nối SQS–Lambda không tự tạo lịch chạy mỗi giờ.
{{% /notice %}}

#### 5. Kiểm tra nhật ký thực thi

Sau khi phần Ingestion gửi message, mở Lambda:

1. Chọn tab **Monitor**.
2. Chọn **View CloudWatch logs**.
3. Mở log stream mới nhất để xem kết quả xử lý.

Bạn cũng có thể xem log bằng PowerShell:

```powershell
aws logs tail /aws/lambda/urban-aqi-etl-worker --since 1h --format short --profile urban-aqi --region ap-southeast-2 --no-cli-pager
```

Kiểm tra các lần thực thi và thông tin lỗi nếu có. Việc xác minh dữ liệu trên S3, DynamoDB và cảnh báo SNS sẽ được thực hiện trong mục 5.3.4.

![Nhật ký thực thi Lambda worker](/fcj-workshop-template/images/5-Workshop/5.3-ETL-Data-Quality/hourly-etl-logs.png)