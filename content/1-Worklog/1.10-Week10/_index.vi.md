---
title: "Worklog Tuần 10"
date: 2026-12-07
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10:

- Rà soát pipeline dữ liệu điện năng và xác định các công việc còn lại.
- Kiểm tra kiến trúc AWS dự kiến và kế hoạch triển khai.
- Chuẩn bị danh sách các trường hợp kiểm thử trên AWS.
- Cập nhật tài liệu dự án và nội dung workshop.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Rà soát các bước thu thập, kiểm tra chất lượng và phân tích dữ liệu. Tổng hợp kết quả kiểm thử trên máy và các công việc còn lại. | 07/12/2026 | 07/12/2026 | Mã nguồn dự án và báo cáo kiểm thử |
| 3 | Rà soát vai trò của Amazon S3, AWS Lambda và AWS SAM trong phương án triển khai pipeline trên AWS. | 08/12/2026 | 08/12/2026 | Bản đề xuất và sơ đồ kiến trúc dự án |
| 4 | Rà soát phương án lưu trữ EIA API key, thiết lập lịch chạy tự động và ghi nhật ký thực thi. | 09/12/2026 | 09/12/2026 | Kiến trúc và kế hoạch triển khai dự án |
| 5 | Chuẩn bị danh sách kiểm thử cho các trường hợp chạy thành công, thiếu dữ liệu, trùng bản ghi, lỗi API và chạy lại pipeline. | 10/12/2026 | 10/12/2026 | Các bước kiểm tra chất lượng và kết quả kiểm thử trên máy |
| 6 | Rà soát bản đề xuất và nội dung workshop. Liệt kê các mục cần bổ sung kết quả thực hiện, ảnh minh họa và hướng dẫn chi tiết. | 11/12/2026 | 11/12/2026 | Báo cáo thực tập và tài liệu workshop |

### Kết quả đạt được trong tuần 10:

- Tổng hợp các kết quả đã có của pipeline chạy trên máy:
  - Thu thập dữ liệu điện năng từ EIA Open Data API.
  - Kiểm tra trường bắt buộc, bản ghi trùng và tính đầy đủ của dữ liệu theo giờ.
  - So sánh nhu cầu điện thực tế với dự báo ngày hôm trước.
  - Chạy pipeline bằng file cấu hình.

- Xác định các công việc còn lại để triển khai trên AWS:
  - Xác nhận khả năng truy cập và quyền sử dụng AWS CLI.
  - Chuẩn bị mã xử lý để chạy trên AWS Lambda.
  - Khai báo và triển khai tài nguyên bằng AWS SAM.
  - Thiết lập lịch chạy tự động và giám sát.
  - Chuẩn bị dữ liệu phục vụ truy vấn bằng Amazon Athena.

- Chuẩn bị danh sách các trường hợp kiểm thử cho luồng chạy bình thường và các lỗi thường gặp.

- Xác định các mục workshop còn chứa nội dung mẫu cần thay bằng hướng dẫn thực hiện pipeline dữ liệu điện năng.

- Phân biệt rõ các công việc đã hoàn thành trên máy và các công việc dự kiến triển khai trên AWS để nội dung báo cáo phản ánh đúng tiến độ dự án.