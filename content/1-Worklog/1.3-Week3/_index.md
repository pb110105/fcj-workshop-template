---
title: "Week 3 Worklog"
date: 2026-10-19
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Week 3 Objectives:

- Explore hourly electricity data from EIA Open Data.
- Build and test a configurable PowerShell pipeline.
- Prepare an AWS architecture outline and cost estimate.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Explore hourly CISO electricity data and retrieve 25 Demand records.<br>- Create `check_data.ps1` to check required fields, duplicates, numeric values, and hourly completeness. | 19/10/2026 | 19/10/2026 | https://www.eia.gov/opendata/documentation.php |
| 3 | - Collect 2,160 records for September 2026, covering D, DF, and NG.<br>- Test duplicate and missing record detection.<br>- Add forecast error analysis and run the full pipeline with one command. | 20/10/2026 | 20/10/2026 | https://www.eia.gov/electricity/gridmonitor/ |
| 4 | - Study serverless data analytics and electricity data lake architectures.<br>- Outline an AWS deployment approach for the project. | 21/10/2026 | 21/10/2026 | https://aws.amazon.com/blogs/big-data/aws-serverless-data-analytics-pipeline-reference-architecture/ <br> https://aws.amazon.com/blogs/industries/aws-releases-smart-meter-data-analytics-platform/ |
| 5 | - Back up the scripts and move shared settings into JSON configuration files.<br>- Test monthly and weekly datasets without changing the code. | 22/10/2026 | 22/10/2026 | https://www.eia.gov/opendata/documentation.php |
| 6 | - Test `-ConfigPath` and missing configuration file handling.<br>- Push source code and README to GitHub.<br>- Install AWS CLI and SAM CLI.<br>- Prepare an AWS cost estimate for the Singapore region. | 23/10/2026 | 23/10/2026 | https://github.com/pb110105/electricity-data-pipeline <br> https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/what-is-sam.html <br> https://calculator.aws/#/estimate?id=b15d336bada5c522a1ed6521fac734952eeb4469 |

### Week 3 Achievements:

- Built four PowerShell scripts for data collection, quality validation, forecast error analysis, and pipeline execution.
- Collected hourly CISO data for actual demand (D), day-ahead demand forecasts (DF), and net generation (NG).
- Confirmed that validation detects duplicate and missing records and that the pipeline stops when a step fails.
- Added JSON configuration files and `-ConfigPath` to switch data ranges without modifying the code.
- Successfully tested two datasets:

| Data Range | Records | Hours Compared | Validation | MAE (MWh) | WAPE |
| --- | ---: | ---: | --- | ---: | ---: |
| 01–30/09/2026 | 2,160 | 720 | PASS | 2,580.79 | 8.53% |
| 01–07/09/2026 | 504 | 168 | PASS | 2,567.07 | 8.92% |

- Exported hourly comparisons and error summaries using EIA-provided forecasts; no custom forecasting model was developed.
- Published the source code on GitHub and installed AWS CLI and SAM CLI.
- Prepared an architecture outline and a Calculator estimate of approximately **USD 0.32/month**, based on the configured workload and applied Free Tier allowances.
- Completed the local pipeline; AWS deployment remained pending.