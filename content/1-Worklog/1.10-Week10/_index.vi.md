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
| 2 | -Rà soát các bước thu thập, kiểm tra chất lượng và phân tích dữ liệu.<br> -Tổng hợp kết quả kiểm thử trên máy và các công việc còn lại. | 07/12/2026 | 07/12/2026 | https://www.eia.gov/opendata/documentation.php |
| 3 | -Rà soát vai trò của Amazon S3, AWS Lambda và AWS SAM trong phương án triển khai pipeline trên AWS. | 08/12/2026 | 08/12/2026 | https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html <br> https://docs.aws.amazon.com/lambda/latest/dg/welcome.html <br> https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/what-is-sam.html |
| 4 | -Rà soát phương án lưu trữ EIA API key, thiết lập lịch chạy tự động và ghi nhật ký thực thi. | 09/12/2026 | 09/12/2026 | https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html <br> https://docs.aws.amazon.com/scheduler/latest/UserGuide/what-is-scheduler.html <br> https://docs.aws.amazon.com/lambda/latest/dg/monitoring-cloudwatchlogs.html |
| 5 | -Chuẩn bị danh sách kiểm thử cho các trường hợp chạy thành công, thiếu dữ liệu, trùng bản ghi, lỗi API và chạy lại pipeline. | 10/12/2026 | 10/12/2026 | https://www.eia.gov/opendata/documentation.php |
| 6 | -Rà soát bản đề xuất và nội dung workshop.<br> -Liệt kê các mục cần bổ sung kết quả thực hiện, ảnh minh họa và hướng dẫn chi tiết. | 11/12/2026 | 11/12/2026 | https://github.com/pb110105/fcj-workshop-template/tree/main/content/2-Proposal <br> https://github.com/pb110105/fcj-workshop-template/tree/main/content/5-Workshop |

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
