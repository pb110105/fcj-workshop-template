---
title: "Athena & Gold Star Schema"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 5.5.1. </b> "
---

## 1. Cấu hình thư mục lưu kết quả truy vấn

Amazon Athena đọc trực tiếp các tệp Parquet trên Amazon S3 nhưng cần một đường dẫn S3 để xuất tệp kết quả CSV tạm cho mỗi truy vấn.

1. Mở AWS Management Console và chuyển sang vùng **Asia Pacific (Sydney) — ap-southeast-2**.
2. Truy cập **Amazon Athena → Query editor → Settings → Manage**.
3. Nhập s3://urban-aqi-weather-lakehouse-<AWS_ACCOUNT_ID>/athena-results/ vào ô **Location of query result** và bấm **Save**.

![Cấu hình Query result location trên Amazon Athena](/fcj-workshop-tempplate/images/5-Workshop/5.5-Analytics-ops/01-athena-settings.png)

## 2. Khởi tạo cơ sở dữ liệu và 4 bảng External Table nguồn

{{% notice info %}}
**External Table & Partition Projection là gì?** External Table trong Amazon Athena chỉ lưu cấu trúc cột (metadata) trỏ tới các tệp trên S3 mà không sao chép dữ liệu, giúp tiết kiệm chi phí lưu trữ. Thay vì phải chạy AWS Glue Crawler (tính phí DPU mỗi lần quét thư mục phân vùng), **Partition Projection** cho phép Athena tự suy luận đường dẫn city=/date= theo quy tắc định sẵn, vừa nhanh vừa hoàn toàn miễn phí.
{{% /notice %}}

1. Quay lại tab **Editor** trên Amazon Athena và khởi tạo cơ sở dữ liệu logic **urban_aqi_lakehouse**.
2. Chạy lần lượt các câu lệnh khai báo trong 04-analytics-ops/athena/01_create_tables.sql để đọc dữ liệu sạch từ Phần 2:
   * **silver_aqi_weather:** Đọc dữ liệu chất lượng không khí và thời tiết thu thập từng giờ của 5 thành phố (AQICN và Open-Meteo). Bật tính năng **Partition Projection** theo thành phố và ngày, cộng thêm 1 ngày (NOW+1DAYS) để không bị cắt thiếu dữ liệu theo múi giờ Việt Nam (do giờ hệ thống UTC chậm hơn giờ Việt Nam 7 tiếng).
   * **gold_city_daily_summary:** Đọc bảng tổng hợp ngày 5 thành phố do hàm urban-aqi-gold ghi lúc 00:15 mỗi đêm.
   * **silver_openaq_weather_history:** Đọc toàn bộ dữ liệu lịch sử 2024–2026 đã ghép thời tiết (trỏ trực tiếp vào all/ gồm 31 trạm Hà Nội và 2 trạm TP. Hồ Chí Minh để tránh quét trùng).
   * **silver_openaq_pm_daily_aqi:** Đọc chỉ số chất lượng không khí thành phần theo ngày cho bụi mịn PM2.5 và PM10.

{{% notice warning %}}
**Lưu ý đồng bộ kiểu dữ liệu Parquet (tránh lỗi HIVE_BAD_DATA):** Khi tổng hợp dữ liệu không khí và thời tiết theo ngày bằng phép ghép outer join trong Python/Pandas, nếu xuất hiện ngày chưa có dữ liệu thời tiết đi kèm, cột **weather_observation_count** sẽ tự động được lưu ở kiểu số thực (DOUBLE) trong khi cột **aqi_observation_count** giữ nguyên số nguyên lớn (BIGINT). Khai báo ánh xạ khớp chính xác hai kiểu dữ liệu này giúp Athena đọc ổn định, không phát sinh lỗi HIVE_BAD_DATA.
{{% /notice %}}

![Database urban_aqi_lakehouse và danh sách bảng đã tạo trên Athena](/fcj-workshop-tempplate/images/5-Workshop/5.5-Analytics-ops/01b-athena-tables.png)

## 3. Xây dựng vật lý 8 bảng Gold Star Schema (5 Dim, 3 Fact)

