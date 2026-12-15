---
title : "Thu thập & Kiểm toán Dữ liệu Lịch sử (Historical Batch)"
date : "2026-12-07"
weight : 1
chapter : false
pre : " <b> 5.2.1 </b> "
draft : true
---

Trong bước này, bạn sẽ thu thập dữ liệu lịch sử giai đoạn **2024–2026** từ hai nguồn mở, kiểm toán toàn bộ dữ liệu thô ở local bằng Python, khởi tạo S3 Lakehouse Bucket bằng Terraform và đồng bộ lên tầng **Bronze** tại Region **`ap-southeast-2`**.

---

#### 1. Hai nguồn dữ liệu lịch sử (2024–2026)

1. **OpenAQ API v3 + OpenAQ Public S3 Archive:**
   - Truy vấn danh sách trạm tại Việt Nam (`iso=VN`) từ `https://api.openaq.org/v3/locations`, lọc các trạm còn hoạt động từ `2024-01-01` trở đi và có thời gian hoạt động `>= 30` ngày (`MIN_ACTIVE_DAYS = 30`).
   - Tải trực tiếp các file đo đạc `.csv.gz` giai đoạn `2024-01` đến `2026-11` từ kho lưu trữ công khai **`s3://openaq-data-archive`** (Region `us-east-1`) bằng kết nối ẩn danh `UNSIGNED` (`botocore.UNSIGNED`), không tốn chi phí hay yêu cầu quyền đặc biệt.
2. **Open-Meteo Historical Weather API:**
   - Truy vấn `https://archive-api.open-meteo.com/v1/archive` theo tọa độ `(lat, lon)` của từng trạm với 6 biến khí tượng theo giờ: `temperature_2m`, `relative_humidity_2m`, `wind_speed_10m`, `wind_direction_10m`, `precipitation`, `surface_pressure`.
   - Dữ liệu được yêu cầu ở múi giờ **`UTC`** và chia thành 3 khoảng năm để tránh timeout (`2024`, `2025`, `2026`). Riêng partition `year=2024` được **lùi ngày bắt đầu về `2023-12-31`** (`2023-12-31` → `2024-12-31`) để bù lệch múi giờ `+07:00` khi join với OpenAQ; năm `2025` lấy từ `2025-01-01` → `2025-12-31`; năm `2026` lấy từ `2026-01-01` → `2026-11-25`.

---

#### 2. Chạy tuần tự 4 script Python thu thập & kiểm toán

Di chuyển vào thư mục `01-ingestion/` và thiết lập biến môi trường `OPENAQ_API_KEY` trong PowerShell trước khi chạy script đầu tiên.

{{% notice warning %}}
**Bảo mật thông tin nhạy cảm:** Không hard-code `OPENAQ_API_KEY` vào mã nguồn hay commit file `.env` lên Git. Luôn truyền API Key qua biến môi trường hoặc file `.env` đã nằm trong `.gitignore`.
{{% /notice %}}

```powershell
cd 01-ingestion

# Đặt OpenAQ API Key qua biến môi trường PowerShell (hoặc lưu trong file .env ở thư mục gốc)
$env:OPENAQ_API_KEY = "<YOUR_OPENAQ_API_KEY>"

# Bước 1: Lấy danh sách trạm hợp lệ (>= 30 ngày) -> data_bronze/openaq/metadata/stations_vn.json
python 01_get_stations.py

# Bước 2: Tải dữ liệu OpenAQ (.csv.gz) từ s3://openaq-data-archive (chế độ ẩn danh UNSIGNED)
python 02_download_openaq.py

# Bước 3: Tải dữ liệu thời tiết theo giờ từ Open-Meteo Archive API (có cơ chế retry & backoff)
python 03_download_open_meteo.py

# Bước 4: Kiểm toán toàn bộ dữ liệu Bronze -> xuất bronze_audit_report.csv ở thư mục gốc
python 04_audit_bronze.py
```

{{% notice tip %}}
**Tải song song theo nhóm:** Cả `02_download_openaq.py` và `03_download_open_meteo.py` đều hỗ trợ cờ `--part <1..N> --total-parts <N>` (và `--dry-run` để xem trước) nhằm chia đều danh sách trạm cho nhiều thành viên chạy song song.
{{% /notice %}}

---

#### 3. Kết quả kiểm toán từ `bronze_audit_report.csv`

Sau khi chạy `04_audit_bronze.py`, báo cáo `bronze_audit_report.csv` ghi nhận các thông số thực tế của toàn bộ tập dữ liệu Bronze như sau:

| Chỉ số kiểm toán | Giá trị thực tế | Ghi chú |
| :--- | :--- | :--- |
| **Số trạm hợp lệ** | **34 trạm** | Đạt điều kiện hoạt động `>= 30` ngày từ `2024-01-01` |
| **File OpenAQ (`.csv.gz`)** | **9.755 file** | **2.224.104 dòng** đo đạc, **0 dòng null** |
| **File Open-Meteo (`.json`)** | **102 file** | 34 trạm × 3 năm (`2024`, `2025`, `2026`) |
| **File Metadata** | **1 file** | `data_bronze/openaq/metadata/stations_vn.json` |
| **Tổng dung lượng & Objects S3** | **9.858 objects (~59,5 MB)** | Đồng bộ lên `s3://urban-aqi-weather-lakehouse-<ACCOUNT_ID>/bronze/` |

