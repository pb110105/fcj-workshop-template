---
title: "Kiểm thử, Live Demo & Clean-up"
date: 2026-12-15
weight: 5
chapter: false
pre: " <b> 5.4.5. </b> "
---

## 1. Kiểm thử Unit Test cho Query Lambda

File `03-api-web/tests/test_query_lambda.py` kiểm thử ngoại tuyến toàn bộ logic xử lý của Query Lambda bằng mock DynamoDB:

```powershell
python -m unittest 03-api-web/tests/test_query_lambda.py -v
```

Các kịch bản đã kiểm thử:
* **`test_classify_aqi_us_epa_all_levels`:** Kiểm tra đủ 6 ngưỡng US EPA (`0–50`, `51–100`, `101–150`, `151–200`, `201–300`, `301+`) cùng các trường hợp biên `None`, số âm và boolean.
* **`test_get_city_v1_and_v2_decimal_and_null_safe`:** Xác nhận tương thích sự kiện REST API v1 và HTTP API v2, chuyển đổi `Decimal` sang `int`/`float`, xử lý an toàn trường chất ô nhiễm bị thiếu (`None`) và cắt đúng tối đa 24 mốc giờ tăng dần.
* **`test_get_all_cities_and_missing_query_param`:** Bảo đảm `city=all` (hoặc không truyền `city`) trả về danh sách theo đúng thứ tự 5 thành phố.
* **`test_options_cors_preflight`, `test_invalid_city_returns_400`, `test_missing_city_data_returns_404`:** Kiểm tra phản hồi CORS preflight và mã lỗi `400`/`404`.

---

## 2. Tích hợp End-to-End & Nghiệm thu Live Demo HTTPS

Sau khi Thành viên 1 (Ingestion) và Thành viên 2 (ETL Worker) kết nối dữ liệu thật vào bảng `aqi_city` (10 items / ~28.5 KB cập nhật mỗi giờ), trang Web HTTPS trên CloudFront (`https://d3jno4jzd8ctqc.cloudfront.net`) đã vận hành ổn định với kết quả đo thực tế:

* **Thời gian xử lý Query Lambda:** **`14.18 ms`** (đạt mục tiêu `< 50 ms`), tổng thời gian tải trang hoàn chỉnh **`208 ms`**.
* **Thẻ KPI AQI & Thời tiết hiện tại:** Hiển thị mức cảnh báo theo chuẩn US EPA (`117 - Kém` tại Hà Nội lúc `06:29 15-12`, đồng bộ hệ thống lúc `09:51 15-12`), khuyến nghị sức khỏe, các chỉ số thành phần an toàn khi thiếu cảm biến (`--`) và 6 thông số khí tượng từ Open-Meteo (`17.1 °C`, độ ẩm `86%`, gió `9.4 km/h`).

![Giao diện Web Live - Chỉ số AQI hiện tại và Thời tiết](/images/5-Workshop/5.4-Api-Web/website-1-kpi.png)

* **Biểu đồ diễn biến AQI 24 giờ gần nhất (Chart.js):** Vẽ đường xu hướng 24 mốc giờ (`UTC+7`) với điểm dữ liệu tô màu theo đúng 6 mức US EPA và tooltip tương tác khi di chuột.

![Giao diện Web Live - Biểu đồ diễn biến AQI 24 giờ](/images/5-Workshop/5.4-Api-Web/website-2-chart24h.png)

* **Bảng so sánh nhanh 5 đô thị & Thang đo US EPA:** Cho phép so sánh song song Hà Nội, TP. Hồ Chí Minh, Đà Nẵng, Hải Phòng, Cần Thơ và bấm chọn từng dòng để xem biểu đồ chi tiết.

![Giao diện Web Live - Bảng so sánh 5 thành phố và Thang đo US EPA](/images/5-Workshop/5.4-Api-Web/website-3-comparison.png)

---

## 3. Quy trình dọn dẹp tài nguyên Phần 3 (Clean-up)

Sau khi hoàn tất chấm điểm và nghiệm thu cuối khóa, thực hiện xóa tài nguyên của Thành viên 3 theo đúng thứ tự sau để tránh sót tài nguyên phát sinh chi phí:

1. **Amazon CloudFront:** Vào Distribution → bấm **Disable** → chờ trạng thái chuyển sang `Disabled` → bấm **Delete** (đồng thời xóa OAC đã tạo ở mục **Origin access**).
2. **Amazon API Gateway:** Chọn `urban-aqi-public-api` → **Delete**.
3. **AWS Lambda:** Mở `urban-aqi-query-lambda` → **Actions → Delete function**.
4. **Amazon S3 (Web Bucket):** Mở `urban-aqi-web-<account-id>` → bấm **Empty** (xác nhận *permanently delete*) → bấm **Delete**.
5. **Amazon DynamoDB:** Mở bảng `aqi_city` → bấm **Delete** (nhập xác nhận).
6. **Amazon CloudWatch Logs & IAM:** Xóa log group `/aws/lambda/urban-aqi-query-lambda` và IAM Role `urban-aqi-query-lambda-role`.
