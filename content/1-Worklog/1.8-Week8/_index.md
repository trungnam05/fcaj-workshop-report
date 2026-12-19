---
title: "Week 8 Worklog"
date: 2026-11-16
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Week 8 Objectives

- Study the architecture of the First Cloud Journey serverless chat application.
- Distinguish tools for application monitoring, cost analysis and database migration.

### Tasks for the Week

| Day | Task | Start date | Completion date | Reference |
| --- | --- | --- | --- | --- |
| Mon | Follow the diagram from page load and sign-in to conversation access. | 16 Nov 2026 | 16 Nov 2026 | [Serverless chat](https://000117.awsfcaj.com/) |
| Tue | Compare log entries, time-series metrics and request traces. | 17 Nov 2026 | 17 Nov 2026 | [CloudWatch & X-Ray](https://000085.awsfcaj.com/) |
| Wed | Study the analysis of cost and usage reports. | 18 Nov 2026 | 18 Nov 2026 | [Glue & Athena](https://000040.awsfcaj.com/) |
| Thu | Review the migration of a virtual machine to AWS. | 19 Nov 2026 | 19 Nov 2026 | [VM Import/Export](https://000014.awsfcaj.com/) |
| Fri | Compare schema conversion and data migration between database engines. | 20 Nov 2026 | 20 Nov 2026 | [AWS SCT & DMS](https://000043.awsfcaj.com/) |

*The daily dates are estimates based on the weekly study schedule.*

### Week 8 Results

- Mapped the components of the **Serverless Chat** workshop.
  - CloudFront serves the frontend from a private S3 bucket. Cognito manages users and sign-in.
  - API Gateway receives browser requests. Lambda handles them and accesses conversation data in DynamoDB.
- Distinguished three sources of information when investigating a failed request.
  - **CloudWatch Metrics** shows when a metric changed and by how much.
  - **CloudWatch Logs** records details of individual executions.
  - **AWS X-Ray** shows the stages of a request and the time spent in each.
- Learned how **AWS Glue** catalogues report data and **Amazon Athena** queries costs by service.
- Distinguished VM Import/Export from database migration. In the database example, SCT supports schema conversion and DMS moves records.
