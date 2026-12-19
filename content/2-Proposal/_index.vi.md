---
title: "Proposal"
date: 2026-12-16
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# Serverless Urban Air Quality (AQI) & Weather Data Lakehouse
## Giải pháp AWS Serverless thống nhất cho giám sát và phân tích chất lượng không khí đa đô thị

### 1. Tóm tắt điều hành (Executive Summary)
Hệ thống **Serverless Urban Air Quality (AQI) & Weather Data Lakehouse** được xây dựng tại vùng **Asia Pacific (Sydney) — ap-southeast-2** nhằm thu thập, kiểm định, lưu trữ và phân tích dữ liệu chất lượng không khí cùng thời tiết cho **5 đô thị lớn tại Việt Nam**: Hà Nội, TP. Hồ Chí Minh, Đà Nẵng, Hải Phòng và Cần Thơ. Nền tảng kết hợp dữ liệu lịch sử nhiều năm (2024–2026) từ OpenAQ và Open-Meteo với luồng cập nhật hằng giờ từ AQICN và Open-Meteo Forecast. Dựa trên kiến trúc Medallion hoàn toàn không máy chủ (AWS Serverless), hệ thống vừa cung cấp tra cứu AQI 24 giờ gần nhất độ trễ thấp cho người dân qua CloudFront và API Gateway, vừa phục vụ phân tích đa năm và tương quan thời tiết cho nhà phân tích qua Amazon Athena (Gold Star Schema) và Amazon QuickSight.

### 2. Đặt vấn đề (Problem Statement)

#### Vấn đề hiện tại là gì?
Dữ liệu chất lượng không khí và thời tiết tại các đô thị Việt Nam đến từ nhiều nguồn công khai rời rạc (OpenAQ, AQICN, Open-Meteo) với định dạng không đồng nhất, dễ thiếu bản ghi và khác tần suất cập nhật. Việc tổng hợp dữ liệu lịch sử với dữ liệu hằng giờ bằng tay rất dễ sai sót, trong khi duy trì máy chủ chạy 24/7 chỉ để lấy dữ liệu mỗi giờ một lần gây lãng phí chi phí cố định. Ngoài ra, nhu cầu tra cứu nhanh 24 giờ cho người dân và nhu cầu phân tích lịch sử nhiều năm cho nhà nghiên cứu đòi hỏi hai mô hình lưu trữ và truy vấn hoàn toàn khác nhau.

#### Giải pháp đề xuất
Nền tảng triển khai kiến trúc **AWS Serverless Medallion Data Lakehouse** chia thành 3 tầng Bronze, Silver và Gold:
* **Luồng dữ liệu nóng & Web cho người dân:** Mỗi giờ, Amazon EventBridge kích hoạt Ingestion Lambda (lấy khóa API an toàn từ SSM Parameter Store) để thu thập dữ liệu AQI và thời tiết của 5 thành phố rồi đẩy JSON thô vào Amazon SQS. Worker Lambda kiểm định từng bản tin qua Data Quality Gate — lưu bản gốc vào `bronze/worker_messages/`, ghi báo cáo `FAIL` vào `reports/data_quality/`, gửi email cảnh báo qua Amazon SNS và đẩy bản tin lỗi sang SQS DLQ — đồng thời ghi dữ liệu sạch dạng Parquet vào tầng Silver và cập nhật 24 giờ gần nhất vào Amazon DynamoDB để API Gateway và trang web tĩnh CloudFront + S3 trả kết quả tức thì.
* **Luồng dữ liệu lịch sử & Phân tích BI:** Dữ liệu lịch sử 2024–2026 từ OpenAQ và Open-Meteo được đưa lên tầng Bronze và xử lý sang tầng Silver. Hằng ngày lúc 00:15 (giờ Việt Nam), EventBridge kích hoạt Gold Lambda tổng hợp chỉ số ngày cho 5 thành phố vào tầng Gold. Amazon Athena (dùng Partition Projection để không tốn phí Glue Crawler) dựng vật lý **Gold Star Schema (5 bảng Dimension + 3 bảng Fact)**, làm nguồn cho Dashboard 2 trang trên Amazon QuickSight tự động làm mới lúc 00:45 mỗi đêm.

