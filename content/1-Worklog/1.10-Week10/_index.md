---
title: "Week 10 Worklog"
date: 2026-12-07
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 Objectives:

- Review the electricity data pipeline and identify the remaining implementation tasks.
- Review the proposed AWS architecture and deployment plan.
- Prepare a testing checklist for the cloud version.
- Update the project documentation and workshop outline.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | -Review the data collection, quality validation, and analysis steps.<br> -Summarize local test results and remaining tasks. | 07/12/2026 | 07/12/2026 | https://www.eia.gov/opendata/documentation.php |
| 3 | -Review the roles of Amazon S3, AWS Lambda, and AWS SAM in the proposed AWS pipeline deployment. | 08/12/2026 | 08/12/2026 | https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html <br> https://docs.aws.amazon.com/lambda/latest/dg/welcome.html <br> https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/what-is-sam.html |
| 4 | -Review the approach for storing the EIA API key, scheduling automated execution, and recording execution logs. | 09/12/2026 | 09/12/2026 | https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html <br> https://docs.aws.amazon.com/scheduler/latest/UserGuide/what-is-scheduler.html <br> https://docs.aws.amazon.com/lambda/latest/dg/monitoring-cloudwatchlogs.html |
| 5 | -Prepare a testing checklist covering successful execution, missing data, duplicate records, API errors, and pipeline reruns. | 10/12/2026 | 10/12/2026 | https://www.eia.gov/opendata/documentation.php |
| 6 | -Review the proposal and workshop content.<br> -List the sections requiring implementation results, screenshots, and detailed instructions. | 11/12/2026 | 11/12/2026 | https://github.com/pb110105/fcj-workshop-template/tree/main/content/2-Proposal <br> https://github.com/pb110105/fcj-workshop-template/tree/main/content/5-Workshop |

### Week 10 Achievements:

- Consolidated the existing local pipeline results, including:
  - Collection of electricity data from EIA Open Data API.
  - Validation of required fields, duplicate records, and hourly completeness.
  - Comparison of actual demand with day-ahead forecasts.
  - Execution of the pipeline using a configuration file.

- Identified the remaining tasks for the AWS version:
  - Confirm AWS CLI access and required permissions.
  - Prepare the processing code for AWS Lambda.
  - Define and deploy cloud resources using AWS SAM.
  - Configure scheduled execution and monitoring.
  - Prepare data for querying with Amazon Athena.
