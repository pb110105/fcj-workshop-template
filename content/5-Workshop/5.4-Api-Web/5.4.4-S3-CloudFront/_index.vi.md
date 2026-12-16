---
title: "Hosting Web trên S3 & CloudFront"
date: 2026-12-09
weight: 4
chapter: false
pre: " <b> 5.4.4. </b> "
---

## 1. Cấu hình `config.js` và Chạy thử ở Local

1. Mở file `03-api-web/web/config.js` và điền **Invoke URL** ở Bước 5.4.3 (không có dấu `/` ở cuối):

```javascript
window.APP_CONFIG = {
  API_BASE_URL: "https://<API_ID>.execute-api.ap-southeast-2.amazonaws.com/prod",
  DEFAULT_CITY: "hanoi",
};
```

2. Chạy HTTP server cục bộ để kiểm tra giao diện trước khi đưa lên AWS:

```powershell
python -m http.server 8080 --directory 03-api-web/web
```

Mở trình duyệt vào http://localhost:8080 để kiểm tra thẻ KPI đổi màu theo chuẩn US EPA, các chỉ số null hiển thị -- an toàn, biểu đồ đường 24 giờ Chart.js và bảng so sánh nhanh 5 thành phố.

---

## 2. Tạo S3 Bucket riêng tư và Upload mã nguồn Web

1. Vào dịch vụ **Amazon S3** (ap-southeast-2) → bấm **Create bucket**.
2. Đặt **Bucket name** (ví dụ `urban-aqi-web-<account-id>`, tách biệt với bucket Lakehouse).
3. Giữ nguyên **tích chọn Block all public access** — toàn bộ file Web được bảo vệ riêng tư, chỉ cấp quyền cho CloudFront thông qua OAC.
4. Bấm **Create bucket**, sau đó tải cả 4 file (`index.html`, `styles.css`, `app.js`, `config.js`) lên thư mục gốc của bucket.

![S3 Bucket urban-aqi-web lưu trữ giao diện Web tĩnh](/fcj-workshop-tempplate/images/5-Workshop/5.4-Api-Web/s3-web-bucket.png)

---

## 3. Tạo CloudFront Distribution với Origin Access Control (OAC)

1. Vào dịch vụ **Amazon CloudFront** → bấm **Create distribution**.
2. **Origin domain:** chọn `urban-aqi-web-<account-id>.s3.ap-southeast-2.amazonaws.com`.
3. **Origin access:** chọn **Origin access control settings (recommended)** → bấm **Create new OAC** (giữ mặc định `Sign requests (recommended)`, Origin type S3).
4. **Default cache behavior:**
   * **Viewer protocol policy:** chọn Redirect HTTP to HTTPS
   * **Allowed HTTP methods:** GET, HEAD
5. **Web Application Firewall (WAF):** chọn **Do not enable security protections** *(quan trọng: bật WAF sẽ phát sinh chi phí khoảng ~5–15 USD/tháng)*.
6. **Settings:** nhập chính xác **Default root object** là **`index.html`** *(tránh lỗi AccessDenied XML khi truy cập tên miền gốc)*.
7. Bấm **Create distribution**, sau đó bấm **Copy policy** trên thanh thông báo của CloudFront và dán vào **S3 Bucket → Permissions → Bucket policy** để cấp quyền cho OAC đọc file tĩnh.

![CloudFront Distribution urban-aqi-web sử dụng OAC](/fcj-workshop-tempplate/images/5-Workshop/5.4-Api-Web/cloudfront-distribution.png)

> **Lưu ý khi cập nhật Web & siết CORS:** Sau khi sửa HTML/JS/CSS và upload đè lên S3, vào **CloudFront → Distribution → Invalidations → Create invalidation** nhập `/*` để xóa cache ngay lập tức. Đồng thời có thể đổi CORS_ALLOW_ORIGIN trên Lambda và API Gateway thành đúng domain `https://<distribution>.cloudfront.net` nếu muốn giới hạn nguồn gọi API.
