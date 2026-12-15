---
title: "FCAJ Community Day"
date: 2026-10-31
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# Bài thu hoạch “FCAJ Community Day”

### Thông tin sự kiện

- **Thời gian:** 09:00–12:00, ngày 31/10/2026.
- **Địa điểm:** Bitexco Financial Tower, Thành phố Hồ Chí Minh.
- **Vai trò:** Người tham dự.

### Mục đích của sự kiện

- Giới thiệu nguồn tài liệu và cách bắt đầu học AWS.
- Chia sẻ kinh nghiệm sử dụng AI trong quá trình phát triển phần mềm.
- Tìm hiểu cách xây dựng ứng dụng serverless và hệ thống xử lý bất đồng bộ.
- Chia sẻ kinh nghiệm thực tập, thực hiện project và kiểm soát chi phí AWS.
- Hướng dẫn bắt đầu và duy trì việc đóng góp cho các dự án mã nguồn mở.

### Diễn giả và các phiên chia sẻ

- **Minh Tuấn:** Lộ trình học AWS cho người mới bắt đầu.
- **Henry Đức Bùi:** Lessons Learned from Building Software Factories.
- **Phúc Khang:** Chia sẻ hành trình thực tập và kinh nghiệm xây dựng project trên AWS.
- **Phiên AWS Lambda:** AWS Lambda Web Functions: Rethinking Serverless Web Architecture.
- **Cẩm Đào:** Amazon SQS: Building Asynchronous Systems.
- **Phiên mã nguồn mở:** Start & Maintain Consistency with Open Source Contributing.

### Nội dung nổi bật

#### Lộ trình học AWS cho người mới bắt đầu

Phiên mở đầu giới thiệu ba nguồn học tập và kết nối cộng đồng:

- **AWS Skill Builder:** Học kiến thức nền tảng, tìm hiểu lộ trình theo vai trò và chuẩn bị kiến thức cho chứng chỉ.
- **AWS Study Group:** Thực hành các bài lab có hướng dẫn và trao đổi với cộng đồng.
- **AWS Builder Center:** Đọc bài viết, chia sẻ kiến thức và tìm hiểu các hoạt động dành cho người xây dựng ứng dụng trên AWS.

Diễn giả gợi ý kết hợp học lý thuyết với thực hành. Sau mỗi bài lab, người học nên kiểm tra kết quả, ghi lại lỗi và những điều đã học được, sau đó thử xây dựng một project nhỏ.

Một lưu ý được nhấn mạnh là dọn dẹp tài nguyên sau khi thực hành. Tài nguyên không còn sử dụng nhưng vẫn được giữ lại có thể tiếp tục phát sinh chi phí.

#### Lessons Learned from Building Software Factories

Phiên chia sẻ trình bày kinh nghiệm đưa AI vào quy trình phát triển phần mềm, từ thảo luận ý tưởng đến viết code, kiểm thử và review.

- Cần làm rõ yêu cầu và trao đổi về giải pháp trước khi bắt đầu triển khai.
- AI có thể hỗ trợ tổng hợp nội dung thảo luận, viết tài liệu và thực hiện các công việc lập trình.
- Khi nhiều agent hoạt động cùng lúc, việc kiểm tra kết quả và ra quyết định của con người vẫn là một phần quan trọng.
- Nút thắt không chỉ nằm ở mô hình AI mà còn có thể nằm ở tài nguyên máy tính, môi trường phát triển và thời gian chạy kiểm thử.
- Công cụ nội bộ, tái sử dụng môi trường và cơ chế cache kết quả kiểm thử có thể hỗ trợ cải thiện hiệu quả làm việc.

Điểm đáng chú ý là việc sử dụng AI cần đi cùng quy trình rõ ràng. Tạo ra nhiều code hơn chưa đủ; đội ngũ vẫn cần bảo đảm chất lượng và khả năng kiểm chứng kết quả.

#### Hành trình thực tập và xây dựng project trên AWS

Phúc Khang chia sẻ quá trình học serverless và thực hiện project trong thời gian thực tập.

Nội dung đề cập đến việc kết hợp các dịch vụ như AWS Lambda, Amazon DynamoDB, Amazon SQS, Amazon EventBridge và Amazon Cognito.

Các kinh nghiệm nổi bật gồm:

