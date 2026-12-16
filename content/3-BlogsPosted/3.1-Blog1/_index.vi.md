---
title: "Blog 1 - Tối ưu truy vấn Amazon Athena trên S3"
date: 2026-11-22
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# Tối ưu truy vấn Amazon Athena trên S3: Chỉ chia Partition là chưa đủ

{{% notice info %}}
**Bài đăng công khai trên Facebook (AWS Study Group):** [Xem bài viết gốc trên Facebook](https://www.facebook.com/share/p/1HntBj9tEe/)  
**Ngày đăng:** 22/11/2026
{{% /notice %}}

Một tình huống khá phổ biến khi mới tìm hiểu về cách lưu trữ và phân tích dữ liệu trên AWS: bạn đẩy hàng trăm nghìn file log hoặc file dữ liệu dạng CSV/JSON lên **Amazon S3**, chia thư mục gọn gàng theo ngày tháng (`year=/month=/day=`), sau đó dùng **Amazon Athena** để chạy câu lệnh SQL.

Trên lý thuyết, việc chia thư mục (**Partitioning**) đã giúp thu hẹp phạm vi tìm kiếm. Nhưng thực tế, nhiều câu truy vấn vẫn chạy chậm và phát sinh chi phí quét dữ liệu (**data scanned**) cao hơn dự kiến.

Bài viết này em tổng hợp từ tài liệu chính thức của AWS để phân tích cơ chế hoạt động của Athena khi đọc dữ liệu từ S3, lý do vì sao chỉ chia Partition là chưa đủ, và những đánh đổi cần cân nhắc khi thiết kế tầng lưu trữ. *(Lưu ý: Bài viết tập trung phân tích cơ chế kiến trúc từ tài liệu AWS, chưa bao gồm kết quả benchmark trên hệ thống thực tế).*

---

### 1. Cơ chế tính phí và quét dữ liệu của Amazon Athena

**Amazon Athena** là dịch vụ truy vấn tương tác (serverless) cho phép dùng chuẩn SQL để phân tích dữ liệu trực tiếp trên Amazon S3 mà không cần dựng server hay nạp dữ liệu vào database truyền thống.

Điểm cốt lõi cần nắm là mô hình chi phí của Athena:

* Athena tính phí dựa trên **dung lượng dữ liệu thực tế được quét (data scanned)** cho mỗi câu truy vấn (có mức tối thiểu cho mỗi lần chạy).
* Khi bạn chạy một câu `SELECT`, Athena phải tải dữ liệu từ S3 về để đọc và lọc. Do đó, muốn truy vấn nhanh và rẻ, nguyên tắc quan trọng nhất là **giảm tối đa lượng byte mà Athena phải đọc từ S3**.

---

### 2. Chia Partition giúp gì - và vẫn bị nghẽn ở đâu?

**Partitioning** là kỹ thuật tổ chức dữ liệu trên S3 thành các thư mục con dựa trên một hoặc nhiều cột khóa (ví dụ: `s3://my-bucket/orders/year=2026/month=10/`). Khi câu lệnh SQL có điều kiện `WHERE year = '2026' AND month = '10'`, Athena sẽ bỏ qua toàn bộ các thư mục của tháng khác.

Tuy nhiên, **bên trong đúng thư mục đã chọn**, hiệu năng và chi phí vẫn chịu tác động lớn bởi hai yếu tố khác:

#### (1) Định dạng lưu trữ hàng (Row-based) vs. Định dạng lưu trữ cột (Columnar)

* Với các định dạng lưu theo hàng như **CSV** hoặc **JSON**, dữ liệu của một bản ghi nằm liền kề nhau. Nếu bảng của bạn có **40 cột** nhưng câu truy vấn chỉ cần `SELECT order_id, total_amount`, Athena vẫn buộc phải đọc toàn bộ nội dung file từ đầu đến cuối rồi mới tách lấy 2 cột đó.
* Ngược lại, các định dạng lưu theo cột như **Apache Parquet** hoặc **ORC** gom dữ liệu của từng cột vào các khối riêng biệt kèm metadata. Khi chạy câu lệnh trên, Athena chỉ đọc đúng khối dữ liệu của cột `order_id` và `total_amount`, bỏ qua 38 cột còn lại, đồng thời tận dụng khả năng nén dữ liệu tốt hơn.

#### (2) Vấn đề quá nhiều file nhỏ (The Small Files Problem)

Giả sử cùng một thư mục ngày có tổng dung lượng **100 MB**, nhưng được chia thành **50.000 file nhỏ** (mỗi file khoảng 2 KB) thay vì **1 file 100 MB**.

Khi truy vấn, Athena phải tốn rất nhiều thời gian để liệt kê danh sách object trên S3, mở hàng chục nghìn kết nối HTTP, đọc phần header/footer của từng file, đồng thời làm tăng số lượng yêu cầu `GET` lên S3. Lúc này, nút thắt không nằm ở tốc độ tính toán SQL mà nằm ở **chi phí I/O và metadata overhead**.

![Sơ đồ so sánh tối ưu truy vấn Amazon Athena trên S3: Row-based vs Columnar & Partitioning](/fcj-workshop-template/images/3-BlogsPosted/3.1-Blog1/athena-optimization.png)

---

### 3. Đánh đổi khi tối ưu: Không phải lúc nào cũng nên gom file hay chia nhỏ Partition

Theo tài liệu hướng dẫn tối ưu hiệu năng của AWS, mỗi kỹ thuật đều có mặt trái nếu áp dụng máy móc:

* **Chi phí tiền xử lý (ETL/Compaction):** Dữ liệu sinh ra từ ứng dụng hoặc IoT thường mặc định ở dạng JSON/CSV nhỏ lẻ. Để chuyển sang **Parquet** và gộp thành các file kích thước lớn (AWS khuyến nghị kích thước file tối ưu thường từ khoảng **128 MB** trở lên), bạn cần thêm một bước xử lý trung gian (ví dụ dùng AWS Glue, Lambda hoặc batch job), phát sinh thêm chi phí compute và độ trễ trước khi dữ liệu sẵn sàng để query.
* **Chia quá nhiều Partition (Over-partitioning):** Nếu chia partition theo những cột có quá nhiều giá trị riêng biệt (ví dụ chia theo `user_id` hoặc từng phút), hệ thống sẽ sinh ra hàng triệu partition. Khi đó, thời gian Athena và **AWS Glue Data Catalog** tìm kiếm metadata của các partition (`GetPartitions`) thậm chí còn lâu hơn cả thời gian đọc dữ liệu.

---

### 4. Câu hỏi kiểm tra trước khi thiết kế lưu trữ cho Athena

1. Dữ liệu chỉ dùng để lưu trữ thô (raw backup) hay sẽ được truy vấn thường xuyên theo từng nhóm cột cụ thể?
2. Các cột dùng làm **Partition Key** có xuất hiện thường xuyên trong mệnh đề `WHERE` và có số lượng giá trị vừa phải (*low-to-medium cardinality*) hay không?
3. Hệ thống đẩy dữ liệu lên S3 đang tạo ra nhiều file siêu nhỏ theo từng request hay đã có cơ chế gom lô (*buffering/compaction*)?
4. Chi phí chạy job chuyển đổi sang **Parquet/ORC** có thấp hơn chi phí tiết kiệm được từ việc giảm dung lượng quét trên Athena hay không?

---

### Kết luận

**Chia Partition** giúp Athena biết nên bỏ qua thư mục nào, còn **định dạng lưu trữ cột (Parquet/ORC)** và **kích thước file hợp lý** quyết định Athena đọc dữ liệu bên trong thư mục đó nhanh và rẻ đến mức nào. Hiểu rõ sự phối hợp giữa ba yếu tố này giúp tránh tình trạng thiết kế đúng cấu trúc thư mục nhưng hóa đơn truy vấn S3 vẫn tăng cao.

### Tài liệu tham khảo chính thức của AWS

* [Top 10 Performance Tuning Tips for Amazon Athena](https://docs.aws.amazon.com/athena/latest/ug/performance-tuning.html)
* [Partitioning data in Amazon Athena](https://docs.aws.amazon.com/athena/latest/ug/partitions.html)
* [Using columnar storage formats (Parquet / ORC)](https://docs.aws.amazon.com/athena/latest/ug/columnar-storage.html)
* [Amazon Athena Pricing (Data scanned model)](https://aws.amazon.com/athena/pricing/)

![Blog 1 trên AWS Study Group](/fcj-workshop-template/images/3-BlogsPosted/3.1-Blog1/blog1-fb-post.png)