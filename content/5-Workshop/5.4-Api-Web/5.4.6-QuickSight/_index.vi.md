---
title: "Thiết lập QuickSight đa tài khoản & FinOps"
date: 2026-12-15
weight: 6
chapter: false
pre: " <b> 5.4.6. </b> "
---

## 1. Bối cảnh Multi-Account & Nguyên nhân lỗi `quicksight:subscribe`

Toàn bộ hạ tầng dữ liệu của hệ thống **Serverless Urban AQI & Weather Data Lakehouse** (S3 Lakehouse, Ingestion/ETL Lambda, SQS, DynamoDB `aqi_city`, API Gateway và Amazon Athena) được triển khai tập trung tại **Member Account** ở Region **`ap-southeast-2` (Sydney)**, nằm dưới sự quản lý của **AWS Organizations Management Account**.

Khi kích hoạt **Amazon QuickSight (AWS Quick)** để **Thành viên 4 (`tv4-quoc`)** kết nối Amazon Athena và trực quan hóa dữ liệu Parquet trên tầng `silver/` và `gold/`, hệ thống báo lỗi chặn quyền từ **Service Control Policy (SCP)**:

> `... is not authorized to perform: quicksight:subscribe on resource: arn:aws:quicksight:us-east-1:<MEMBER_ACCOUNT_ID>:* with an explicit deny in a service control policy ...`

### Phân tích nguyên nhân
1. Dù tài nguyên dữ liệu đặt ở **`ap-southeast-2`**, thao tác đăng ký khởi tạo tài khoản QuickSight (`quicksight:subscribe`) bắt buộc đi qua endpoint điều khiển trung tâm tại **`us-east-1`**.
2. Management Account đang bật SCP khóa vùng (`AdvancedModeRegionRestrictionSecurityControlPolicy`). Trong khối `UsEast1Partitional` (`NotAction`), policy trước đó chỉ mở đúng `quicksight:DescribeAccountSubscription` nên đã chặn lệnh `quicksight:subscribe`.
3. Nhóm không kích hoạt QuickSight bên Management Account vì tài khoản quản trị chỉ dùng cho thanh toán/tổ chức, tách biệt với S3 Lakehouse, Glue Data Catalog, Athena và IAM User của Thành viên 4 trên Member Account.

---

## 2. Bước 1: Điều chỉnh tối thiểu SCP trên Management Account

Để giữ nguyên cơ chế khóa vùng cho các dịch vụ khác và giữ toàn bộ các policy chống vượt ngân sách (`BudgetsSpendLimitDenyBedrockUsage`, `BudgetsSpendLimitDenyLambdaUsage`, `BudgetsSpendLimitDenyNewWorkloads`, `BudgetsSpendLimitDenySageMakerUsage`), em chỉ chỉnh đúng 1 dòng trên Management Account:

1. Đăng nhập **Management Account** → vào **AWS Organizations → Policies → Service control policies**.
2. Chọn policy **`AdvancedModeRegionRestrictionSecurityControlPolicy`**.
3. Trong khối `"Sid": "UsEast1Partitional"` (`"Effect": "Deny"`, `"aws:RequestedRegion": "us-east-1"`), cập nhật danh sách `"NotAction"`:
   * **Trước khi sửa:** `"quicksight:DescribeAccountSubscription",`
   * **Sau khi sửa:** `"quicksight:*",`
4. Lưu thay đổi để mở quyền đăng ký/hủy QuickSight qua control-plane `us-east-1` mà không ảnh hưởng tới giới hạn vùng của các dịch vụ tính toán hay lưu trữ.

![SCP Policy AdvancedModeRegionRestrictionSecurityControlPolicy đã mở quicksight:*](/images/5-Workshop/5.4-Api-Web/quicksight-scp-policy.png)

---

## 3. Bước 2: Kích hoạt Amazon QuickSight (AWS Quick) tại `ap-southeast-2`

Sau khi SCP có hiệu lực, kích hoạt QuickSight một lần duy nhất trên **Member Account** với cấu hình tiết kiệm chi phí:

| Hạng mục cấu hình | Giá trị đã chọn | Lý do kỹ thuật & Tối ưu chi phí |
| --- | --- | --- |
| **Account name** | `urban-aqi-lakehouse-<MEMBER_ACCOUNT_ID>` | Định danh đồng bộ với tên S3 Lakehouse của nhóm |
| **Default region** | **`Asia Pacific (Sydney)` (`ap-southeast-2`)** | Cùng Region với S3 Lakehouse, Athena và DynamoDB để tránh phí truyền dữ liệu liên vùng và giảm độ trễ |
| **Authentication method** | `Password-based or Single-Sign On (Recommended)` | Kết nối trực tiếp IAM User sẵn có, không phát sinh phí AWS Managed Active Directory |
| **Encryption** | `Use AWS-managed key (Default)` | Dùng khóa mặc định miễn phí của AWS, tránh phát sinh phí $1/tháng của KMS Customer Managed Key |

---

## 4. Bước 3: Giới hạn quyền truy cập dịch vụ AWS bên trong QuickSight

Trong **Manage account → Security → Permissions → Access to AWS services**, chỉ bật đúng các dịch vụ mà tầng BI cần dùng:

* **Các dịch vụ ĐƯỢC BẬT:**
  1. **`IAM`** — xác thực vai trò truy cập tài nguyên.
  2. **`Amazon Athena`** — chạy truy vấn SQL trên các bảng External Tables (`silver/aqi_weather/` và `gold/city_daily_summary/`).
  3. **`Amazon S3`** — chỉ cấp quyền cho **duy nhất 1 bucket** Lakehouse (`urban-aqi-weather-lakehouse-<MEMBER_ACCOUNT_ID>`) và bật **`Write permission for Athena Workgroup`** để ghi kết quả vào `athena-results/`.
* **Các dịch vụ ĐÃ TẮT:** Bỏ tích toàn bộ dịch vụ không dùng (`Amazon Redshift`, `Amazon Redshift Serverless`, `Amazon RDS`, `Amazon SageMaker`, `Amazon OpenSearch Service`, `Amazon Timestream`, `AWS SecretsManager`, `AWS KMS`, `Amazon Bedrock`) để thu hẹp bề mặt rủi ro.

---

## 5. Bước 4: Phân quyền IAM cho Thành viên 4 & Quản lý vai trò người dùng

### 5.1. Gắn Inline Policy `TV4QuickSightAthenaPolicy` cho `tv4-quoc`

