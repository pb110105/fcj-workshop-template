---
title: "Blog 3 - AWS IAM Role & STS AssumeRole"
date: 2026-12-04
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# AWS IAM Role & STS AssumeRole: Cấp Quyền Tạm Thời Sao Cho Đúng Và Tránh Lỗi Confused Deputy

* **Ngày đăng:** 04/12/2026
* **Nền tảng:** AWS Study Group VN (Facebook)
* **Link bài viết:** [Xem bài viết trên AWS Study Group VN](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2355955108502781/)

Hồi mới tập làm quen với AWS, nhiều người thường chọn cách nhanh nhất: tạo 1 IAM User, lấy cặp `AccessKeyId` và `SecretAccessKey` rồi gắn thẳng vào code, pipeline CI/CD hoặc gửi cho bên thứ ba sử dụng.

Cách này chạy được ngay nhưng khá nguy hiểm. Access Key của IAM User tồn tại vĩnh viễn cho tới khi bạn tự xóa, nên nếu lỡ push nhầm lên Git thì kẻ tấn công có thể dùng từ bất kỳ đâu. Giải pháp chuẩn của AWS là sử dụng **IAM Role** kết hợp **AWS STS** để cấp quyền tạm thời.

Tuy nhiên, chuyển sang IAM Role rồi mà viết **Trust Policy** sơ sài thì vẫn có thể hở bảo mật như thường, nhất là khi cấp quyền cho AWS service hoặc bên thứ ba. Bài viết này tổng hợp lại các điểm dễ nhầm từ tài liệu AWS Docs kèm sơ đồ luồng hoạt động để dễ theo dõi.

### 1. IAM Role và chứng chỉ tạm thời từ AWS STS

Khác với IAM User, IAM Role không có mật khẩu hay Access Key cố định. Muốn dùng quyền của Role, caller phải gọi API `sts:AssumeRole` (hoặc AWS service tự gọi giúp, ví dụ EC2 thông qua instance profile hay Lambda thông qua execution role).

Khi yêu cầu hợp lệ, AWS STS sẽ trả về bộ **temporary security credentials** gồm 3 phần:
* `AccessKeyId`
* `SecretAccessKey`
* `SessionToken`

Bộ key này mặc định có thời hạn sống **1 giờ** (có thể cấu hình từ **15 phút** đến tối đa **12 giờ** tùy thiết lập của Role). Nếu chẳng may bị lộ thì thiệt hại cũng bị giới hạn trong khoảng thời gian ngắn đó.

### 2. Trust Policy vs. Permissions Policy: Same-account khác gì Cross-account?

Mỗi IAM Role luôn có 2 loại policy đi kèm:
* **Trust Policy:** Quy định **AI** được phép assume Role này (khai báo ở trường `Principal`).
* **Permissions Policy:** Quy định sau khi assume xong thì được **LÀM GÌ** trên tài nguyên nào.

Điểm hay bị nhầm nhất là điều kiện để gọi `sts:AssumeRole` thành công:
* **Trong cùng một AWS Account (Same-account):** Nếu Trust Policy của Role ghi thẳng ARN cụ thể của 1 IAM User hoặc Role làm `Principal`, thì bên gọi có thể assume Role luôn mà không bắt buộc phải gắn thêm quyền `sts:AssumeRole` trong identity policy của nó (miễn không dính explicit deny).
  * *Lưu ý:* Nếu Trust Policy chỉ để `arn:aws:iam::<account-id>:root` rồi lọc bằng `aws:PrincipalArn`, thì bên gọi vẫn bắt buộc phải có quyền `sts:AssumeRole` trong identity policy.
* **Khác AWS Account (Cross-account):** Bắt buộc phải mở ở cả 2 chiều. Account A (bên gọi) phải có quyền gọi `sts:AssumeRole` tới Role ARN bên Account B, đồng thời Trust Policy của Role ở Account B phải cho phép Account A assume. Thiếu 1 trong 2 vế thì yêu cầu sẽ bị từ chối ngay.

