---
title: "Week 9 Worklog"
date: 2026-11-23
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Week 9 Objectives

- Study how AWS services store, query and visualise data.
- Distinguish statistical reporting from machine learning classification.

### Tasks for the Week

| Day | Task | Start date | Completion date | Reference |
| --- | --- | --- | --- | --- |
| Mon | Review how S3 stores raw and processed data. | 23 Nov 2026 | 23 Nov 2026 | [Data Lake on AWS](https://000035.awsfcaj.com/) |
| Tue | Review SQL queries over data stored in S3. | 24 Nov 2026 | 24 Nov 2026 | [Amazon Athena](https://000106.awsfcaj.com/) |
| Wed | Study how a sample dataset becomes a chart and a dashboard. | 25 Nov 2026 | 25 Nov 2026 | [Amazon QuickSight](https://000073.awsfcaj.com/) |
| Thu | Read the introduction to Amazon SageMaker in the machine learning track. | 26 Nov 2026 | 26 Nov 2026 | [AI/ML on AWS](https://cloudjourney.awsfcaj.com/7-aimlservice/) |
| Fri | Review learning tracks related to application operations and testing. | 27 Nov 2026 | 27 Nov 2026 | [FCJ Workforce](https://cloudjourney.awsfcaj.com/8-fcjworkforce/) |

*The daily dates are estimates based on the weekly study schedule.*

### Week 9 Results

- Identified the role of each service in the analytics workflow.
  - **Amazon S3** holds raw and processed data in a data lake.
  - **Amazon Athena** runs SQL queries against data in S3.
  - **Amazon QuickSight** uses datasets to build charts and dashboards.
- Distinguished two questions about message data.
  - Counting daily messages requires receipt times and message identifiers to avoid duplicates.
  - Supervised complaint classification requires labelled examples and data for evaluation.
- **Team progress** – The team began defining the scope and architecture of **OmniInbox**, a shared inbox for multiple channels. My involvement began in [week 10](../1.10-week10/).
