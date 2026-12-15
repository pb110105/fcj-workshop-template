---
title: "Hourly ETL Deployment"
date: 2026-12-15
weight: 3
chapter: false
pre: " <b> 5.3.3. </b> "
---

In this section, you will use Terraform to deploy the ETL component on AWS. The Lambda worker receives messages from Amazon SQS, validates data quality, stores results in Amazon S3, and updates DynamoDB. Invalid data is recorded for inspection, and alerts are sent through Amazon SNS.

#### 1. Prepare the Deployment Configuration

Open PowerShell at the project root directory and set the AWS profile and region:

```powershell
$env:AWS_PROFILE = "urban-aqi"
$env:AWS_REGION = "ap-southeast-2"
```

Verify your AWS identity:

```powershell
aws sts get-caller-identity --no-cli-pager
```

Check the Terraform configuration files:

```powershell
Get-ChildItem .\02-etl-dq\terraform
```

{{% notice note %}}
Replace the profile and region with your own settings. Check the configuration variables in the Terraform directory, especially the bucket name, SQS queue, DynamoDB table, and alert recipient information.

When deploying to the team's shared environment, use the team's correct backend configuration and Terraform state to manage existing resources.
{{% /notice %}}

![Check the Terraform configuration](/fcj-workshop-template/images/5-Workshop/5.3-ETL-Data-Quality/terraform-config.png)

#### 2. Initialize and Validate Terraform

Initialize Terraform to download providers and configure the backend according to the project configuration:

```powershell
terraform -chdir=02-etl-dq/terraform init
```

Validate the configuration:

```powershell
terraform -chdir=02-etl-dq/terraform validate
```

The validation result should display:

```text
Success! The configuration is valid.
```

![Initialize and validate Terraform](/fcj-workshop-template/images/5-Workshop/5.3-ETL-Data-Quality/terraform-init-validate.png)

#### 3. Review and Apply the Deployment Plan

Create a plan from the current configuration:

```powershell
terraform "-chdir=02-etl-dq/terraform" plan "-out=hourly-etl.tfplan"
```

Review the resources that will be created, updated, or deleted. Ensure that the changes match the intended ETL configuration before continuing.

Apply the plan you just created:

```powershell
terraform -chdir=02-etl-dq/terraform apply hourly-etl.tfplan
```

Once completed, Terraform displays `Apply complete!` along with the number of resources changed.

{{% notice note %}}
If the project uses a separate variable file, add `-var-file="your-file.tfvars"` to the `plan` command.

If the resources have already been deployed and the plan displays `No changes`, you can proceed to verification in the AWS Console.
{{% /notice %}}

![Terraform deployment results](/fcj-workshop-template/images/5-Workshop/5.3-ETL-Data-Quality/terraform-apply.png)

#### 4. Verify the SQS and Lambda Connection

Open the Amazon SQS Console in the `ap-southeast-2` region:

1. Select the `urban-aqi-ingestion-queue` queue.
2. Open the **Lambda triggers** tab.
3. Verify that the queue is linked to the `urban-aqi-etl-worker` function.
4. Ensure that the trigger status is **Enabled**.

![SQS linked to the Lambda worker](/fcj-workshop-template/images/5-Workshop/5.3-ETL-Data-Quality/sqs-lambda-trigger.png)

Next, open the AWS Lambda Console and select the `urban-aqi-etl-worker` function.

In **Function overview**, verify that Amazon SQS appears as a trigger source.

![Lambda ETL worker overview](/fcj-workshop-template/images/5-Workshop/5.3-ETL-Data-Quality/overview.png)

{{% notice note %}}
The Lambda worker is triggered when messages are available in SQS. The hourly processing frequency depends on the data collection and message delivery schedule in the Ingestion component; the SQS–Lambda connection does not create an hourly schedule itself.
{{% /notice %}}

#### 5. Check Execution Logs

After the Ingestion component sends messages, open Lambda:

1. Select the **Monitor** tab.
2. Select **View CloudWatch logs**.
3. Open the latest log stream to view the processing results.

You can also view logs using PowerShell:

```powershell
aws logs tail /aws/lambda/urban-aqi-etl-worker --since 1h --format short --profile urban-aqi --region ap-southeast-2 --no-cli-pager
```

Review the executions and any error details. Verification of data in S3, DynamoDB, and SNS alerts will be covered in section 5.3.4.

![Lambda worker execution logs](/fcj-workshop-template/images/5-Workshop/5.3-ETL-Data-Quality/hourly-etl-logs.png)