- Xây dựng lộ trình học dựa trên nhu cầu của project.
- Hiểu vai trò và cách kết nối các dịch vụ trước khi đưa vào kiến trúc.
- Theo dõi số lượt request, kể cả trong quá trình thử nghiệm.
- Chú ý cơ chế polling khi sử dụng hàng đợi vì vẫn có thể phát sinh request khi ứng dụng ít hoạt động.
- Quản lý cấu hình tập trung để giảm việc lặp lại thông tin ở nhiều nơi.
- Cân nhắc độ phức tạp khi phân chia tài nguyên trên nhiều tài khoản AWS.

Phiên chia sẻ cho thấy những vấn đề về chi phí và quản lý cấu hình có thể xuất hiện ngay trong một project học tập, không chỉ ở hệ thống lớn.

#### AWS Lambda Web Functions: Rethinking Serverless Web Architecture

Phiên này giới thiệu cách tiếp cận mới trong việc chạy ứng dụng web với Lambda, đồng thời so sánh với cách triển khai truyền thống.

Các nội dung chính gồm:

- Khả năng xử lý HTTP và nhiều request đồng thời trong môi trường thực thi.
- Ảnh hưởng của lớp adapter đến quá trình xử lý request.
- Cách tiếp cận tính phí theo thời gian CPU hoạt động được trình bày trong phiên.
- So sánh hiệu năng và cách vận hành với ứng dụng chạy bằng container.

Qua phần trình bày, việc lựa chọn nền tảng chạy ứng dụng cần dựa trên đặc điểm của workload, thời gian xử lý, mức sử dụng tài nguyên và chi phí thực tế.

#### Amazon SQS: Building Asynchronous Systems

Diễn giả sử dụng một tình huống xử lý tác vụ AI để giải thích sự khác nhau giữa đồng bộ và bất đồng bộ.

Với cách xử lý đồng bộ, người dùng phải chờ tác vụ hoàn thành trước khi nhận kết quả. Với cách xử lý bất đồng bộ, API có thể tiếp nhận công việc, đưa message vào hàng đợi và trả về trạng thái đang chờ xử lý.

Các khái niệm được giới thiệu gồm:

- **Producer và Consumer:** Thành phần gửi message và thành phần nhận message để xử lý.
- **Standard Queue và FIFO Queue:** Hai loại hàng đợi với đặc điểm khác nhau về thứ tự và cơ chế giao nhận.
- **Visibility Timeout:** Khoảng thời gian message tạm thời không xuất hiện với các consumer khác sau khi được nhận.
- **Long Polling:** Chờ message trong một khoảng thời gian để hạn chế các lần nhận không có dữ liệu.
- **Dead-letter Queue:** Lưu các message không xử lý thành công sau số lần nhận được cấu hình để phục vụ kiểm tra và xử lý tiếp.

Phần demo minh họa việc tạo queue, gửi message và nhận message để xử lý.

Phần hỏi đáp cũng đề cập đến tình huống consumer đã xử lý công việc nhưng chưa xóa được message. Đây là lý do cần quan tâm đến khả năng xử lý lặp mà không tạo ra kết quả trùng.

#### Bắt đầu và duy trì đóng góp mã nguồn mở

Phiên cuối chia sẻ kinh nghiệm tìm công việc phù hợp và duy trì việc đóng góp cho các dự án mã nguồn mở.

- Người mới có thể bắt đầu từ các issue có phạm vi rõ ràng, chẳng hạn những issue được gắn nhãn `good first issue`.
- Cần đọc hướng dẫn đóng góp và hiểu yêu cầu trước khi sửa code.
- Pull request có thể cần nhiều thời gian để được review và merge.
- Khi đã quen với dự án, người đóng góp có thể chủ động tìm lỗi hoặc đề xuất cải tiến.
- Việc trao đổi với maintainer và phản hồi các yêu cầu review cũng là một phần của quá trình đóng góp.

Thông điệp nổi bật là nên bắt đầu từ việc vừa sức và duy trì đều đặn, thay vì chỉ tìm những dự án lớn hoặc những thay đổi có quy mô lớn.

### Những gì học được

#### Cách học AWS có hệ thống

- Kết hợp tài liệu lý thuyết, bài lab và project để hiểu rõ hơn cách sử dụng dịch vụ.
- Sau khi thực hành, cần kiểm tra kết quả và ghi lại những lỗi đã gặp.
- Việc đọc bài viết và tham gia cộng đồng giúp tiếp cận thêm kinh nghiệm từ người khác.

#### Tư duy thiết kế và vận hành

