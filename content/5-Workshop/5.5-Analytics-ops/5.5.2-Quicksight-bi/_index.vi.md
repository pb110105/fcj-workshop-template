---
title: "QuickSight BI Dashboard"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 5.5.2. </b> "
---

Amazon QuickSight là dịch vụ Business Intelligence (BI) không máy chủ của AWS dùng để tạo báo cáo và biểu đồ tương tác trực tiếp từ dữ liệu trên Data Lakehouse.

## 1. Cấp quyền truy cập Athena và S3

Trước khi kết nối dữ liệu, tài khoản **Amazon QuickSight** tại vùng **Asia Pacific (Sydney) — ap-southeast-2** cần được chủ tài khoản cấp quyền truy cập và cấu hình quyền trong **Manage QuickSight → Security & permissions** để chạy truy vấn trên **Amazon Athena**, đọc dữ liệu từ bucket S3 chung (**urban-aqi-weather-lakehouse-<AWS_ACCOUNT_ID>**) và ghi tệp kết quả tạm vào thư mục athena-results/.

## 2. Tạo Data Source và 3 tập dữ liệu SPICE

{{% notice info %}}
**SPICE là gì?** SPICE (Super-fast, Parallel, In-memory Calculation Engine) là bộ nhớ đệm tính toán song song trên RAM của QuickSight. Thay vì mỗi lần người dùng bấm bộ lọc lại phải gửi câu lệnh SQL xuống Amazon Athena (vừa chậm vừa tốn phí quét S3), QuickSight nạp sẵn dữ liệu vào SPICE để mọi thao tác lọc, kéo thả và tính KPI phản hồi gần như tức thì.
{{% /notice %}}

1. Vào mục **Data → Data Sources → Create data source**, chọn nguồn **Athena**, đặt tên Data Source là **Athena - Urban AQI** (workgroup **[ primary ]**), bấm **Validate connection** để kiểm tra kết nối thành công (bật SSL) rồi bấm **Create data source**.

![Tạo Data Source Athena - Urban AQI và Validate connection trên QuickSight](/fcj-workshop-tempplate/images/5-Workshop/5.5-Analytics-ops/04b2-quicksight-datasource.png)

2. Chuyển sang mục **Datasets → Create dataset**, chọn Data Source **Athena - Urban AQI** vừa tạo rồi bấm **Select**.

![Giao diện mục Datasets và chọn Create dataset trên QuickSight](/fcj-workshop-tempplate/images/5-Workshop/5.5-Analytics-ops/04c1-quicksight-datasets-list.png)

![Chọn Data Source Athena - Urban AQI để tạo Dataset](/fcj-workshop-tempplate/images/5-Workshop/5.5-Analytics-ops/04c2-quicksight-select-datasource.png)

3. Trong hộp thoại **Choose your table**, giữ mặc định Catalog **AwsDataCatalog** (kho metadata AWS Glue chứa các bảng vừa tạo ở Athena) và chọn Database **urban_aqi_lakehouse**. Tại đây QuickSight cung cấp 2 chế độ: chọn trực tiếp một bảng có sẵn trong danh sách hoặc bấm **Use custom SQL** để tự viết câu truy vấn. Nhóm chọn **Use custom SQL** (vì cần JOIN nhiều bảng Fact/Dim, tạo cột tính toán sẵn và chuẩn hóa toàn bộ tên cột sang tiếng Anh rõ nghĩa, thống nhất các cột lọc City, Station, Season, Date giữa các bảng để bật lọc đồng bộ đa tập dữ liệu **Cross-dataset filtering**) nhằm tạo lần lượt 3 tập dữ liệu SPICE riêng biệt:
   * **Hourly PM2.5 and Weather:** Kết hợp bảng sự kiện theo giờ với các bảng chiều để lấy nồng độ bụi mịn PM2.5 và 6 biến thời tiết, chia sẵn 4 mức tốc độ gió (Calm đến Strong) và 3 mức lượng mưa (No Rain, Light Rain, Heavy Rain).
   * **Daily EPA AQI Tiers:** Lấy chỉ số AQI theo ngày đạt chuẩn đủ 24 giờ, tạo thêm 2 cột cờ nhị phân Clean Air Day (AQI <= 50) và Unhealthy Day (AQI > 100) để tính nhanh tỷ lệ phần trăm trên thẻ KPI.
   * **Daily 5 Cities AQI:** Đọc trực tiếp bảng tổng hợp hằng ngày gold_city_daily_summary của 5 thành phố và ép kiểu ngày trực tiếp (CAST sang DATE) thay vì phụ thuộc bảng lịch tĩnh, giúp hệ thống tự động chạy tiếp sang các năm sau mà không cần cập nhật thủ công.

![Chọn Database urban_aqi_lakehouse và Use custom SQL trên QuickSight](/fcj-workshop-tempplate/images/5-Workshop/5.5-Analytics-ops/04b3-quicksight-choose-table.png)