#### Lợi ích & Hiệu quả đầu tư (ROI)
Giải pháp loại bỏ hoàn toàn thao tác tổng hợp thủ công, tự động chặn dữ liệu bẩn ngay từ đầu vào và tách bạch lưu lượng web công khai khỏi truy vấn phân tích nặng. Nhờ tận dụng hạn mức miễn phí (Always Free) của AWS, **toàn bộ 12 dịch vụ hạ tầng lõi chỉ tốn $0.05 – $0.13/tháng** ($0.60 – $1.56/năm) tại Sydney; riêng Amazon QuickSight ($24.00/tháng cho Author) chỉ cần duy trì trong giai đoạn dựng biểu đồ và demo.

### 3. Kiến trúc giải pháp (Solution Architecture)
Toàn bộ hệ thống vận hành tại vùng **ap-southeast-2 (Sydney)** và được tổ chức thành 3 khối rõ ràng:
1. **Thu thập hằng giờ & Kiểm định chất lượng:** EventBridge Scheduler, SSM Parameter Store, Ingestion Lambda, Amazon SQS (hàng đợi chính + hàng đợi lỗi DLQ), Worker Lambda và Amazon SNS.
2. **Lưu trữ Medallion, Phục vụ Web & Phân tích BI:** Amazon S3 (Bronze, Silver, Gold, Reports — kết hợp S3 Lifecycle chuyển lưu trữ lạnh Glacier cho dữ liệu cũ), Amazon DynamoDB, Query Lambda, API Gateway, CloudFront + S3 Static Web cho người dân; cùng Gold Lambda, Amazon Athena và Amazon QuickSight cho nhà phân tích.
3. **Giám sát & Kiểm soát chi phí:** Amazon CloudWatch Dashboard (9 biểu đồ theo giờ Việt Nam, bố cục 3×3, kèm cảnh báo DLQ) và AWS Budgets.

![Kiến trúc Serverless Urban AQI & Weather Data Lakehouse](/images/2-Proposal/aws-architecture.png)

![Mô hình dữ liệu Gold Star Schema (5 Dim + 3 Fact)](/images/2-Proposal/gold-star-schema.png)

#### Các dịch vụ AWS sử dụng
* **Amazon EventBridge Scheduler:** Kích hoạt Ingestion Lambda mỗi giờ và Gold Lambda hằng ngày lúc 00:15 giờ Việt Nam.
* **AWS Systems Manager (SSM) Parameter Store:** Lưu trữ bảo mật khóa API AQICN dạng tham số mã hóa Standard.
* **AWS Lambda (4 hàm):** Ingestion Lambda (thu thập API), Worker Lambda (làm sạch dữ liệu và chạy Data Quality Gate), Gold Lambda (tổng hợp ngày 5 thành phố) và Query Lambda (đọc DynamoDB và trả khuyến nghị sức khỏe 6 mức US EPA).
* **Amazon SQS (Main Queue + DLQ):** Hàng đợi đệm tách rời khâu thu thập và xử lý ETL, kèm Dead-Letter Queue lưu bản tin lỗi.
* **Amazon SNS:** Gửi email cảnh báo ngay khi có bản ghi vi phạm chuẩn chất lượng dữ liệu.
* **Amazon S3:** Lưu trữ các tầng dữ liệu Medallion dạng Parquet nén Snappy cùng mã nguồn web tĩnh, bật Block Public Access hoàn toàn và cấu hình S3 Lifecycle tự động chuyển dữ liệu tầng Bronze cũ sang lớp lưu trữ lạnh Glacier để tối ưu chi phí.
* **Amazon DynamoDB:** Lưu trữ dữ liệu nóng hiện tại và 24 giờ gần nhất ở chế độ On-Demand để truy vấn web trong vài mili-giây.
* **Amazon API Gateway & Amazon CloudFront (OAC):** Cung cấp endpoint REST GET /aqi?city= và phân phối giao diện web tĩnh HTTPS an toàn mà không mở công khai S3.
* **Amazon Athena:** Truy vấn trực tiếp tệp Parquet trên S3 bằng Partition Projection và dựng 8 bảng **Gold Star Schema** qua câu lệnh CTAS.
* **Amazon QuickSight (SPICE):** Trực quan hóa Dashboard 2 trang kèm lịch Incremental Refresh tự động lúc 00:45 hằng ngày.
* **Amazon CloudWatch & AWS Budgets:** Giám sát 4 hàm Lambda, SQS/DLQ, API Gateway, DynamoDB qua Dashboard 9 biểu đồ và cảnh báo ngưỡng chi phí hằng tháng.

