---
title: "Blog 2 - Hỏi đáp tài liệu nội bộ bằng AI (RAG)"
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# HỎI ĐÁP TÀI LIỆU NỘI BỘ BẰNG AI: MỘT CÁCH THIẾT KẾ TRÊN AWS

{{% notice info %}}
**Bài đăng công khai trên Facebook (AWS Study Group):** [Xem bài viết gốc trên Facebook](https://www.facebook.com/share/p/1HxeQsJDfb/)
{{% /notice %}}

Tìm kiếm thông tin trong tài liệu nội bộ có thể mất nhiều thời gian. Một quy trình nằm trong PDF, hướng dẫn sản phẩm ở thư mục khác, còn chính sách mới được cập nhật trong một phiên bản riêng. Ngay cả khi tìm được đúng file, người dùng vẫn phải đọc và tự tổng hợp thông tin.

Bài viết này tìm hiểu một hướng xây dựng trợ lý hỏi đáp tài liệu bằng Amazon Bedrock và Retrieval-Augmented Generation (RAG). Người dùng có thể đặt câu hỏi bằng ngôn ngữ thông thường, nhận câu trả lời và xem nguồn tài liệu được sử dụng.

Đây là kiến trúc đề xuất dựa trên quá trình tìm hiểu tài liệu, chưa được triển khai và kiểm thử thành hệ thống thực tế.

---

### RAG giúp giải quyết việc gì?

RAG truy xuất thông tin liên quan trước, sau đó sử dụng thông tin đó để hỗ trợ mô hình tạo câu trả lời.

Ví dụ, khi người dùng hỏi “Thủ tục đăng ký công tác gồm những bước nào?”, hệ thống tìm các đoạn liên quan trong tài liệu của tổ chức rồi cung cấp cho mô hình làm ngữ cảnh.

Cách này giúp câu trả lời có căn cứ từ dữ liệu nội bộ và cho phép người dùng kiểm tra nguồn. Tuy nhiên, RAG không bảo đảm mọi câu trả lời đều chính xác.

### Các thành phần trong kiến trúc

| Thành phần | Vai trò |
| --- | --- |
| Amazon S3 | Lưu tài liệu gốc trong bucket riêng tư |
| Amazon Bedrock Knowledge Bases | Điều phối việc nạp tài liệu và truy xuất nội dung liên quan |
| Mô hình embedding trên Amazon Bedrock | Chuyển các đoạn tài liệu và câu hỏi thành biểu diễn số để tìm kiếm theo ý nghĩa |
| Amazon OpenSearch Serverless | Lưu trữ và tìm kiếm vector tài liệu |
| Mô hình sinh câu trả lời trên Amazon Bedrock | Tạo câu trả lời dựa trên nội dung được truy xuất |
| Amazon Cognito | Xác thực người dùng và cấp token |
| Amazon API Gateway | Kiểm tra token truy cập và tiếp nhận yêu cầu |
| AWS Lambda | Kiểm tra yêu cầu, áp dụng phạm vi truy xuất được phép và gọi Bedrock |
| Amazon CloudWatch | Thu thập log của Lambda để hỗ trợ theo dõi thực thi và xử lý lỗi |

### Luồng nạp tài liệu

Người quản trị đưa tài liệu lên S3 và bắt đầu đồng bộ Knowledge Base. Quá trình nạp dữ liệu chia tài liệu thành các đoạn nhỏ, tạo embedding và lưu vào chỉ mục vector.

Đưa file lên S3 chưa có nghĩa tài liệu đã sẵn sàng để hỏi đáp. Quá trình đồng bộ phải hoàn thành thành công. Khi tài liệu được sửa hoặc xóa, dữ liệu đã lập chỉ mục cũng cần được cập nhật tương ứng.

### Luồng hỏi đáp

1. Người dùng đăng nhập thông qua Amazon Cognito.
2. Ứng dụng gửi câu hỏi và token truy cập đến API Gateway.
3. API Gateway kiểm tra token rồi chuyển yêu cầu đến Lambda.
4. Lambda xác định phạm vi tài liệu người dùng được phép truy cập và gọi RetrieveAndGenerate.
5. Bedrock Knowledge Bases tìm các đoạn liên quan và sử dụng mô hình để tạo câu trả lời.
6. Ứng dụng hiển thị câu trả lời cùng thông tin nguồn.

### Kiểm soát quyền truy cập tài liệu

Đăng nhập thành công không có nghĩa người dùng được phép đọc mọi tài liệu.

Bản thử nghiệm ban đầu có thể sử dụng một nhóm tài liệu dùng chung cho tất cả người dùng được cấp phép. Khi bổ sung tài liệu riêng của từng phòng ban, backend phải giới hạn phạm vi truy xuất dựa trên danh tính đã xác thực và các quy tắc phân quyền đáng tin cậy.

Tên phòng ban do người dùng tự gửi không được dùng làm căn cứ cấp quyền. Việc mở hoặc tải tài liệu nguồn cũng cần được kiểm tra quyền truy cập.

### Chất lượng câu trả lời và các hạn chế

Hệ thống có thể tìm nhầm phiên bản cũ, truy xuất đoạn chưa đủ thông tin hoặc gặp các tài liệu mâu thuẫn. Mô hình cũng có thể diễn giải sai nội dung được cung cấp.

Vì vậy, cần kiểm thử các trường hợp:

- Câu hỏi có câu trả lời rõ ràng trong tài liệu.
- Câu hỏi cần tổng hợp thông tin từ nhiều đoạn.
- Câu hỏi không có thông tin hỗ trợ.
- Tài liệu cũ hoặc có nội dung mâu thuẫn.
- Yêu cầu truy cập tài liệu ngoài phạm vi được phép.

Khi thiếu căn cứ, trợ lý nên nói rõ chưa tìm thấy đủ thông tin để trả lời. Nguồn trích dẫn cũng cần được kiểm tra để xác nhận có thực sự hỗ trợ câu trả lời hay không.

### Chi phí cần cân nhắc

Chi phí có thể phát sinh từ xử lý tài liệu, tạo embedding, lưu trữ và tìm kiếm vector, sử dụng mô hình, xử lý API và lưu log.

Cần đặc biệt xem xét cách tính phí của OpenSearch Serverless. Không nên mặc định hệ thống sẽ không phát sinh chi phí khi không có người đặt câu hỏi.

Khi thử nghiệm, nên bắt đầu với ít tài liệu, giới hạn độ dài câu hỏi và câu trả lời, theo dõi mức sử dụng và thiết lập cảnh báo ngân sách.

### Vì sao bắt đầu mà chưa dùng AI Agent?

Một quy trình RAG rõ ràng là hướng khởi đầu phù hợp với nhu cầu tìm thông tin và trả lời theo tài liệu.

Có thể cân nhắc khả năng agent khi trợ lý cần thực hiện thêm hành động như tạo ticket, tra cứu đơn hàng hoặc cập nhật hệ thống khác.

### Điều rút ra

Xây dựng trợ lý tài liệu không chỉ là kết nối mô hình AI với các file PDF. Việc cập nhật tài liệu, kiểm soát quyền, chất lượng truy xuất và đánh giá câu trả lời đều ảnh hưởng đến hiệu quả sử dụng.

Thiết kế này hướng đến việc giúp người dùng tìm thông tin nhanh hơn, kiểm tra được nguồn và nhận biết khi chưa đủ căn cứ để trả lời.

**Link bài viết:** <https://www.facebook.com/share/p/1HxeQsJDfb/>

![Post](/fcj-workshop-template/images/3-BlogsPosted/3.2-Blog2/blog2.png)
