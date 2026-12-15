---
title: "Bảng DynamoDB & Schema"
date: 2026-12-09
weight: 1
chapter: false
pre: " <b> 5.4.1. </b> "
---

## 1. Tạo bảng `aqi_city` trên AWS Management Console

1. Đăng nhập AWS Management Console và kiểm tra góc trên bên phải đang chọn đúng Region **Asia Pacific (Sydney) — `ap-southeast-2`**.
2. Tìm dịch vụ **DynamoDB** → chọn **Tables** → bấm **Create table**.
3. Điền thông số bảng:
   * **Table name:** `aqi_city`
   * **Partition key:** `city` (`String`)
   * **Sort key:** `type` (`String`)
   * **Table settings:** Chọn **Customize settings** → **Table class:** `DynamoDB Standard` → **Read/write capacity settings:** chọn **On-demand** *(quan trọng: dùng On-Demand để tính phí theo lượt đọc/ghi thực tế và nằm gọn trong Always Free, tránh quên giới hạn Provisioned)*.
4. Các tùy chọn còn lại giữ mặc định → bấm **Create table** và chờ trạng thái chuyển sang **Active**.

![Bảng DynamoDB aqi_city tại Region ap-southeast-2](/images/5-Workshop/5.4-Api-Web/dynamodb-aqi-city.png)

---

## 2. Chốt Schema Contract giữa Thành viên 3 và Thành viên 2 (ETL Worker)

Mỗi thành phố trong 5 đô thị (`hanoi`, `hochiminh`, `danang`, `haiphong`, `cantho`) lưu **2 bản ghi** phân biệt bằng Sort Key `type`:

| `type` (Sort Key) | Mục đích | Các thuộc tính chính |
| --- | --- | --- |
| `CURRENT` | Trạng thái quan trắc mới nhất (Worker ghi đè mỗi giờ) | `city`, `type`, `date`, `timestamp`, `aqi_time`, `weather_time`, `station_id`, `station_name`, `lat`, `lon`, `source`, `aqi`, `pm25_aqi`, `pm10_aqi`, `o3_aqi`, `no2_aqi`, `so2_aqi`, `co_aqi`, `temperature_2m`, `relative_humidity_2m`, `wind_speed_10m`, `wind_direction_10m`, `precipitation`, `surface_pressure`, `updated_at` |
| `HISTORY_24H` | Mảng diễn biến 24 giờ gần nhất cho biểu đồ Chart.js | `city`, `type`, `updated_at`, `items` (mảng tối đa 24 mốc giờ sắp xếp tăng dần theo `timestamp`, loại trùng, gồm `timestamp`, `aqi_time`, `aqi`, `pm25_aqi`, `pm10_aqi`, `temperature_2m`, `relative_humidity_2m`, `wind_speed_10m`, `precipitation`) |

> **Thiết kế an toàn với giá trị `null`:** Một số trạm quan trắc không có đủ cảm biến cho tất cả khí thải (ví dụ thiếu `so2_aqi` hoặc `pm10_aqi`). Thành viên 2 có thể ghi trực tiếp `NULL`, còn Query Lambda và giao diện Web của Thành viên 3 tự động hiển thị `--` mà không phát sinh lỗi.

### Hàm chuyển đổi `Decimal` cho ETL Worker của Thành viên 2

Do `boto3.resource("dynamodb")` không nhận trực tiếp kiểu `float` của Python mà yêu cầu `Decimal`, em đã viết sẵn hàm `to_ddb_value()` và `write_to_dynamodb(row)` trong tài liệu bàn giao cho Thành viên 2 (`02-etl-dq/src/handler.py`):

```python
from decimal import Decimal

def to_ddb_value(value):
    if value is None or isinstance(value, (bool, str, Decimal, int)):
        return value
    if isinstance(value, float):
        return Decimal(str(value))
    if isinstance(value, dict):
        return {k: to_ddb_value(v) for k, v in value.items()}
    if isinstance(value, list):
        return [to_ddb_value(v) for v in value]
    return value
```

---

## 3. Nạp dữ liệu mẫu để phát triển song song

Để có thể lập trình và kiểm thử Query Lambda, API Gateway cùng giao diện Web ngay trong lúc Thành viên 2 hoàn thiện luồng ETL, em chạy script nạp sẵn 10 bản ghi mẫu (`5 CURRENT + 5 HISTORY_24H`):

```powershell
python 03-api-web/scripts/seed_sample_data.py --table aqi_city --region ap-southeast-2
```

*(Hoặc có thể thao tác trực tiếp trên AWS Console tại `aqi_city` → **Explore table items** → **Create item**, chuyển sang **JSON view**, tắt nút **View DynamoDB JSON** và dán nội dung hai file `sample_item_hanoi_current.json`, `sample_item_hanoi_history.json`).*
