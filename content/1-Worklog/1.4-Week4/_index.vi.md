---
title: "Worklog Tuần 4"
date: 2026-10-26
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu tuần 4:

- Thiết lập IAM, MFA và quyền truy cập AWS CLI.
- Chuyển pipeline PowerShell sang Python và kiểm thử kết quả.
- Phác thảo sơ đồ kiến trúc AWS và tìm hiểu cách nhận thêm AWS credits.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Rà soát công việc đã hoàn thành, tiến độ pipeline và các nhiệm vụ còn lại. | 26/10/2026 | 26/10/2026 | https://cloudjourney.awsstudygroup.com/ |
| 3 | - Tạo `fcaj-project-user`, bật MFA và cấu hình profile CLI `fcaj-project`.<br>- Chuyển pipeline sang Python.<br>- Kiểm thử dữ liệu tuần, tháng và các trường hợp trùng bản ghi, thiếu bản ghi, bỏ trống API key. | 27/10/2026 | 27/10/2026 | https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sign-in.html <br> https://www.eia.gov/opendata/documentation.php |
| 4 | - Điều chỉnh kiến trúc AWS, xác định vai trò và kết nối giữa các dịch vụ chính. | 28/10/2026 | 28/10/2026 | https://aws.amazon.com/architecture/ |
| 5 | - Tìm hiểu và thực hiện các hoạt động đủ điều kiện nhận thêm AWS credits.<br>- Theo dõi tiến độ hoạt động trong tài khoản AWS. | 29/10/2026 | 29/10/2026 | https://aws.amazon.com/free/ |
| 6 | - Phác thảo sơ đồ kiến trúc bằng diagrams.net và bộ icon AWS.<br>- Bổ sung các thành phần xử lý dữ liệu, lưu trữ, truy vấn, bảo mật, lập lịch, giám sát và triển khai.<br>- Rà soát tên dịch vụ, hướng kết nối và bố cục. | 30/10/2026 | 30/10/2026 | https://aws.amazon.com/architecture/icons/ <br> https://app.diagrams.net/ |

### Kết quả đạt được trong tuần 4:

- Tạo IAM user, bật MFA và xác nhận profile CLI `fcaj-project` hoạt động tại `ap-southeast-1` bằng thông tin xác thực tạm thời.
- Xây dựng `collect_data.py`, `check_data.py`, `analyze_data.py` và `run_pipeline.py`, dùng chung cấu hình JSON và hỗ trợ tham số `--config`.
- Chạy pipeline Python bằng một lệnh và lưu kết quả riêng để đối chiếu với phiên bản PowerShell.
- Hoàn thành các trường hợp kiểm thử:

| Trường hợp kiểm thử | Kết quả |
| --- | --- |
| Dữ liệu tháng: 2.160 bản ghi | PASS, mã thoát `0` |
| Dữ liệu tuần: 504 bản ghi | PASS, mã thoát `0` |
| Bản ghi trùng | Phát hiện lỗi, mã thoát `1` |
| Bản ghi thiếu | Phát hiện lỗi, mã thoát `1` |
| API key để trống | Pipeline dừng, mã thoát `1` |
| Chạy toàn bộ pipeline với cấu hình tuần | Các bước thành công, mã thoát `0` |

- Xác nhận kết quả phân tích bằng Python khớp với PowerShell:

| Khoảng dữ liệu | Số giờ so sánh | MAE (MWh) | WAPE |
| --- | ---: | ---: | ---: |
| 01–30/09/2026 | 720 | 2.580,79 | 8,53% |
| 01–07/09/2026 | 168 | 2.567,07 | 8,92% |

- Đánh giá dữ liệu dự báo do EIA cung cấp; chưa xây dựng mô hình dự báo riêng.
- Phác thảo sơ đồ kiến trúc AWS và đẩy `ARCHITECTURE.md` lên GitHub.
- Thực hiện các hoạt động nhận thêm credits; chưa xác nhận đã nhận đủ 100 USD bổ sung.
- Hoàn thành kiểm thử Python trên máy và thiết lập truy cập AWS; chưa triển khai các tài nguyên xử lý và lưu trữ của dự án lên AWS.