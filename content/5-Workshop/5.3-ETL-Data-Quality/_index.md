---
title: "Data Processing and Quality Validation"
date: 2026-12-15
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
---

#### Data Processing and Quality Validation

In this section, you will clean air quality data, join weather data, and calculate AQI for historical data. You will also use Terraform to deploy the hourly ETL workflow, where Lambda receives messages from SQS, validates the data, stores results in S3, and updates DynamoDB. Finally, you will test valid and invalid data and verify alerts delivered through SNS.

![Overview of the Lambda ETL worker receiving data from Amazon SQS](/fcj-workshop-template/images/5-Workshop/5.3-ETL-Data-Quality/overview.png)

#### Contents

- [Environment Setup](5.3.1-Environment-Setup/)
- [Historical Data Processing](5.3.2-Historical-Processing/)
- [Hourly ETL Deployment](5.3.3-Hourly-ETL/)
- [Testing and Result Verification](5.3.4-Testing-Validation/)