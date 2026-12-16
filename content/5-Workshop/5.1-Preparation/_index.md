---
title : "Preparation & IAM Setup"
date : "2026-12-15"
weight : 1
chapter : false
pre : " <b> 5.1. </b> "
draft : false
---

Before provisioning AWS resources for the **Serverless Urban Air Quality (AQI) & Weather Data Lakehouse**, the team configures a shared **IAM User Group** and individual **IAM Users** for all four members so everyone can collaborate on the same AWS account without encountering `Access Denied` errors when creating IAM roles for Lambda, EventBridge, API Gateway, or CloudFront OAC.

---

#### Step 1: Sign in to the Shared AWS Account & Select Region

1. On the AWS account selection screen, click **Sign in** for the shared team account: **`Console Dot Dream` (`3699-0485-8402`)**.
2. In the top-right navigation bar (next to the account name), select the working Region: **Asia Pacific (Sydney) `ap-southeast-2`** to match the team's architecture diagram.

{{% notice note %}}
**IAM is a Global service:** IAM users, groups, and policies apply across all regions in the account. All regional resources in the architecture diagram (S3, Lambda, SQS, EventBridge, DynamoDB, API Gateway, Athena, QuickSight) are deployed in **Asia Pacific (Sydney) `ap-southeast-2`**, so ensure both the AWS Console and AWS CLI default region are set to **`ap-southeast-2`**.
{{% /notice %}}

---

#### Step 2: Create an IAM User Group for the Team

Create a shared user group upfront so all four team members have the permissions needed to provision services and create execution roles without hitting `Access Denied` errors.

1. Type **`IAM`** in the top AWS Console search bar and open the **IAM** service.
2. In the left navigation pane, choose **User groups** → click **Create group**.
3. Enter the **User group name**: **`FCAJ-Lakehouse-Team`**.
4. Scroll down to **Attach permissions policies**, search for, and select:
   - **`PowerUserAccess`**: grants full access to create and manage AWS services (S3, Lambda, SQS, SNS, DynamoDB, API Gateway, CloudFront, Athena, QuickSight, etc.).
   - **`IAMFullAccess`**: required so members and services (Lambda, EventBridge, Step Functions/Athena, Terraform) can create and attach IAM Execution Roles during deployment.
5. Click **Create group**.

---

#### Step 3: Create 4 IAM Users for the 4 Team Members

1. In the left navigation pane of **IAM**, choose **Users** → click **Create user**.
2. **User details:**
   - Enter the **User name** for the first member (create sequentially: `tv1-hai`, `tv2-bao`, `tv3-hoang`, `tv4-quoc`).
   - Check **Provide user access to the AWS Management Console**.
   - Under **Console password**, select **Custom password**, enter an initial password for the member, and **uncheck** **Users must create a new password at next sign-in** so each member can sign in and begin working immediately.
   - Click **Next**.
3. **Set permissions:**
   - Choose **Add user to group**, select **`FCAJ-Lakehouse-Team`** created in Step 2, and click **Next**.
4. **Review and create:**
   - Review the configuration and click **Create user**.
5. **Save sign-in credentials:**
   - On the final confirmation screen, note the **Console sign-in URL** (format: `https://<ACCOUNT_ID>.signin.aws.amazon.com/console`, e.g., `https://369904858402.signin.aws.amazon.com/console`).
   - Click **Download .csv file** or copy the sign-in URL together with the **User name** and **Password** to send privately to that team member.
6. Repeat **Step 3** three more times for the remaining team members (`tv2-bao`, `tv3-hoang`, `tv4-quoc`).

---

#### Step 4: Verification on the AWS IAM Console

Open **IAM → Users** and confirm that all four member accounts (`tv1-hai`, `tv2-bao`, `tv3-hoang`, `tv4-quoc`) appear in the user list with **`Groups = 1`** (assigned to `FCAJ-Lakehouse-Team`), alongside the initial `admin-setup` account.

![IAM Users Setup](/fcj-workshop-template/images/5-Workshop/5.1-Preparation/01-iam-users.jpg)

{{% notice warning %}}
**Security & Credential Hygiene:**
- Never commit downloaded `.csv` credential files or plaintext passwords to Git repositories; share credentials only through private channels.
- `PowerUserAccess` + `IAMFullAccess` are used here to streamline workshop collaboration. In production environments, always enable **MFA** for every IAM user and enforce **least-privilege** policies scoped to specific resources.
{{% /notice %}}

{{% notice tip %}}
**Next Step:** With team accounts and permissions ready, proceed to [5.2 Data Ingestion & Bronze Zone](../5.2-ingestion/) to collect historical datasets, provision the S3 Lakehouse bucket, and deploy the hourly pipeline with Terraform.
{{% /notice %}}