![Nhập truy vấn Custom SQL trên QuickSight](/fcj-workshop-tempplate/images/5-Workshop/5.5-Analytics-ops/04b4-quicksight-custom-sql.png)

4. Sau khi nhập câu lệnh SQL, có thể bấm **Edit/Preview data** để xem trước dữ liệu hoặc bấm **Confirm query** để xác nhận. Ở hộp thoại **Finish dataset creation**, chọn **Import to SPICE for quicker analytics** rồi bấm **Visualize** để hoàn tất tạo tập dữ liệu và chuyển thẳng sang giao diện **Analyses**.

![Chọn Import to SPICE for quicker analytics và bấm Visualize để hoàn tất](/fcj-workshop-tempplate/images/5-Workshop/5.5-Analytics-ops/04b5-quicksight-finish-spice.png)

## 3. Cấu hình tự động làm mới dữ liệu (Incremental Refresh)

{{% notice tip %}}
**Tại sao dùng Incremental Refresh và tại sao chỉ áp dụng cho 1 tập dữ liệu?**
* **Incremental Refresh vs. Full Refresh:** Nếu dùng **Full Refresh** (làm mới toàn phần), mỗi đêm QuickSight phải nạp lại toàn bộ 100% số dòng từ đầu vào bộ nhớ SPICE. Với **Incremental Refresh** (làm mới tăng dần), QuickSight chỉ truy vấn và cập nhật phần dữ liệu phát sinh trong cửa sổ lùi 3 ngày gần nhất vào SPICE — giúp quá trình đồng bộ hằng đêm nhanh gọn và tối ưu khi dữ liệu tích lũy qua nhiều tháng/năm.
* Ở đây nhóm chỉ dùng **Incremental Refresh** cho dataset **Daily 5 Cities AQI**, còn 2 tập dữ liệu kia thì không. Vì **Daily 5 Cities AQI** là dữ liệu vận hành phát sinh mới hằng ngày từ hàm urban-aqi-gold (00:15 mỗi đêm), nên cần tự động cập nhật lúc 00:45. Ngược lại, **Hourly PM2.5 and Weather** (476.716 dòng) và **Daily EPA AQI Tiers** là dữ liệu lịch sử cố định (2024–2026), không thay đổi theo ngày — bật lịch tự động cho 2 tập dữ liệu này sẽ gây quét Athena lặp lại vô ích, nên chỉ cần làm mới thủ công (**Refresh now**) khi có đợt bổ sung hoặc chỉnh sửa dữ liệu lịch sử.
{{% /notice %}}

1. Mở tập dữ liệu **Daily 5 Cities AQI**, chuyển sang tab **Refresh** (nơi hiển thị lịch đã lập và lịch sử chạy thực tế), sau đó bấm **Add new schedule**.

![Tab Refresh trong Daily 5 Cities AQI hiển thị lịch đã lập và lịch sử chạy](/fcj-workshop-tempplate/images/5-Workshop/5.5-Analytics-ops/04c-quicksight-datasets.png)

2. Trong hộp thoại **Create a refresh schedule**, chọn chế độ **Incremental refresh**, chọn múi giờ **UTC+07:00** (Asia/Ho_Chi_Minh), đặt giờ bắt đầu **00:45** (sau 30 phút kể từ khi hàm urban-aqi-gold hoàn tất lúc 00:15) và tần suất **Daily**. Lúc này nút **Configure incremental refresh** sẽ xuất hiện — bấm vào để tùy chỉnh cửa sổ quét.

![Hộp thoại Create a refresh schedule chọn Incremental refresh](/fcj-workshop-tempplate/images/5-Workshop/5.5-Analytics-ops/04c3-quicksight-schedule-modal.png)

3. Trong **Configure incremental refresh**, chọn **Date column** là **Date**, **Window size (number)** là **3**, **Window size (unit)** là **Day**, sau đó bấm **Continue** rồi bấm **Save** để lưu lịch.

![Cấu hình Date column và cửa sổ 3 Day trong Configure incremental refresh](/fcj-workshop-tempplate/images/5-Workshop/5.5-Analytics-ops/04c4-quicksight-config-incremental.png)

4. Hai tập dữ liệu lịch sử 2024–2026 (**Hourly PM2.5 and Weather** và **Daily EPA AQI Tiers**) giữ nguyên ở chế độ làm mới thủ công (**Refresh now**).

## 4. Thiết kế Dashboard 2 trang độc lập

### Khởi tạo Analysis và gắn đủ 3 tập dữ liệu SPICE

1. Mở mục **Analyses**, bấm **Create analysis**.

![Giao diện mục Analyses và nút Create analysis](/fcj-workshop-tempplate/images/5-Workshop/5.5-Analytics-ops/04d1-quicksight-analyses.png)

2. Chọn 1 tập dữ liệu ban đầu (lúc tạo Analysis chỉ chọn được 1 tập dữ liệu) rồi bấm **Select**.

