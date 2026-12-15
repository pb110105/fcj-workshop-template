---
title: "Xử lý dữ liệu lịch sử"
date: 2026-12-15
weight: 2
chapter: false
pre: " <b> 5.3.2. </b> "
---

Trong phần này, bạn sẽ chạy lần lượt ba script để làm sạch dữ liệu OpenAQ, ghép dữ liệu thời tiết và tính AQI lịch sử từ PM2.5 và PM10.

#### 1. Chuẩn bị chạy

Mở PowerShell tại thư mục gốc của dự án:

```powershell
cd C:\Users\DELL\Downloads\urban-aqi-weather-lakehouse-aws
```

{{% notice note %}}
Thay đường dẫn trên bằng vị trí lưu dự án của bạn. Đảm bảo đã chuẩn bị môi trường Python và dữ liệu đầu vào theo mục 5.3.1.
{{% /notice %}}

#### 2. Làm sạch dữ liệu OpenAQ

Chạy script xử lý dữ liệu lịch sử:

```powershell
.\02-etl-dq\.venv\Scripts\python.exe .\02-etl-dq\src\process_history.py
```

Script kiểm tra và làm sạch dữ liệu đầu vào, đồng thời xuất dữ liệu hợp lệ, dữ liệu bị loại và báo cáo chất lượng.

Kiểm tra các file kết quả tại `02-etl-dq/history_all_local/`:

- `openaq_clean.parquet`: Dữ liệu sau khi làm sạch.
- `quality_summary.json`: Báo cáo chất lượng dữ liệu.
- `openaq_quarantine.jsonl`: Các bản ghi bị loại trong quá trình xử lý.

![Kết quả làm sạch dữ liệu lịch sử](/fcj-workshop-template/images/5-Workshop/5.3-ETL-Data-Quality/process-history.png)

#### 3. Ghép dữ liệu thời tiết

Sau khi bước làm sạch hoàn tất, chạy:

```powershell
.\02-etl-dq\.venv\Scripts\python.exe .\02-etl-dq\src\join_history_weather.py
```

Script ghép dữ liệu chất lượng không khí với dữ liệu thời tiết theo trạm và thời gian quan sát.

Các file kết quả gồm:

- `openaq_weather_joined.parquet`: Dữ liệu chất lượng không khí đã ghép với thời tiết.
- `join_quality_summary.json`: Báo cáo kết quả ghép dữ liệu.

![Kết quả ghép dữ liệu thời tiết](/fcj-workshop-template/images/5-Workshop/5.3-ETL-Data-Quality/join-history-weather.png)

#### 4. Tính AQI lịch sử

Chạy script tính AQI từ dữ liệu PM2.5 và PM10:

```powershell
.\02-etl-dq\.venv\Scripts\python.exe .\02-etl-dq\src\calculate_history_pm_aqi.py
```

Script tổng hợp dữ liệu theo ngày và tính AQI theo điều kiện dữ liệu được quy định trong mã nguồn.

Các file kết quả gồm:

- `openaq_pm_daily_aqi.parquet`: Kết quả AQI theo ngày.
- `pm_aqi_quality_summary.json`: Báo cáo chất lượng và kết quả tính AQI.

![Kết quả tính AQI lịch sử](/fcj-workshop-template/images/5-Workshop/5.3-ETL-Data-Quality/calculate-history-aqi.png)

#### 5. Kiểm tra kết quả

Liệt kê các file đầu ra:

```powershell
Get-ChildItem .\02-etl-dq\history_all_local -File |
    Select-Object Name, Length |
    Format-Table -AutoSize
```

Đọc các báo cáo để kiểm tra số lượng bản ghi và kết quả xử lý:

```powershell
Get-Content .\02-etl-dq\history_all_local\quality_summary.json
Get-Content .\02-etl-dq\history_all_local\join_quality_summary.json
Get-Content .\02-etl-dq\history_all_local\pm_aqi_quality_summary.json
```

![Các file kết quả xử lý dữ liệu lịch sử](/fcj-workshop-template/images/5-Workshop/5.3-ETL-Data-Quality/history-output.png)

{{% notice note %}}
Các bước trên chạy trên máy tính và lưu kết quả cục bộ. Để xem kết quả trên Amazon S3, cần tải các file đầu ra lên bucket.
{{% /notice %}}