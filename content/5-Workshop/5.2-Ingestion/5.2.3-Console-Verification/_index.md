---
title : "Read-Only Verification on AWS Console"
date : "2026-12-07"
weight : 3
chapter : false
pre : " <b> 5.2.3 </b> "
draft : false
---

After deploying with Terraform and running the Smoke Test, verify the live state of every component in the AWS Management Console under the **Asia Pacific (Sydney) ap-southeast-2** region.

{{% notice warning %}}
**Read-Only Inspection:** All resources in this section are managed by Terraform (`00-infrastructure/`). **Do NOT edit, delete, or modify settings manually in the AWS Console**, as doing so introduces **Terraform State Drift**.
{{% /notice %}}

---

#### 1. Amazon EventBridge Scheduler

1. Open **Amazon EventBridge → Schedules** (ensure region is **ap-southeast-2**).
2. Inspect **urban-aqi-hourly-ingestion** (in the default schedule group) and confirm:
   - **State:** Enabled
   - **Schedule expression:** `rate(1 hour)`
   - **Flexible time window:** OFF
   - **Target:** urban-aqi-ingestion-lambda (using role urban-aqi-eventbridge-scheduler-role).

![EventBridge Scheduler](/fcj-workshop-tempplate/images/5-Workshop/5.2-Ingestion/04-eventbridge-scheduler.png)

---

#### 2. AWS Lambda Configuration & CloudWatch Logs

1. Open **AWS Lambda → Functions → urban-aqi-ingestion-lambda**.
2. Review the **Configuration** tab:
   - **Runtime:** Python 3.12
   - **Timeout:** 30 sec | **Memory:** 128 MB
   - **Environment variables:** SSM_API_KEY_PARAM (`/urban-aqi/aqicn-api-key`) and SQS_QUEUE_URL
   - **Execution role:** urban-aqi-ingestion-lambda-role | **VPC:** None.

![Lambda Configuration](/fcj-workshop-tempplate/images/5-Workshop/5.2-Ingestion/05-lambda-config.png)

3. Open **Monitor → View CloudWatch logs** (log group `/aws/lambda/urban-aqi-ingestion-lambda`) and confirm the latest invocation logged:
   Ingestion summary: {"success": ["hanoi", "hochiminh", "danang", "haiphong", "cantho"], "failed": []}.

![Lambda CloudWatch Logs](/fcj-workshop-tempplate/images/5-Workshop/5.2-Ingestion/06-lambda-logs.png)

---

#### 3. Amazon SQS Queues & Sample JSON Message

1. Open **Amazon SQS → Queues** and verify both queues:
   - **urban-aqi-ingestion-queue:** Shows available messages, `Visibility timeout = 180 seconds`, and **Dead-letter queue** pointing to urban-aqi-ingestion-dlq with `Maximum receives = 3`.
   - **urban-aqi-ingestion-dlq:** Shows **0** messages.

![SQS Queues](/fcj-workshop-tempplate/images/5-Workshop/5.2-Ingestion/07-sqs-queues.png)

2. Select urban-aqi-ingestion-queue → click **Send and receive messages → Poll for messages**, and open a message to inspect the JSON payload (city, partition, aqi_data, weather_data, source).

{{% notice warning %}}
**Do NOT click Delete after Polling:** Inspect the message body and close the dialog without deleting it so the queued messages remain available for the downstream Silver ETL consumer (Member 2).
{{% /notice %}}

![SQS Sample Message](/fcj-workshop-tempplate/images/5-Workshop/5.2-Ingestion/08-sqs-sample-message.png)

---

#### 4. Amazon CloudWatch Alarm

1. Open **Amazon CloudWatch → Alarms → All alarms**.
2. Inspect **urban-aqi-ingestion-dlq-alarm** and confirm its state is **OK** (threshold `ApproximateNumberOfMessagesVisible >= 1` for 1 datapoint within 5 minutes, missing data treated as notBreaching).

![CloudWatch Alarm](/fcj-workshop-tempplate/images/5-Workshop/5.2-Ingestion/09-cloudwatch-alarm.png)

---

{{% notice tip %}}
**Stage 1 Complete (Ingestion & Bronze):** You have successfully synced **9,858 historical objects** to S3 `bronze/` and deployed the hourly SQS ingestion pipeline. The s3_bronze_uri, sqs_queue_url, and **5 Silver cleaning rules** from Section 5.2.1 are now ready for **Stage 2: Silver/Gold ETL**.
{{% /notice %}}