![Chọn tập dữ liệu ban đầu khi Create Analysis](/fcj-workshop-tempplate/images/5-Workshop/5.5-Analytics-ops/04d2-quicksight-create-analysis.png)

3. Sau khi vào giao diện thiết kế, mở menu dropdown ở góc trên bên trái mục **Data** và chọn **Add data** để bổ sung thêm 2 tập dữ liệu còn lại.

![Mở dropdown Data chọn Add data bên trong Analysis](/fcj-workshop-tempplate/images/5-Workshop/5.5-Analytics-ops/04d3-quicksight-add-data-menu.png)

4. Chọn tập dữ liệu cần thêm (ví dụ **Daily EPA AQI Tiers**) và bấm **Select**. Trong hộp thoại **Manage data**, bấm **Add data** để thêm tập dữ liệu vừa chọn vào (lặp lại tương tự cho tập dữ liệu thứ 3 là **Hourly PM2.5 and Weather**), sau đó áp dụng giao diện **Rainier**.

![Chọn tập dữ liệu bổ sung vào Analysis](/fcj-workshop-tempplate/images/5-Workshop/5.5-Analytics-ops/04d4-quicksight-add-data-select.png)

![Cửa sổ Manage data xác nhận đã thêm dataset và nút Add data](/fcj-workshop-tempplate/images/5-Workshop/5.5-Analytics-ops/04d5-quicksight-manage-data.png)

Dashboard được chia làm 2 trang (Sheet) với mục tiêu tách biệt:

### Sheet 1 — Historical PM2.5 Analysis (2024–2026)
Phân tích xu hướng dài hạn tại **33 trạm** (**31 trạm Hà Nội và 2 trạm TP. Hồ Chí Minh** — hai đô thị có dữ liệu lịch sử OpenAQ), sử dụng tập dữ liệu **Hourly PM2.5 and Weather** và **Daily EPA AQI Tiers**.

![QuickSight Dashboard — Trang phân tích lịch sử 2024-2026](/fcj-workshop-tempplate/images/5-Workshop/5.5-Analytics-ops/05-quicksight-sheet1.png)

* **Tương tác & Biểu đồ chính:** Bộ lọc đồng bộ đa tập dữ liệu (City, Station, Season, Date) kết hợp Parameter **ViewBy** (hàm truncDate) đổi nhanh theo Năm/Tháng/Tuần/Ngày; 4 thẻ KPI; biểu đồ xu hướng gắn ngưỡng tham chiếu WHO (15 µg/m³) & US EPA (35,4 µg/m³); Donut 5 mức US EPA trên 6.098 ngày-trạm đạt chuẩn 24h; xếp hạng trạm ô nhiễm và tác động của tốc độ gió, lượng mưa lên PM2.5.
* **Insight nổi bật:** Tại Hà Nội, PM2.5 mùa khô/đông (47,12–47,19 µg/m³) cao gấp ~**1,6 lần** mùa mưa/hè (29,51–30,08 µg/m³) và cao hơn TP. Hồ Chí Minh ~**10 µg/m³**; mức trung bình ngày thường và cuối tuần gần như ngang nhau (cho thấy khí tượng diện rộng chi phối mạnh), trong khi gió mạnh và mưa lớn làm giảm PM2.5 rõ rệt.

### Sheet 2 — 5-City Daily Air Quality Tracker
Theo dõi chất lượng không khí tích lũy hằng ngày của cả **5 thành phố** từ ngày **07/12/2026** bằng tập dữ liệu **Daily 5 Cities AQI** (tự động cập nhật lúc 00:45 mỗi đêm, bổ sung góc nhìn dài hạn cho trang web 24h của Phần 3).

![QuickSight Dashboard — Trang theo dõi 5 thành phố hằng ngày](/fcj-workshop-tempplate/images/5-Workshop/5.5-Analytics-ops/06-quicksight-sheet2.png)

* **Tương tác & Biểu đồ chính:** Bộ lọc Date và lọc liên động **Region → City**; 4 thẻ KPI thuần AQI; biểu đồ xu hướng 5 thành phố kèm ngưỡng 50 (Tốt) & 100 (Nhạy cảm); biểu đồ biên độ Min/Avg/Max theo thành phố; so sánh 3 miền Bắc – Trung – Nam và bảng **Daily AQI Scorecard** tô màu tự động theo mức ô nhiễm (**Conditional Formatting**).
* **Quan sát bước đầu:** Trên chuỗi dữ liệu những ngày đầu đã tách rõ nhóm ổn định ở mức Tốt (Đà Nẵng quanh 37–40) với nhóm Trung bình (Hải Phòng, Cần Thơ) và nhóm có nhiều thời điểm tăng vượt 90–120 (Hà Nội, TP. Hồ Chí Minh).

## 5. Xuất bản Dashboard

Sau khi hoàn thiện bố cục và kiểm tra tương tác bộ lọc trên cả 2 trang, bấm **Publish** ở góc trên bên phải và đặt tên Dashboard là **Urban AQI & Weather BI Dashboard**.
