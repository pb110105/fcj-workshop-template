---
title: "IAM Role & Query Lambda"
date: 2026-12-09
weight: 2
chapter: false
pre: " <b> 5.4.2. </b> "
---

## 1. Tạo IAM Role theo nguyên tắc Least Privilege (`urban-aqi-query-lambda-role`)

1. Vào dịch vụ **IAM** trên AWS Console → **Roles** → **Create role**.
2. Chọn **AWS service** → **Lambda** → bấm **Next**.
3. Gắn policy có sẵn **`AWSLambdaBasicExecutionRole`** (cho phép Lambda ghi log ra CloudWatch) → bấm **Next**.
4. Đặt **Role name:** `urban-aqi-query-lambda-role` → bấm **Create role**.
5. Mở lại role `urban-aqi-query-lambda-role` → tab **Permissions** → **Add permissions** → **Create inline policy** → chuyển sang tab **JSON** và dán policy chỉ đọc đúng bảng `aqi_city`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadCityAqiTable",
      "Effect": "Allow",
      "Action": [
        "dynamodb:GetItem",
        "dynamodb:Query",
        "dynamodb:BatchGetItem"
      ],
      "Resource": "arn:aws:dynamodb:ap-southeast-2:<ACCOUNT_ID>:table/aqi_city"
    }
  ]
}
```

6. Bấm **Next**, đặt tên policy là **`ReadAqiCityTablePolicy`** → bấm **Create policy**.

![IAM Role urban-aqi-query-lambda-role với quyền tối thiểu](/images/5-Workshop/5.4-Api-Web/iam-query-lambda-role.png)

---

## 2. Tạo và cấu hình hàm `urban-aqi-query-lambda`

1. Mở dịch vụ **AWS Lambda** (kiểm tra đúng Region **`ap-southeast-2`**) → **Create function** → **Author from scratch**:
   * **Function name:** `urban-aqi-query-lambda`
   * **Runtime:** `Python 3.12`
   * **Architecture:** `x86_64`
   * **Execution role:** chọn **Use an existing role** → **`urban-aqi-query-lambda-role`**
   * **Additional configurations:** **KHÔNG bật VPC** *(tránh mất phí NAT Gateway)*.
2. Trong tab **Code**, dán nội dung file `03-api-web/lambda_query/lambda_function.py` (chỉ dùng thư viện chuẩn Python + `boto3` có sẵn) → bấm **Deploy**.
3. Trong tab **Configuration → General configuration**, chỉnh **Memory:** `256 MB` và **Timeout:** `10 sec`.
4. Trong tab **Configuration → Environment variables**, thêm 2 biến môi trường:
   * `TABLE_NAME` = `aqi_city`
   * `CORS_ALLOW_ORIGIN` = `*` *(có thể siết lại đúng domain CloudFront sau khi deploy)*

### Các xử lý cốt lõi trong `lambda_function.py`

* **`classify_aqi_us_epa(aqi_value)`:** Phân loại chỉ số AQI theo 6 mức chuẩn US EPA (`Tốt` 0–50, `Trung bình` 51–100, `Kém` 101–150, `Xấu` 151–200, `Rất xấu` 201–300, `Nguy hại` 301+) kèm mã màu và khuyến nghị sức khỏe tiếng Việt; tự động trả về `unknown` nếu gặp `None` hoặc giá trị âm.
* **`to_json_safe(obj)` & chuẩn hóa dữ liệu:** Chuyển đổi đệ quy kiểu `Decimal` của DynamoDB sang `int`/`float` và chuẩn hóa cả `CURRENT` lẫn mảng `HISTORY_24H` (sắp xếp tăng dần và giới hạn 24 mốc).
* **`lambda_handler(event, context)`:**
  * Xử lý `GET /aqi?city=all` bằng `dynamodb.batch_get_item` để lấy nhanh cả 5 thành phố trong 1 lần gọi.
  * Xử lý `GET /aqi?city=<city>` bằng `table.query(KeyConditionExpression=Key("city").eq(city))`, trả `400` nếu sai tên thành phố, `404` nếu chưa có dữ liệu và luôn đo `latency_ms`.

```python
def to_json_safe(obj):
    if obj is None or isinstance(obj, (bool, str)):
        return obj
    if isinstance(obj, Decimal):
        return int(obj) if obj == obj.to_integral_value() else float(obj)
    if isinstance(obj, dict):
        return {k: to_json_safe(v) for k, v in obj.items()}
    if isinstance(obj, (list, tuple)):
        return [to_json_safe(v) for v in obj]
    return obj
```

---

## 3. Kiểm tra bằng Test Event trên Lambda Console

Tạo 2 Test event trong tab **Test** của Lambda:

1. **`test-hanoi`**:
   ```json
   {
     "httpMethod": "GET",
     "queryStringParameters": { "city": "hanoi" }
   }
   ```
   Xác nhận trả về `statusCode: 200` kèm `current` (có trường `epa`), `history_24h` và `latency_ms` thấp.

2. **`test-all`**:
   ```json
   {
     "httpMethod": "GET",
     "queryStringParameters": { "city": "all" }
   }
   ```
   Xác nhận trả về `statusCode: 200` với mảng `cities` đủ 5 thành phố.

![Tổng quan hàm Lambda urban-aqi-query-lambda](/images/5-Workshop/5.4-Api-Web/urban-aqi-query-lambda.png)