{{% notice tip %}}
**Parquet nén Snappy & Athena CTAS là gì?** Apache Parquet là định dạng lưu trữ theo cột (columnar) kết hợp thuật toán nén nhanh Snappy, giúp giảm dung lượng lưu trữ và cho phép Athena chỉ đọc đúng các cột có trong câu truy vấn. **CTAS** (CREATE TABLE AS SELECT) tạo bảng mới đồng thời xuất dữ liệu kết quả thành các tệp Parquet vật lý trên S3, thay vì dùng View ảo phải quét lại toàn bộ hơn 2,1 triệu bản ghi gốc mỗi lần lọc biểu đồ.
{{% /notice %}}

Dữ liệu sạch ở tầng Bạc (Silver) có 3 mức độ chi tiết khác nhau (từng giờ mỗi cảm biến; từng ngày đủ 24h mỗi loại bụi; từng ngày mỗi thành phố) và 2 đơn vị đo khác nhau (nồng độ µg/m³ lịch sử vs. chỉ số AQI hằng giờ) nên không thể gộp chung vào một bảng phẳng. Ta vật lý hóa 8 bảng dạng **Parquet nén Snappy** tại s3://urban-aqi-weather-lakehouse-<AWS_ACCOUNT_ID>/gold/star_schema/, tách biệt hoàn toàn để không ghi đè dữ liệu của Phần 2.

![Mô hình dữ liệu Gold Star Schema (5 Dim + 3 Fact)](/fcj-workshop-tempplate/images/2-Proposal/gold-star-schema.png)

1. Chạy trước 5 câu lệnh tạo bảng chiều (**Dimension**) trong 04-analytics-ops/athena/02_build_gold_star_schema.sql:
   * **dim_city:** 5 thành phố lớn (Hà Nội, TP. Hồ Chí Minh, Đà Nẵng, Hải Phòng, Cần Thơ) kèm tên tiếng Việt/tiếng Anh, phân vùng Bắc – Trung – Nam và tọa độ trung tâm.
   * **dim_date:** 1.096 ngày từ 01/01/2024 đến 31/12/2026, tính sẵn quý, tháng, thứ, cờ cuối tuần và mùa khí hậu Việt Nam (mùa khô/đông tháng 11–4, mùa mưa/hè tháng 5–10), ép kiểu ngày chuẩn DATE để tương thích với Parquet trên Athena v3.
   * **dim_time_slot:** 24 khung giờ (0–23h), phân loại khung sinh hoạt và gắn cờ cao điểm giao thông (7–9h sáng và 17–19h chiều).
   * **dim_aqi_category:** 6 mức xếp loại chuẩn mới nhất của Cục Bảo vệ Môi trường Hoa Kỳ (US EPA), kèm mã màu HEX và khuyến nghị sức khỏe.
   * **dim_station:** Danh mục 41 trạm quan trắc sạch tổng hợp từ OpenAQ và AQICN, khử trùng lặp theo mã trạm.
2. Chạy tiếp 3 câu lệnh tạo bảng sự kiện (**Fact**):
   * **fact_history_pm25_weather:** Nồng độ PM2.5 theo giờ (476.716 dòng) kèm 6 yếu tố thời tiết, chia sẵn 4 nhóm tốc độ gió và 3 trạng thái mưa, phân vùng vật lý theo mã thành phố (city_code).
   * **fact_history_pm_daily_aqi:** Chỉ số AQI thành phần PM2.5 và PM10 theo ngày (10.862 dòng), chỉ giữ các ngày đạt chuẩn đủ 24 giờ đo (status = PASS).
   * **fact_daily_city_summary:** Tổng hợp chất lượng không khí hằng ngày của 5 thành phố (12+ dòng) gắn đủ khóa nối thành phố, ngày và mức AQI.
3. Chạy câu truy vấn kiểm tra số dòng 8 bảng trên Athena và kiểm tra 8 thư mục Parquet vừa tạo trên S3.

![Kết quả kiểm tra 8 bảng Gold Star Schema trên Athena](/fcj-workshop-tempplate/images/5-Workshop/5.5-Analytics-ops/02-athena-star-schema-counts.png)

![8 thư mục Parquet lưu vật lý tại s3://.../gold/star_schema/](/fcj-workshop-tempplate/images/5-Workshop/5.5-Analytics-ops/03-s3-gold-star-schema.png)
