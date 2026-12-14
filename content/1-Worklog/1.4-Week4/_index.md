---
title: "Week 4 Worklog"
date: 2026-10-26
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Week 4 Objectives:

- Configure IAM, MFA, and AWS CLI access.
- Migrate the PowerShell pipeline to Python and test its results.
- Draft the AWS architecture diagram and explore additional AWS credits.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Review completed work, pipeline progress, and remaining tasks. | 26/10/2026 | 26/10/2026 | https://cloudjourney.awsstudygroup.com/ |
| 3 | - Create `fcaj-project-user`, enable MFA, and configure the `fcaj-project` CLI profile.<br>- Migrate the pipeline to Python.<br>- Test weekly and monthly datasets, duplicate records, missing records, and an empty API key. | 27/10/2026 | 27/10/2026 | https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sign-in.html <br> https://www.eia.gov/opendata/documentation.php |
| 4 | - Refine the AWS architecture and define the roles and connections of the main services. | 28/10/2026 | 28/10/2026 | https://aws.amazon.com/architecture/ |
| 5 | - Explore and complete eligible activities for additional AWS credits.<br>- Track activity progress in the AWS account. | 29/10/2026 | 29/10/2026 | https://aws.amazon.com/free/ |
| 6 | - Draft the architecture diagram using diagrams.net and AWS icons.<br>- Include data processing, storage, querying, security, scheduling, monitoring, and deployment components.<br>- Review labels, connections, and layout. | 30/10/2026 | 30/10/2026 | https://aws.amazon.com/architecture/icons/ <br> https://app.diagrams.net/ |

### Week 4 Achievements:

- Created the IAM user, enabled MFA, and verified the `fcaj-project` CLI profile in `ap-southeast-1` using temporary credentials.
- Developed `collect_data.py`, `check_data.py`, `analyze_data.py`, and `run_pipeline.py`, with shared JSON configuration and the `--config` argument.
- Ran the Python pipeline with one command and saved its outputs separately from the PowerShell version.
- Completed the following tests:

| Test Case | Result |
| --- | --- |
| Monthly dataset: 2,160 records | PASS, exit code `0` |
| Weekly dataset: 504 records | PASS, exit code `0` |
| Duplicate record | Detected, exit code `1` |
| Missing record | Detected, exit code `1` |
| Empty API key | Pipeline stopped, exit code `1` |
| Complete weekly pipeline | All steps succeeded, exit code `0` |

- Confirmed that Python analysis matched the PowerShell results:

| Data Range | Hours Compared | MAE (MWh) | WAPE |
| --- | ---: | ---: | ---: |
| 01–30/09/2026 | 720 | 2,580.79 | 8.53% |
| 01–07/09/2026 | 168 | 2,567.07 | 8.92% |

- Evaluated EIA-provided forecasts; no custom forecasting model was developed.
- Drafted the AWS architecture diagram and pushed `ARCHITECTURE.md` to GitHub.
- Completed credit-related activities; receipt of the full additional USD 100 remained unconfirmed.
- Completed local Python testing and AWS access setup; project processing and storage resources were not yet deployed to AWS.