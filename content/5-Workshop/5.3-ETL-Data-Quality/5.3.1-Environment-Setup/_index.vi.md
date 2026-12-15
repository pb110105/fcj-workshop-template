---
title: "Chuẩn bị môi trường"
date: 2026-12-15
weight: 1
chapter: false
pre: " <b> 5.3.1. </b> "
---

#### 1. Kiểm tra công cụ

Chuẩn bị Python, AWS CLI, Terraform và mã nguồn dự án `urban-aqi-weather-lakehouse-aws`.

Mở PowerShell và kiểm tra:

```powershell
python --version
aws --version
terraform -version
```

Các lệnh cần hiển thị phiên bản của công cụ tương ứng.

![Kiểm tra phiên bản công cụ](/fcj-workshop-template/images/5-Workshop/5.3-ETL-Data-Quality/5.3.1/tools-version.png)

#### 2. Kiểm tra thư mục mã nguồn

Di chuyển đến thư mục dự án. Thay đường dẫn bên dưới nếu lưu dự án ở vị trí khác.

```powershell
cd C:\Users\DELL\Downloads\urban-aqi-weather-lakehouse-aws
```

Kiểm tra các script xử lý dữ liệu:

```powershell
Get-ChildItem .\02-etl-dq\src
```

Các file chính sử dụng trong phần xử lý dữ liệu lịch sử gồm:

- `process_history.py`: Làm sạch dữ liệu lịch sử.
- `join_history_weather.py`: Ghép dữ liệu chất lượng không khí với dữ liệu thời tiết.
- `calculate_history_pm_aqi.py`: Tính AQI lịch sử từ PM2.5 và PM10.

Ngoài ra, thư mục còn chứa các file phục vụ xử lý dữ liệu theo giờ, kiểm tra chất lượng, chuyển đổi dữ liệu, ghi vào DynamoDB và tổng hợp dữ liệu. Trong phần xử lý lịch sử, bạn chỉ cần chạy lần lượt ba file chính nêu trên.

![Thư mục mã nguồn ETL](/fcj-workshop-template/images/5-Workshop/5.3-ETL-Data-Quality/5.3.1/source-files.png)

#### 3. Kiểm tra môi trường Python

Với môi trường đã thiết lập tại `02-etl-dq\.venv`, kiểm tra Python và các thư viện:

```powershell
.\02-etl-dq\.venv\Scripts\python.exe --version
.\02-etl-dq\.venv\Scripts\python.exe -m pip list
```

Sử dụng trực tiếp Python trong môi trường ảo để chạy các script ở phần tiếp theo.

{{% notice note %}}
Nếu chưa có thư mục `.venv`, cần tạo môi trường và cài đầy đủ thư viện theo hướng dẫn mã nguồn trước khi tiếp tục.
{{% /notice %}}

![Kiểm tra môi trường Python](/fcj-workshop-template/images/5-Workshop/5.3-ETL-Data-Quality/5.3.1/python-environment.png)

#### 4. Đăng nhập và kiểm tra truy cập AWS

Đăng nhập bằng profile của dự án:

```powershell
aws login --profile urban-aqi --region ap-southeast-2
```

Hoàn thành đăng nhập trên trình duyệt, sau đó kiểm tra danh tính:

```powershell
aws sts get-caller-identity --profile urban-aqi --region ap-southeast-2 --no-cli-pager
```

Kiểm tra kết quả trả về đúng tài khoản và IAM user được cấp cho mình.

![Kiểm tra danh tính AWS](/fcj-workshop-template/images/5-Workshop/5.3-ETL-Data-Quality/5.3.1/aws-identity.png)

#### 5. Chuẩn bị dữ liệu đầu vào

Dữ liệu OpenAQ và thời tiết cần được thu thập đầy đủ từ phần Ingestion.

Đồng bộ dữ liệu OpenAQ từ tầng Bronze về máy:

```powershell
aws s3 sync "s3://urban-aqi-weather-lakehouse-369904858402/bronze/openaq/" ".\data_bronze\openaq" --profile urban-aqi --region ap-southeast-2 --no-cli-pager
```
{{% notice note %}}
Thay `urban-aqi-weather-lakehouse-369904858402` bằng tên S3 bucket của bạn và `urban-aqi` bằng AWS CLI profile đã cấu hình. Nếu sử dụng region khác, thay `ap-southeast-2` bằng region tương ứng.

Chạy lệnh tại thư mục gốc của dự án để dữ liệu được tải về đúng vị trí `.\data_bronze\openaq`. Tài khoản AWS cần có quyền liệt kê và tải các object trong đường dẫn `bronze/openaq/`.

Nếu sử dụng chung bucket, profile và region như hướng dẫn, bạn có thể giữ nguyên lệnh.
{{% /notice %}}
Kiểm tra các file đã tải:

```powershell
Get-ChildItem .\data_bronze\openaq -Recurse -File |
    Select-Object -First 10 Name, Length |
    Format-Table -AutoSize
```

Đảm bảo dữ liệu thời tiết từ phần Ingestion cũng nằm đúng đường dẫn mà script ghép dữ liệu sử dụng.

![Dữ liệu OpenAQ đã đồng bộ](/fcj-workshop-template/images/5-Workshop/5.3-ETL-Data-Quality/5.3.1/bronze-data.png)