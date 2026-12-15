---
title: "Public REST API Gateway"
date: 2026-12-09
weight: 3
chapter: false
pre: " <b> 5.4.3. </b> "
---

## 1. Tạo Regional REST API `urban-aqi-public-api`

> **Mẹo tối ưu chi phí:** Không bật API Gateway Cache (tránh tốn khoảng ~15 USD/tháng), chỉ bật **Throttling** để giới hạn tần suất gọi API.

1. Mở dịch vụ **API Gateway** tại **`ap-southeast-2`** → bấm **Create API**.
2. Chọn **REST API** (loại công khai, không chọn *REST API Private*) → bấm **Build**.
3. Chọn **New API**:
   * **API name:** `urban-aqi-public-api`
   * **API endpoint type:** `Regional`
   * Bấm **Create API**.

## 2. Tạo Resource `/aqi`, Method `GET` và Bật CORS

1. Trong cây **Resources**, chọn `/` → **Create resource** → nhập **Resource name:** `aqi` → bấm **Create resource**.
2. Chọn resource `/aqi` → **Create method**:
   * **Method type:** `GET`
   * **Integration type:** `Lambda function`
   * **Lambda proxy integration:** **Bật (tích chọn)** *(bắt buộc để truyền `queryStringParameters` và trả CORS headers từ Lambda)*
   * **Lambda function:** chọn `urban-aqi-query-lambda` (`ap-southeast-2`)
   * Bấm **Create method**.
3. Chọn resource `/aqi` → bấm **Enable CORS**:
   * Tích chọn `GET` (và `OPTIONS`)
   * **Access-Control-Allow-Origin:** `*`
   * **Access-Control-Allow-Headers:** `Content-Type,X-Amz-Date,Authorization,X-Api-Key,X-Amz-Security-Token`
   * Bấm **Save**.

![API Gateway urban-aqi-public-api với method GET /aqi](/images/5-Workshop/5.4-Api-Web/api-gateway-public-api.png)

## 3. Deploy lên Stage `prod` và Cấu hình Throttling

1. Bấm **Deploy API** → **Stage:** chọn `*New stage*` → **Stage name:** `prod` → bấm **Deploy**.
2. Trong menu **Stages → `prod`**, lưu lại **Invoke URL** (dạng `https://<API_ID>.execute-api.ap-southeast-2.amazonaws.com/prod`).
3. Tại mục **Default method throttling** (bấm **Edit**):
   * Bật Throttling: **Rate:** `10` requests/giây, **Burst:** `20`.
   * Kiểm tra chắc chắn **API cache / Method cache** đang **TẮT (Not enabled)**.

## 4. Kiểm thử Public API trực tiếp

```powershell
Invoke-RestMethod "https://<API_ID>.execute-api.ap-southeast-2.amazonaws.com/prod/aqi?city=hanoi"
Invoke-RestMethod "https://<API_ID>.execute-api.ap-southeast-2.amazonaws.com/prod/aqi?city=all"
```

Xác nhận API trả về JSON tiếng Việt chuẩn UTF-8, đủ thông tin `epa` (`level`, `color`, `advice`), mảng `history_24h` và `latency_ms` thấp.
