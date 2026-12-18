---
title: "Week 11 Worklog"
date: 2026-12-14
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Week 11 Objectives:

- Complete data processing and quality validation for the Urban AQI & Weather Data Lakehouse project.
- Check connections between the Ingestion, ETL, and API/Web components.
- Practice checking errors, data, and alerts on AWS.
- Update the workshop instructions, technical blogs, and event reports.

### Tasks for This Week:

| Day | Task | Start Date | Completion Date | Reference Materials |
| --- | --- | --- | --- | --- |
| Monday | Review the ETL source code and input message structure. Discuss field names, time formats, and S3 storage paths with team members. | 14/12/2026 | 14/12/2026 | Project source code and team discussions |
| Tuesday | Run the scripts to clean OpenAQ data, join weather data, and calculate historical AQI. Read the quality reports and check the output Parquet files. | 15/12/2026 | 15/12/2026 | Scripts in `02-etl-dq/src` and data processing reports |
| Wednesday | Check the Terraform configuration and SQS–Lambda worker connection. Send valid messages and messages with invalid timestamps to check S3 data, DynamoDB records, and SNS alerts. | 16/12/2026 | 16/12/2026 | Terraform, AWS Console, and test data |
| Thursday | Check Lambda logs in CloudWatch and compare them with processing results. Review how IAM Roles and STS provide temporary credentials, and add content to the technical blog. | 17/12/2026 | 17/12/2026 | CloudWatch Logs, worker source code, and AWS IAM documentation |
| Friday | Review the processing workflow with the team. Add screenshots and instructions to the workshop, fix image paths, update the three event reports, and review the English content. | 18/12/2026 | 18/12/2026 | Workshop website, report source files, and event reports |

### Week 11 Achievements:

- Ran the three historical data processing steps and checked the output files.
- Checked the SQS → Lambda workflow, data stored in S3, and records in DynamoDB.
- Tested an invalid timestamp and checked the error report and SNS email alert.
- Learned how to compare logs with output data when checking a processing run.
- Added ETL/DQ instructions and fixed several image display issues on the website.
- Updated information about the three events and continued improving the technical blogs.