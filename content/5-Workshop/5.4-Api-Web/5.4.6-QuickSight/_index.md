---
title: "QuickSight Multi-Account Setup & FinOps"
date: 2026-12-15
weight: 6
chapter: false
pre: " <b> 5.4.6. </b> "
---

## 1. Multi-Account Context & Root Cause of `quicksight:subscribe` Denial

All Lakehouse infrastructure (S3 buckets, Ingestion/ETL Lambdas, SQS, DynamoDB `aqi_city`, API Gateway, and Amazon Athena) is deployed inside our team's **Member Account** (`ap-southeast-2`, Sydney) managed under an **AWS Organizations Management Account**.

When activating **Amazon QuickSight (AWS Quick)** so **Member 4 (`tv4-quoc`)** could connect to Amazon Athena and build BI dashboards over the `silver/` and `gold/` Parquet layers, the subscription step hit an explicit **Service Control Policy (SCP)** denial:

> `... is not authorized to perform: quicksight:subscribe on resource: arn:aws:quicksight:us-east-1:<MEMBER_ACCOUNT_ID>:* with an explicit deny in a service control policy ...`

### Root Cause Analysis
1. Even though our data resources live in **`ap-southeast-2`**, AWS QuickSight account subscription (`quicksight:subscribe`) routes through the central control plane in **`us-east-1`**.
2. The Management Account enforces a region-restriction SCP (`AdvancedModeRegionRestrictionSecurityControlPolicy`) blocking actions outside `ap-southeast-2`. Under its `UsEast1Partitional` `NotAction` allowlist, only `quicksight:DescribeAccountSubscription` was permitted, blocking `quicksight:subscribe`.
3. Moving QuickSight to the Management Account was intentionally avoided because the Management Account is reserved for billing/organization governance and is separate from the S3 Lakehouse, Glue Data Catalog, Athena, and Member 4's IAM User in the Member Account.

---

## 2. Step 1: Minimal SCP Adjustment on the Management Account

To preserve region restrictions and all budget guardrails (`BudgetsSpendLimitDenyBedrockUsage`, `BudgetsSpendLimitDenyLambdaUsage`, `BudgetsSpendLimitDenyNewWorkloads`, `BudgetsSpendLimitDenySageMakerUsage`), only a single line in the Management Account's SCP was updated:

1. Sign in to the **Management Account** → open **AWS Organizations → Policies → Service control policies**.
2. Open **`AdvancedModeRegionRestrictionSecurityControlPolicy`**.
3. Inside `"Sid": "UsEast1Partitional"` (`"Effect": "Deny"`, `"aws:RequestedRegion": "us-east-1"`), update the `"NotAction"` list:
   * **Before:** `"quicksight:DescribeAccountSubscription",`
   * **After:** `"quicksight:*",`
4. Save changes so QuickSight subscription management works via `us-east-1` without relaxing region locks on compute or storage services.

![AWS Organizations SCP Policy with quicksight:* Allowed in UsEast1Partitional](/images/5-Workshop/5.4-Api-Web/quicksight-scp-policy.png)

---

## 3. Step 2: Activate Amazon QuickSight (AWS Quick) in `ap-southeast-2`

Once the SCP change took effect, QuickSight was activated once on the **Member Account** with cost-optimal settings:

| Configuration Item | Selected Value | Technical & Cost Rationale |
| --- | --- | --- |
| **Account name** | `urban-aqi-lakehouse-<MEMBER_ACCOUNT_ID>` | Matches the team's S3 Lakehouse naming convention |
| **Default region** | **`Asia Pacific (Sydney)` (`ap-southeast-2`)** | Co-located with S3 Lakehouse, Athena, and DynamoDB to minimize latency and avoid cross-region data transfer fees |
| **Authentication method** | `Password-based or Single-Sign On (Recommended)` | Integrates directly with existing IAM Users without AWS Managed Active Directory costs |
| **Encryption** | `Use AWS-managed key (Default)` | Uses the free AWS-managed key instead of a KMS Customer Managed Key ($1/month) |