#### Thiết kế thành phần (Component Design)
* **Thu thập dữ liệu:** Dữ liệu lịch sử 2024–2026 từ OpenAQ và Open-Meteo được nạp một lần vào S3 Bronze; dữ liệu mới hằng giờ do Ingestion Lambda lấy từ API và đưa vào SQS.
* **ETL & Data Quality Gate:** Worker Lambda kiểm tra cấu trúc và ngưỡng giá trị hợp lệ, lưu bản gốc tại `bronze/worker_messages/`, ghi báo cáo `FAIL` tại `reports/data_quality/`, gửi cảnh báo SNS và đẩy bản tin lỗi sang SQS DLQ; đồng thời ghi dữ liệu sạch dạng Snappy Parquet vào S3 Silver và cập nhật DynamoDB.
* **Tổng hợp ngày & Gold Star Schema:** Gold Lambda tổng hợp chỉ số ngày 5 thành phố lúc 00:15; Athena CTAS vật lý hóa 5 bảng chiều (dim_date, dim_time_slot, dim_city, dim_station, dim_aqi_category) và 3 bảng sự kiện (fact_history_pm25_weather, fact_history_pm_daily_aqi, fact_daily_city_summary).
* **Phục vụ Web & Phân tích BI:** Người dân xem chỉ số AQI 24 giờ trên web CloudFront thông qua API Gateway và Query Lambda; nhà phân tích theo dõi xu hướng PM2.5 nhiều năm, xếp hạng trạm, tác động thời tiết và bảng Scorecard 5 thành phố trên QuickSight.
* **Giám sát & Quản trị chi phí:** CloudWatch theo dõi tình trạng vận hành và cảnh báo DLQ, kết hợp 2 AWS Budgets để tránh phát sinh phí ngoài dự kiến.

### 4. Triển khai kỹ thuật (Technical Implementation)

#### Các giai đoạn triển khai
Dự án được cả nhóm 4 thành viên lên kế hoạch và phối hợp triển khai trong 5 tuần (Tuần 8–12):
1. **Thiết kế kiến trúc & Ước tính chi phí (Tuần 8–9):** Khảo sát API OpenAQ, AQICN, Open-Meteo; chốt kiến trúc Medallion tại Sydney, phân chia 4 mảng cho cả nhóm (Thu thập dữ liệu, ETL & DQ Gate, Lưu trữ nóng & Web, Phân tích & Vận hành), thiết kế Gold Star Schema và ước tính chi phí ban đầu trên AWS Pricing Calculator.
2. **Triển khai Pipeline lõi & Web (Tuần 9–10):** Khởi tạo hạ tầng lõi bằng **Terraform (Infrastructure as Code)** gồm S3 Medallion (kèm S3 Lifecycle Glacier), SSM Parameter Store, EventBridge, SQS/DLQ, SNS, 4 hàm Lambda, DynamoDB, API Gateway và web tĩnh CloudFront OAC; nạp dữ liệu lịch sử 2024–2026.
3. **Dựng tầng Phân tích, BI & Giám sát (Tuần 10):** Khai báo External Tables với Partition Projection trên Athena, dựng vật lý 8 bảng Gold Star Schema, xuất bản QuickSight Dashboard 2 trang (Incremental Refresh 00:45) và triển khai CloudWatch Dashboard 9 biểu đồ cùng AWS Budgets.
4. **Kiểm tra bảo mật, Tổng kết chi phí & Hoàn thiện (Tuần 11–12):** Ẩn Account ID, rà soát toàn bộ repo của nhóm không lộ thông tin nhạy cảm, tinh chỉnh giao diện Web và QuickSight, kiểm thử tích hợp 4 giai đoạn End-to-End, đối chiếu và tổng kết chi phí thực tế với AWS Budgets, quay video demo của nhóm và hoàn thiện tài liệu song ngữ.

#### Yêu cầu kỹ thuật
* **Nguồn dữ liệu & Tiêu chuẩn:** OpenAQ và Open-Meteo (lịch sử 2024–2026), AQICN và Open-Meteo Forecast (hằng giờ), chuẩn hóa theo ngưỡng 6 mức US EPA 2024+ và giờ Việt Nam (UTC+07:00).
* **Công nghệ AWS & IaC:** Terraform (IaC cho tầng thu thập & ETL), EventBridge, SSM Parameter Store, Lambda (Python 3.12 + AWSSDKPandas), SQS/DLQ, SNS, S3 (Parquet + Snappy + Lifecycle Glacier), DynamoDB On-Demand, API Gateway, CloudFront OAC, Athena v3 (Partition Projection + CTAS), QuickSight (SPICE Custom SQL) và CloudWatch.
* **Bảo mật & Chi phí:** Phân quyền Least Privilege IAM Role riêng cho từng dịch vụ, không hardcode secret, bật S3 Block Public Access và theo dõi sát ngân sách của nhóm.