Chi tiết các trạm có bất thường được phát hiện trong quá trình kiểm toán:

| `station_id` | Tên trạm | Vấn đề phát hiện trong `bronze_audit_report.csv` |
| :--- | :--- | :--- |
| `7440` | US Diplomatic Post: Ho Chi Minh City | `100.0%` giá trị âm (`-999`) |
| `7441`, `2161292`, `2161306` | Hanoi, Số 46 phố Lưu Quang Vũ, Minh Khai - Bắc Từ Liêm | Chứa một phần giá trị âm (`14.17%`, `2.51%`, `0.02%`) |
| `3276359`, `6068138`, `6123215` | CMT8, Care Centre, Dragon | Trạm low-cost có thêm chỉ số `pm1`, `relativehumidity`, `temperature`, `um003` và bị trống `city_raw` |
| `7441` | Hanoi | Bị `N/A` trường `city_raw` |
| `4946811`, `4946812`, `4946813` | 556 Nguyễn Văn Cừ, Công viên Nhân Chính, Số 1 Giải Phóng | Ghi dữ liệu ở phút lẻ, tổng **1.556.642 dòng** (**69,99%** toàn bộ dữ liệu) |

---

#### 4. Năm (5) quy tắc làm sạch bàn giao cho tầng Silver

Kết quả kiểm toán Bronze xác định rõ **5 quy tắc làm sạch bắt buộc** cho pipeline ETL tầng Silver ở Giai đoạn 2:

1. **Lọc giá trị âm (`value >= 0`):** Loại bỏ hoàn toàn các bản ghi lỗi cảm biến âm (trạm `7440` lỗi `-999` 100%; các trạm `7441`, `2161292`, `2161306` có một phần giá trị âm).
2. **Lọc cứng danh sách chỉ số trước khi pivot:** Chỉ giữ lại `parameter IN ('pm25', 'pm10', 'o3', 'no2', 'so2', 'co')` trước khi xoay bảng (3 trạm low-cost `3276359`, `6068138`, `6123215` phát sinh thêm `pm1`, `relativehumidity`, `temperature`, `um003`).
3. **Chuẩn hóa mốc thời gian về giờ `UTC`:** Chuyển đổi timestamp của OpenAQ (`+07:00`) về `UTC`, thực hiện `date_trunc('hour')` và tính `AVG(value)` theo nhóm `(station_id, hour_utc, parameter)` (do cụm trạm `4946811–4946813` ghi ở phút lẻ, chiếm **69,99%** tổng số dòng).
4. **Ánh xạ lại trường `city` theo tọa độ `(lat, lon)`:** Điền lại `city` cho 4 trạm bị `NULL`/`N/A` (`7441`, `3276359`, `6068138`, `6123215`).
5. **Xử lý lệch 5 ngày cuối tháng 11/2026:** OpenAQ có dữ liệu đến `2026-11-30` trong khi Open-Meteo dừng ở `2026-11-25` → thực hiện `LEFT JOIN` hoặc lọc mốc thời gian `<= 2026-11-25`.

---

#### 5. Tạo S3 Bucket bằng Terraform (`main.tf`) & Đồng bộ lên `bronze/`

File `00-infrastructure/main.tf` định nghĩa S3 Bucket `urban-aqi-weather-lakehouse-<ACCOUNT_ID>` kèm cấu hình chặn truy cập công khai (`aws_s3_bucket_public_access_block`) tại Region `ap-southeast-2` và xuất ra output `s3_bronze_uri`.

Chạy các lệnh PowerShell sau để tạo Bucket (sử dụng `-target` để tạo riêng tài nguyên S3 trước khi triển khai toàn bộ pipeline hàng giờ ở Mục 2.2) và đồng bộ thư mục `data_bronze`:

```powershell
cd ..\00-infrastructure

terraform init
terraform apply `
  -target=aws_s3_bucket.bronze_lakehouse `
  -target=aws_s3_bucket_public_access_block.bronze_lakehouse `
  -auto-approve

$BRONZE_URI = terraform output -raw s3_bronze_uri
Write-Output "Bronze URI: $BRONZE_URI"

aws s3 sync ..\data_bronze $BRONZE_URI --region ap-southeast-2
```

Kiểm tra lại tổng số object và dung lượng đã đồng bộ trên S3:

```powershell
aws s3 ls $BRONZE_URI --recursive --summarize --region ap-southeast-2 | Select-Object -Last 2
```

Kết quả mong đợi hiển thị **`Total Objects: 9858`** (~59,5 MiB). Bạn có thể đối chiếu trên AWS S3 Console như hình minh họa bên dưới:

![S3 Bronze Objects](/images/2-Ingestion/01-s3-bronze-objects.png)