- Mỗi dịch vụ trong kiến trúc cần có vai trò rõ ràng.
- Xử lý bất đồng bộ giúp tách các thành phần, nhưng cần thiết kế thêm cơ chế retry, kiểm tra lỗi và chống xử lý trùng.
- Chi phí có thể phát sinh từ những hoạt động ít được chú ý, chẳng hạn polling hoặc tài nguyên thử nghiệm chưa được dọn dẹp.

#### Sử dụng AI trong phát triển phần mềm

- Cần chuẩn bị yêu cầu và ngữ cảnh rõ ràng để AI hỗ trợ hiệu quả.
- Kết quả do AI tạo ra vẫn cần được kiểm thử và đánh giá.
- Hiệu quả làm việc phụ thuộc cả vào quy trình, công cụ và khả năng phối hợp của đội ngũ.

#### Đóng góp cho cộng đồng

- Đóng góp mã nguồn mở có thể bắt đầu từ những thay đổi nhỏ.
- Cần kiên nhẫn với quá trình review và sẵn sàng chỉnh sửa theo góp ý.
- Chia sẻ tài liệu và bài học thực hành cũng là cách đóng góp cho cộng đồng.

### Định hướng ứng dụng vào project

- Làm rõ đầu vào, đầu ra và vai trò của từng thành phần trước khi triển khai.
- Với luồng sử dụng SQS và Lambda, tìm hiểu kỹ Visibility Timeout, retry và Dead-letter Queue.
- Thiết kế cách nhận diện dữ liệu trùng để hạn chế ghi lặp khi message được xử lý lại.
- Theo dõi log, số lượt request và chi phí trong quá trình kiểm thử.
- Sử dụng AI để hỗ trợ đọc tài liệu, giải thích lỗi và gợi ý code, đồng thời tự kiểm tra kết quả.
- Duy trì mã nguồn và hướng dẫn sử dụng rõ ràng để thuận tiện bàn giao và làm việc nhóm.

### Trải nghiệm trong sự kiện

Sự kiện giúp tôi tiếp cận nhiều góc nhìn, từ cách bắt đầu học AWS đến kinh nghiệm xây dựng và vận hành phần mềm. Các ví dụ về lỗi, chi phí và khó khăn trong project giúp nội dung dễ liên hệ hơn với quá trình thực hành của bản thân.

#### Nội dung quan tâm nhất

Tôi quan tâm đến phần chia sẻ về Amazon SQS và kinh nghiệm thực hiện project trong kỳ thực tập.

Phần SQS giúp tôi hình dung rõ hơn cách tách bước tiếp nhận dữ liệu khỏi bước xử lý. Các nội dung về Visibility Timeout, Dead-letter Queue và xử lý trùng cũng gợi ra những vấn đề cần tìm hiểu trước khi xây dựng một luồng xử lý bất đồng bộ.

Chia sẻ về hành trình thực tập cho thấy một project cần được quan tâm cả về chức năng, cấu hình và chi phí, thay vì chỉ dừng ở việc chạy thành công.

#### Kết nối và trao đổi

Không khí chia sẻ và phần hỏi đáp giúp tôi có thêm góc nhìn từ những người đang học tập, thực tập và làm việc với AWS.

Tôi nhận thấy những câu hỏi về lỗi và tình huống thực tế có thể giúp làm rõ nhiều vấn đề mà việc đọc tài liệu riêng lẻ chưa thể hiện đầy đủ. Đây cũng là động lực để tôi chủ động ghi lại vấn đề khi thực hành và tìm kiếm sự hỗ trợ khi cần.

#### Bài học rút ra

- **Học đi đôi với kiểm chứng:** Không chỉ làm theo hướng dẫn mà cần hiểu mục đích của từng bước và kiểm tra kết quả.
- **Quan tâm đến vận hành từ đầu:** Retry, dữ liệu trùng, log và chi phí cần được cân nhắc ngay khi thiết kế.
- **Duy trì tiến độ bằng việc nhỏ:** Chia công việc thành từng phần, ghi lại kết quả và cập nhật tài liệu giúp quá trình thực hiện dễ kiểm soát hơn.

### Một số hình ảnh khi tham gia sự kiện
![Check-in tại FCAJ Community Day](fcj-workshop-template/static/images/4-Events/4.1-Event1/event1.jpg)

> Sự kiện giúp tôi có thêm định hướng cho project cá nhân và nhận ra giá trị của việc học hỏi từ kinh nghiệm thực tế của cộng đồng AWS.