### 3. Lỗi Confused Deputy và cách chặn bằng Condition Keys

Hiểu đơn giản, **Confused Deputy** là tình huống một bên trung gian có quyền hợp pháp (như công cụ SaaS hoặc một AWS service) bị người khác lừa để thực hiện hành động trái phép trên tài nguyên của bạn. AWS chỉ ra 2 kịch bản hay gặp nhất:

#### Case 1: Cấp quyền cho bên thứ ba (Third-Party SaaS)
* **Vấn đề:** Bạn tạo IAM Role cho một nền tảng monitoring SaaS truy cập vào tài khoản AWS của mình. Kẻ tấn công cũng đăng ký tài khoản trên chính nền tảng SaaS đó, rồi bằng cách nào đó nhập Role ARN của bạn vào cấu hình của họ. Vì SaaS nằm sẵn trong `Principal` của Trust Policy, nó có thể bị lừa assume Role vào tài khoản của bạn thay mặt kẻ tấn công.
* **Cách chặn:** Thêm điều kiện `sts:ExternalId` vào Trust Policy. Giá trị này do bên SaaS cấp riêng cho từng khách hàng (bạn không nên tự đặt bừa), và khi gọi `AssumeRole`, SaaS bắt buộc phải truyền kèm đúng ID này. Lưu ý rằng `ExternalId` không phải bí mật (ai đọc được cấu hình Role đều thấy); nó phát huy tác dụng nhờ phía SaaS quản lý chặt việc gán ID và không cho user này giả mạo ID của user khác.

Ví dụ đoạn `Condition` trong Trust Policy:

```json
"Condition": {
  "StringEquals": {
    "sts:ExternalId": "saas-provided-unique-id-12345"
  }
}
```

#### Case 2: Cấp quyền cho dịch vụ của AWS (Service Principal)
* **Vấn đề:** Khi bạn tạo Role cho một AWS service (như `s3.amazonaws.com` hoặc `events.amazonaws.com`) làm việc thay mình, nếu Trust Policy chỉ khai báo Service mà không giới hạn nguồn, thì một tài nguyên ở AWS account khác có thể kích hoạt service đó sử dụng Role của bạn.
* **Cách chặn:** Thêm điều kiện `aws:SourceArn` và/hoặc `aws:SourceAccount` (hoặc `aws:SourceOrgID`, `aws:SourceOrgPaths` nếu dùng AWS Organizations) vào Trust Policy để khóa chặt: service chỉ được assume Role khi request đến từ đúng resource hoặc account của bạn. Cần xem tài liệu của từng service để biết chính xác condition key được hỗ trợ.

### Sơ đồ luồng hoạt động (Architecture Flow)

![AWS IAM & STS: Cross-Account AssumeRole Flow](/fcj-workshop-template/images/3-BlogsPosted/3.3-Blog3/blog3-iam-sts-assumerole-flow.png)

### Kết luận

Bỏ Access Key cố định để chuyển sang IAM Role và AWS STS là bước đầu rất tốt nhằm loại bỏ rủi ro rò rỉ thông tin đăng nhập vĩnh viễn. Tuy nhiên, để an toàn thật sự thì vẫn cần viết **Trust Policy** chặt chẽ với các condition keys phù hợp (`sts:ExternalId`, `aws:SourceArn`, `aws:SourceAccount`) kết hợp nguyên tắc **Least Privilege** trên Permissions Policy của Role.

### Hình ảnh bài đăng trên AWS Study Group VN

![Bài viết Blog 3 trên AWS Study Group VN](/fcj-workshop-template/images/3-BlogsPosted/3.3-Blog3/blog3-fb-post.png)

### Tài liệu tham khảo (AWS Docs)

* [Using IAM roles](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use.html)
* [The confused deputy problem](https://docs.aws.amazon.com/IAM/latest/UserGuide/confused-deputy.html)
* [Access to AWS accounts owned by third parties (`sts:ExternalId`)](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create_for-user_externalid.html)
* [AssumeRole API Reference](https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRole.html)
