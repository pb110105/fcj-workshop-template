---
title : "Chuẩn bị & Cấu hình IAM ban đầu"
date : "2026-12-15"
weight : 1
chapter : false
pre : " <b> 5.1. </b> "
draft : false
---

Trước khi triển khai các tài nguyên AWS cho hệ thống **Serverless Urban Air Quality (AQI) & Weather Data Lakehouse**, nhóm thực hiện cấu hình một **IAM User Group** dùng chung và tạo **IAM User** riêng cho cả 4 thành viên. Cách làm này giúp các thành viên phối hợp trên cùng tài khoản AWS mà không gặp lỗi `Access Denied` khi tạo IAM Role cho Lambda, EventBridge, API Gateway hay CloudFront OAC.

---

#### Bước 1: Đăng nhập vào tài khoản làm việc chung và chọn đúng Region

1. Tại màn hình chọn tài khoản AWS, bấm **Sign in** ở tài khoản làm việc chung của nhóm: **`Console Dot Dream` (`3699-0485-8402`)**.
2. Nhìn lên góc trên bên phải thanh menu (cạnh tên tài khoản), bấm chọn Region là **Asia Pacific (Sydney) `ap-southeast-2`** để khớp với sơ đồ kiến trúc của nhóm.

{{% notice note %}}
**IAM là dịch vụ toàn cục (Global):** Các IAM User, User Group và Policy có hiệu lực trên toàn bộ tài khoản. Toàn bộ tài nguyên theo vùng trong sơ đồ kiến trúc (S3, Lambda, SQS, EventBridge, DynamoDB, API Gateway, Athena, QuickSight) đều được triển khai tại **Asia Pacific (Sydney) `ap-southeast-2`**, vì vậy hãy đảm bảo cả AWS Console và AWS CLI đều đặt Region mặc định là **`ap-southeast-2`**.
{{% /notice %}}

---

#### Bước 2: Tạo nhóm quyền (User Group) cho cả team

Tạo trước một nhóm quyền giúp cả 4 thành viên không bị lỗi `"Access Denied"` khi tạo IAM Role cho Lambda, EventBridge, API Gateway hay CloudFront OAC.

1. Gõ **`IAM`** vào thanh tìm kiếm trên cùng của AWS Console và mở dịch vụ **IAM**.
2. Ở menu bên trái, chọn **User groups** → bấm nút **Create group**.
3. Đặt tên nhóm ở ô **User group name**: **`FCAJ-Lakehouse-Team`**.
4. Kéo xuống mục **Attach permissions policies**, tìm và tích chọn:
   - **`PowerUserAccess`** (cho phép tạo và dùng toàn bộ dịch vụ AWS: S3, Lambda, SQS, SNS, DynamoDB, API Gateway, CloudFront, Athena, QuickSight...).
   - **`IAMFullAccess`** (cần thiết để Lambda, EventBridge, Step Functions/Athena và Terraform tự tạo Execution Role khi triển khai và vận hành).
5. Bấm **Create group**.

---

#### Bước 3: Tạo lần lượt 4 IAM User cho 4 thành viên

1. Ở menu bên trái của **IAM**, chọn **Users** → bấm **Create user**.
2. **Mục User details:**
   - Nhập **User name** cho thành viên đầu tiên (tạo lần lượt cho 4 thành viên: `tv1-hai`, `tv2-bao`, `tv3-hoang`, `tv4-quoc`).
   - Tích chọn **Provide user access to the AWS Management Console**.
   - Ở mục **Console password**, chọn **Custom password**, nhập mật khẩu dễ nhớ cho thành viên đó, và **bỏ tích** ô **Users must create a new password at next sign-in** để các bạn đăng nhập vào làm được ngay.
   - Bấm **Next**.
3. **Mục Set permissions:**
   - Chọn **Add user to group**, tích chọn nhóm **`FCAJ-Lakehouse-Team`** vừa tạo ở Bước 2 → bấm **Next**.
4. **Mục Review and create:**
   - Kiểm tra lại thông tin và bấm **Create user**.
5. **Lưu thông tin đăng nhập:**
   - Màn hình cuối sẽ hiện **Console sign-in URL** có dạng: `https://<ACCOUNT_ID>.signin.aws.amazon.com/console` (ví dụ: `https://369904858402.signin.aws.amazon.com/console`).
   - Bấm **Download .csv file** hoặc copy lại đường link này cùng **User name** + **Password** để gửi riêng cho từng bạn.
6. Lặp lại **Bước 3** thêm 3 lần cho 3 thành viên còn lại (`tv2-bao`, `tv3-hoang`, `tv4-quoc`).

---

#### Bước 4: Kiểm tra kết quả trên AWS IAM Console

Truy cập **IAM → Users** và xác nhận cả 4 tài khoản thành viên (`tv1-hai`, `tv2-bao`, `tv3-hoang`, `tv4-quoc`) đã xuất hiện trong danh sách với **`Groups = 1`** (thuộc nhóm `FCAJ-Lakehouse-Team`), bên cạnh tài khoản `admin-setup` ban đầu.

![Danh sách IAM Users đã cấu hình](/fcj-workshop-template/images/5-Workshop/5.1-Preparation/01-iam-users.jpg)

{{% notice warning %}}
**Lưu ý bảo mật (Credential Hygiene):**
- Tuyệt đối không đưa file `.csv` chứa thông tin đăng nhập hoặc mật khẩu lên Git; chỉ gửi thông tin tài khoản qua kênh riêng tư cho từng thành viên.
- Bộ quyền `PowerUserAccess` + `IAMFullAccess` được sử dụng để thuận tiện trong phạm vi Workshop. Trong môi trường thực tế (Production), cần bật **MFA** cho từng IAM User và áp dụng nguyên tắc **ít đặc quyền nhất (Least Privilege)**.
{{% /notice %}}

{{% notice tip %}}
**Bước tiếp theo:** Sau khi hoàn tất tài khoản và phân quyền cho nhóm, chuyển sang [5.2 Thu thập Dữ liệu & Tầng Bronze (Ingestion)](../5.2-ingestion/) để thu thập dữ liệu lịch sử, tạo S3 Bucket và triển khai pipeline hàng giờ bằng Terraform.
{{% /notice %}}