Trên **Member Account**, vào **IAM → Users → `tv4-quoc`**, gắn Inline Policy tên **`TV4QuickSightAthenaPolicy`** cho phép Thành viên 4 thao tác Dashboard, truy vấn Athena/Glue Catalog, đọc dữ liệu tầng `silver/*` và `gold/*`, ghi kết quả vào `athena-results/*`, đồng thời **chặn tường minh (`Deny`)** các thao tác thay đổi gói cước hoặc xóa subscription:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "QuickSightAuthorAccess",
      "Effect": "Allow",
      "Action": "quicksight:*",
      "Resource": "*"
    },
    {
      "Sid": "DenyQuickSightBillingAndSubscriptionChanges",
      "Effect": "Deny",
      "Action": [
        "quicksight:CreateAccountSubscription",
        "quicksight:DeleteAccountSubscription",
        "quicksight:UpdateAccountSettings",
        "quicksight:Subscribe",
        "quicksight:Unsubscribe"
      ],
      "Resource": "*"
    },
    {
      "Sid": "AthenaAndGlueCatalogAccess",
      "Effect": "Allow",
      "Action": [
        "athena:*",
        "glue:GetDatabase",
        "glue:GetDatabases",
        "glue:CreateDatabase",
        "glue:GetTable",
        "glue:GetTables",
        "glue:CreateTable",
        "glue:UpdateTable",
        "glue:DeleteTable",
        "glue:GetPartitions"
      ],
      "Resource": "*"
    },
    {
      "Sid": "LakehouseS3ForAthenaAndQuickSight",
      "Effect": "Allow",
      "Action": [
        "s3:ListBucket",
        "s3:GetBucketLocation"
      ],
      "Resource": "arn:aws:s3:::urban-aqi-weather-lakehouse-<MEMBER_ACCOUNT_ID>"
    },
    {
      "Sid": "ReadSilverGoldParquet",
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": [
        "arn:aws:s3:::urban-aqi-weather-lakehouse-<MEMBER_ACCOUNT_ID>/silver/*",
        "arn:aws:s3:::urban-aqi-weather-lakehouse-<MEMBER_ACCOUNT_ID>/gold/*"
      ]
    },
    {
      "Sid": "WriteAthenaQueryResults",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject",
        "s3:DeleteObject"
      ],
      "Resource": "arn:aws:s3:::urban-aqi-weather-lakehouse-<MEMBER_ACCOUNT_ID>/athena-results/*"
    }
  ]
}
```

![Inline Policy TV4QuickSightAthenaPolicy đã gắn cho IAM User tv4-quoc](/images/5-Workshop/5.4-Api-Web/quicksight-tv4-iam-policy.png)

### 5.2. Kiểm soát danh sách người dùng (`Manage users`)

Để không phát sinh chi phí gói **Pro** (`Admin Pro` / `Author Pro`), tài khoản QuickSight chỉ giữ **tối đa 2 người dùng thường**:
1. Tài khoản quản trị (`AccountFullAccessRole/...`): hạ từ `Admin Pro` xuống **`Admin`** thường.
2. Thành viên 4 (`tv4-quoc`): gán vai trò **`Author`** thường, đủ quyền tạo Dataset từ Athena và dựng Dashboard BI mà không tạo thêm Reader hay Pro user nào.

![Danh sách Manage users chỉ gồm 2 tài khoản thường không dùng Pro](/images/5-Workshop/5.4-Api-Web/quicksight-manage-users.png)

---

## 6. Bước 5: Kiểm soát chi phí (FinOps) & Kế hoạch Unsubscribe cuối kỳ

Để bảo đảm tài khoản BI mới không tự động kích hoạt các tính năng tính phí theo dung lượng hoặc AI, em đã rà soát và khóa 5 lớp kiểm soát FinOps:

1. **`Manage subscriptions`:** Xác nhận **`Pixel-Perfect Reports`** ở trạng thái **`Inactive`** (tránh gói báo cáo $500/tháng).
2. **`SPICE capacity`:** Duy trì hoàn toàn trong **`10 GB Free bundled capacity`** đi kèm sẵn (dữ liệu Lakehouse thực tế chỉ dùng `180.88 MB`), quản lý chặt tùy chọn **`Auto-purchase`**, và sử dụng chế độ **`Import to SPICE`** thay vì Direct Query để thao tác lọc trên Dashboard không tốn thêm lượt quét S3/Athena.
3. **`Index capacity`:** Chuyển về chế độ thủ công (`Manual`) / giới hạn mức thấp nhất **`0.25 GB`** (mức dùng thực tế `0 GB`).
4. **`Amazon Q permissions`:** Tắt toàn bộ 3 tùy chọn (**`Personalized responses`**, **`Dashboard & visual indexing`**, **`Dashboard Q&A`**) và không tạo Q Topic nào.
5. **Theo dõi hóa đơn & Kế hoạch Clean-up cuối tháng 12:** Giám sát thường xuyên tại **Billing and Cost Management → Bills** và **AWS Budgets** trên Management Account. Sau khi nhóm hoàn tất nghiệm thu vào cuối tháng 12 (trước khi hết hạn 30-day Free Trial), quản trị tài khoản sẽ tắt **Account termination protection** trong **QuickSight → Manage account → Account settings** và thực hiện **`Unsubscribe`** để đóng gói đăng ký an toàn.

![Dung lượng SPICE capacity sử dụng 180.88 MB trong hạn mức 10 GB miễn phí](/images/5-Workshop/5.4-Api-Web/quicksight-spice-capacity.png)