### 5. Tiến độ & Các mốc chính (Timeline & Milestones)

#### Lộ trình dự án
* **Giai đoạn nền tảng (Tuần 1–7):** Các thành viên trong nhóm học và thực hành các dịch vụ AWS cốt lõi (IAM, VPC, EC2, S3, RDS, CloudWatch) qua First Cloud Journey và khóa AWS Cloud Practitioner Essentials.
* **Giai đoạn dự án cuối khóa (Tuần 8–12):**
  * **Tuần 8:** Cả nhóm chốt đề tài, phạm vi 5 thành phố, phân công 4 mảng và viết nháp Proposal.
  * **Tuần 9:** Lập kế hoạch chung, dựng cấu trúc repo, khởi tạo hạ tầng lõi, nạp dữ liệu lịch sử, thiết kế Gold Star Schema cùng CloudWatch JSON và ước tính chi phí ban đầu trên AWS Pricing Calculator.
  * **Tuần 10:** Triển khai đồng bộ cả 4 mảng trên AWS: Ingestion + SQS/DLQ, ETL Worker + DQ Gate + Gold Lambda, DynamoDB + API Gateway + CloudFront Web, và Athena Gold Star Schema + QuickSight BI + CloudWatch Dashboard.
  * **Tuần 11:** Rà soát bảo mật toàn bộ repo nhóm, tinh chỉnh giao diện Web và QuickSight, hoàn thiện sơ đồ kiến trúc, tổng kết và đối chiếu chi phí thực tế trên AWS Billing/Budgets, và kiểm thử tích hợp 4 giai đoạn.
  * **Tuần 12:** Triển khai website Workshop song ngữ, quay video demo End-to-End của nhóm, nộp bài lên FCAJ Portal & FCAJ Submission và chuẩn bị dọn tài nguyên.