---

## 4. Step 3: Restrict QuickSight Access to AWS Services (Least Privilege)

In **Manage account → Security → Permissions → Access to AWS services**, only services required by the Lakehouse BI layer were enabled:

* **Enabled:**
  1. **`IAM`** — role authentication for resource access.
  2. **`Amazon Athena`** — executing SQL queries over `silver/aqi_weather/` and `gold/city_daily_summary/`.
  3. **`Amazon S3`** — scoped strictly to our single Lakehouse bucket (`urban-aqi-weather-lakehouse-<MEMBER_ACCOUNT_ID>`) with **`Write permission for Athena Workgroup`** enabled (for `athena-results/`).
* **Disabled:** All unused integrations (`Amazon Redshift`, `Amazon Redshift Serverless`, `Amazon RDS`, `Amazon SageMaker`, `Amazon OpenSearch Service`, `Amazon Timestream`, `AWS SecretsManager`, `AWS KMS`, `Amazon Bedrock`) remain unchecked.

---

## 5. Step 4: Member 4 IAM Policy & User Role Governance

### 5.1. Attach Inline Policy `TV4QuickSightAthenaPolicy` to `tv4-quoc`

On the **Member Account** under **IAM → Users → `tv4-quoc`**, attach inline policy **`TV4QuickSightAthenaPolicy`** granting authoring, Athena/Glue Catalog queries, read-only access to `silver/*` and `gold/*`, write access to `athena-results/*`, and an explicit **`Deny`** on account-level billing or subscription changes:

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

![IAM Inline Policy TV4QuickSightAthenaPolicy for tv4-quoc](/images/5-Workshop/5.4-Api-Web/quicksight-tv4-iam-policy.png)

### 5.2. Control Seats & Roles in `Manage users`

To avoid Pro subscription charges (`Admin Pro` / `Author Pro`), the QuickSight account is restricted to **at most 2 standard users**:
1. Account administrator (`AccountFullAccessRole/...`): downgraded from `Admin Pro` to standard **`Admin`**.
2. Member 4 (`tv4-quoc`): assigned standard **`Author`**, sufficient to build Athena datasets and publish the 4 BI dashboard charts without adding Reader or Pro seats.

![QuickSight Manage Users Showing 2 Standard Non-Pro Accounts](/images/5-Workshop/5.4-Api-Web/quicksight-manage-users.png)

---

## 6. Step 5: FinOps Cost Controls & Scheduled Unsubscribe Clean-up

To prevent unintended BI capacity or AI add-on charges during the Free Trial, five FinOps guardrails were configured:

1. **`Manage subscriptions`:** Confirmed **`Pixel-Perfect Reports`** remains **`Inactive`** (avoids the $500/month add-on tier).
2. **`SPICE capacity`:** Stayed within the **`10 GB Free bundled capacity`** (only `180.88 MB` used for the Lakehouse dataset) and verified **`Auto-purchase`** control, while importing Athena datasets via **`Import to SPICE`** instead of Direct Query so interactive dashboard filtering does not trigger repeated S3/Athena scans.
3. **`Index capacity`:** Switched to manual / capped at the minimum **`0.25 GB`** limit (`0 GB` actual usage).
4. **`Amazon Q permissions`:** Disabled all 3 toggles (**`Personalized responses`**, **`Dashboard & visual indexing`**, and **`Dashboard Q&A`**) and created zero Q Topics.
5. **Billing Monitoring & End-of-Internship Clean-up Plan:** Monitored **Billing and Cost Management → Bills** and **AWS Budgets** on the Management Account. Once final grading and demo recordings wrap up at the end of December (before the 30-day Free Trial expires), the account admin turns off **Account termination protection** under **QuickSight → Manage account → Account settings** and runs **`Unsubscribe`** to terminate the BI subscription cleanly.

![QuickSight SPICE Capacity Usage Within 10 GB Free Bundled Limit](/images/5-Workshop/5.4-Api-Web/quicksight-spice-capacity.png)
