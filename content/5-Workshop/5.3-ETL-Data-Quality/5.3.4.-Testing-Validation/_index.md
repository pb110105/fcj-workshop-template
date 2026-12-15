---
title: "Testing and Result Verification"
date: 2026-12-15
weight: 4
chapter: false
pre: " <b> 5.3.4. </b> "
---

In this section, you will test the ETL workflow with valid and invalid data, then verify the results in Amazon S3, DynamoDB, CloudWatch, and notifications through Amazon SNS.

#### 1. Prepare Test Data

Prepare two JSON messages following the Lambda worker's input structure:

- **Valid message:** Use sample data from the Ingestion component that meets the rules in `validation.py`.
- **Invalid message:** Copy the valid message and change `aqi_data.aqi_time` to `invalid-time`. Keep all other fields unchanged to test the time validation separately.

{{% notice note %}}
Use test data agreed upon by the team because valid messages may update data in DynamoDB. Do not include API keys or login credentials in messages.
{{% /notice %}}

#### 2. Send a Valid Message

At the project root directory, validate the sample message:

```powershell
.\02-etl-dq\.venv\Scripts\python.exe .\02-etl-dq\src\validation.py --file .\02-etl-dq\sample_message.json
```

The result should display `PASS` with an empty `errors` list.

Copy the JSON content to the clipboard:

```powershell
Get-Content .\02-etl-dq\sample_message.json -Raw | Set-Clipboard
```

![Get the valid message](/fcj-workshop-template/images/5-Workshop/5.3-ETL-Data-Quality/take-valid-message.png)

Return to the SQS Console, paste the content into **Message body** using `Ctrl + V`, keep **Delivery delay = 0 Seconds**, leave **Message group ID** blank, and select **Send message**.

Open the Amazon SQS Console in the `ap-southeast-2` region:

1. Select the `urban-aqi-ingestion-queue` queue.
2. Select **Send and receive messages**.
3. In **Message body**, paste the valid JSON message obtained above.
4. Select **Send message**.
5. Select **View sent message details** and record the **Message ID** and the time sent to compare with the results.

The Lambda worker will receive the message through the configured trigger.

![Send a valid message to SQS](/fcj-workshop-template/images/5-Workshop/5.3-ETL-Data-Quality/send-valid-message.png)

#### 3. Verify Results in Amazon S3

Open the Amazon S3 Console and select the project bucket.

Check the following locations:

- `bronze/worker_messages/`: Stored input messages.
- `reports/data_quality/`: Data quality validation reports.
- `silver/aqi_weather/`: Output Parquet data at the path configured in the worker.

Open the report corresponding to the message you just sent to check the validation results. Compare modification times and identifiers in the logs or reports to avoid confusing the results with previous runs.

![Stored input messages](/fcj-workshop-template/images/5-Workshop/5.3-ETL-Data-Quality/s3-bronze.png)

![Data quality validation results](/fcj-workshop-template/images/5-Workshop/5.3-ETL-Data-Quality/s3-data-quality.png)

![Output data results](/fcj-workshop-template/images/5-Workshop/5.3-ETL-Data-Quality/s3-silver.png)

#### 4. Verify Data in DynamoDB

Open the Amazon DynamoDB Console:

1. Select **Tables**.
2. Select the `aqi_city` table.
3. Select **Explore table items**.
4. Find the data for the city in the test message.
5. Check the `CURRENT` and `HISTORY_24H` records and compare their timestamps and values with the submitted data.

You can also view the data using PowerShell:

```powershell
aws dynamodb scan --table-name aqi_city --consistent-read --profile urban-aqi --region ap-southeast-2 --no-cli-pager
```

{{% notice note %}}
If the worker has rules for skipping old or duplicate data, resending a message may not change the current record. Check the logs and source code rules when verifying the results.
{{% /notice %}}

![Processed data in DynamoDB](/fcj-workshop-template/images/5-Workshop/5.3-ETL-Data-Quality/dynamodb-results.png)

#### 5. Test Invalid Data and SNS Alerts

Return to the **Send and receive messages** page for the `urban-aqi-ingestion-queue` queue.

1. Paste the invalid message prepared in step 1.
2. Verify that `aqi_data.aqi_time` is set to `invalid-time`.
3. Select **Send message**.
4. Open the new report under `reports/data_quality/` in S3.
5. Verify that the report records the time validation error.
6. Check the mailbox subscribed to SNS alerts.

The notification should include error details and the paths to the original message and data quality report to support investigation.

{{% notice note %}}
The email address must be subscribed to the `urban-aqi-data-quality-alerts` topic, and the subscription must be confirmed. If no notification arrives, check the subscription status and the Spam folder.
{{% /notice %}}

![Report detecting invalid data](/fcj-workshop-template/images/5-Workshop/5.3-ETL-Data-Quality/invalid-data-report.png)

![SNS data quality alert email](/fcj-workshop-template/images/5-Workshop/5.3-ETL-Data-Quality/sns-quality-alert.png)

#### 6. Compare Logs and Test Results

View the Lambda worker logs:

```powershell
aws logs tail /aws/lambda/urban-aqi-etl-worker --since 30m --format short --profile urban-aqi --region ap-southeast-2 --no-cli-pager
```

Compare the logs, data quality reports, and output data for each message.

| Test Case | Results to Verify |
| --- | --- |
| Valid message | A data quality report, Parquet data in S3, and DynamoDB updates according to the worker's rules |
| Message with an invalid timestamp | The report records an error at `aqi_data.aqi_time`, and invalid data is excluded from valid outputs |
| Data quality alert | The SNS email contains error details and related paths |

![Lambda logs](/fcj-workshop-template/images/5-Workshop/5.3-ETL-Data-Quality/log-lambda.png)

{{% notice note %}}
The `Processed message` log entry indicates that the worker handled the message according to the source code. Check the data quality report and output data to determine whether the message was valid or rejected.
{{% /notice %}}