### 6. Ước tính chi phí (Budget Estimation)
Toàn bộ số liệu được tính cho vùng **Asia Pacific (Sydney) — ap-southeast-2** dựa trên [AWS Pricing Calculator](https://calculator.aws/) và bảng giá chính thức mới nhất của AWS (đã tính đợt giảm giá 50% của DynamoDB On-Demand).

#### Chi phí hạ tầng (Infrastructure Costs)
* **Amazon S3 (Standard):** **$0.03 – $0.08/tháng** (lưu trữ ~1 GB cho Bronze/Silver/Gold/Web và ~10.000 lượt PUT/GET; tài khoản mới được miễn phí 5 GB trong 12 tháng đầu).
* **AWS Lambda (4 hàm):** **$0.00/tháng** (~10.000 lượt chạy và ~6.000 GB-giây/tháng; nằm gọn trong hạn mức Always Free gồm 1.000.000 lượt và 400.000 GB-giây/tháng).
* **Amazon EventBridge Scheduler:** **$0.00/tháng** (750 lượt kích hoạt/tháng: 720 lượt giờ + 30 lượt ngày; Always Free miễn phí 14.000.000 lượt/tháng).
* **Amazon SQS (Main + DLQ):** **$0.00/tháng** (~150.000 – 250.000 yêu cầu/tháng gồm cả Lambda polling; Always Free miễn phí 1.000.000 yêu cầu/tháng).
* **SSM Parameter Store & Amazon SNS:** **$0.00/tháng** (1 tham số Standard và dưới 50 email cảnh báo/tháng; đều thuộc hạn mức Always Free).
* **Amazon DynamoDB (On-Demand):** **< $0.01/tháng** (dưới 10 MB lưu trữ, ~10.000 lượt đọc + 5.000 lượt ghi/tháng; miễn phí vĩnh viễn 25 GB lưu trữ, đơn giá On-Demand tại Sydney là $0.71/1M lượt ghi và $0.1425/1M lượt đọc).
* **Amazon API Gateway (REST):** **$0.00 – $0.02/tháng** (~5.000 lượt gọi/tháng, không bật Cache; miễn phí 1M lượt/tháng trong 12 tháng đầu, sau đó $3.50/1M lượt).
* **Amazon CloudFront (OAC):** **$0.00/tháng** (dưới 5 GB băng thông và dưới 50.000 lượt HTTPS/tháng; Always Free miễn phí 1 TB truyền tải và 10.000.000 lượt/tháng).
* **Amazon Athena:** **$0.01 – $0.02/tháng** (~200 truy vấn/tháng, ~2–4 GB tính phí theo mức tối thiểu 10 MB/truy vấn với đơn giá $5.00/TB; các lệnh DDL tạo bảng miễn phí).
* **Amazon CloudWatch & AWS Budgets:** **$0.00/tháng** (1 Dashboard, 1 cảnh báo DLQ, nhật ký 7 ngày và 2 Budgets; nằm trong hạn mức Always Free).
* **Tổng nhóm hạ tầng lõi (12 dịch vụ):** **$0.05 – $0.13/tháng** (**$0.60 – $1.56/12 tháng**).
* **Amazon QuickSight / AWS Quick (BI):** **$24.00/tháng** (1 người dùng Author + 10 GB SPICE) hoặc **$40.00/tháng** (Author Pro có tính năng AI/Amazon Q).
* **Tổng chi phí ước tính toàn hệ thống:** **$24.05 – $24.13/tháng** (nếu dùng Author) hoặc **$40.05 – $40.13/tháng** (nếu dùng Author Pro). Lưu ý rằng trong AWS Organization dùng chung, gói dùng thử 30 ngày của QuickSight chỉ áp dụng 1 lần cho tài khoản tổng (Payer Account), vì vậy cần hủy đăng ký (Unsubscribe) QuickSight ngay sau khi chấm điểm xong để dừng phát sinh phí hằng tháng.

### 7. Đánh giá rủi ro (Risk Assessment)

#### Ma trận rủi ro (Risk Matrix)
* **API nguồn gián đoạn hoặc trả dữ liệu lỗi:** Tác động trung bình, xác suất trung bình.
* **Lệch kiểu dữ liệu Parquet giữa các batch ETL:** Tác động trung bình, xác suất trung bình.
* **Vượt chi phí ngoài dự kiến (QuickSight / Athena):** Tác động cao, xác suất thấp.
* **Rò rỉ khóa truy cập / Account ID lên GitHub:** Tác động cao, xác suất thấp.

#### Biện pháp phòng ngừa (Mitigation Strategies)
* **Chất lượng dữ liệu:** Worker Lambda kiểm tra cấu trúc và ngưỡng hợp lệ, lưu bản gốc tại `bronze/worker_messages/`, ghi báo cáo `FAIL` tại `reports/data_quality/`, gửi cảnh báo SNS và đẩy bản tin lỗi sang SQS DLQ.
* **Đồng bộ Schema:** Khai báo chuẩn kiểu dữ liệu trên Athena (BIGINT và DOUBLE) và ép kiểu bằng CAST khi chạy CTAS sang Gold Star Schema.
* **Kiểm soát chi phí:** Dùng Snappy Parquet kết hợp Partition Projection trên Athena, thiết lập 2 AWS Budgets (ngưỡng $20 và ngân sách tháng), đồng thời luôn kiểm tra số tiền đã sử dụng trong AWS Billing and Cost Management trên AWS Console mỗi khi bắt đầu phiên làm việc.
* **Bảo mật:** Lưu khóa API trong SSM Parameter Store (SecureString), ẩn Account ID và kiểm tra toàn bộ tệp trước khi push.

#### Kế hoạch dự phòng (Contingency Plans)
* Phát lại (replay) bản tin lỗi từ Dead-Letter Queue (DLQ) sau khi khắc phục lỗi API hoặc bộ phân tích.
* Nếu nhận cảnh báo chạm ngưỡng từ AWS Budgets, kiểm tra ngay hóa đơn chi tiết trên AWS Billing, tạm dừng các truy vấn Athena ad-hoc không cần thiết, đồng thời cân nhắc và tắt/hủy đăng ký Amazon QuickSight ngay lập tức để dừng phát sinh chi phí.

### 8. Kết quả kỳ vọng (Expected Outcomes)

#### Cải tiến kỹ thuật
* Tự động hóa hoàn toàn quy trình thu thập, làm sạch và mô hình hóa Gold Star Schema thay thế tổng hợp thủ công cho 5 thành phố lớn.
* Tách bạch hiệu quả giữa luồng phục vụ web độ trễ thấp (DynamoDB + API Gateway + CloudFront) và luồng phân tích lịch sử chi phí tối ưu (S3 + Athena + QuickSight).

#### Giá trị lâu dài
* Xây dựng bộ dữ liệu chất lượng không khí và thời tiết chuẩn hóa theo US EPA 2024+ giai đoạn 2024–2026+ phục vụ nghiên cứu lâu dài.
* Tạo khung kiến trúc Serverless Data Lakehouse tái sử dụng được, dễ dàng mở rộng thêm thành phố, cảm biến IoT thực tế hoặc bài toán dự báo Machine Learning trong tương lai.
