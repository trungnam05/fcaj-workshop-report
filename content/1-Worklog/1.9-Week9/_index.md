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

<table class="study-week">
<thead><tr><th scope="col">Day</th><th scope="col">Task</th><th scope="col">From</th><th scope="col">To</th><th scope="col">Reference</th></tr></thead>
<tbody>
<tr><td rowspan="5">Mon–Fri</td><td>Review how S3 stores raw and processed data.</td><td rowspan="5">23 Nov 2026</td><td rowspan="5">27 Nov 2026</td><td><a href="https://000035.awsfcaj.com/">Data Lake on AWS</a></td></tr>
<tr><td>Review SQL queries over data stored in S3.</td><td><a href="https://000106.awsfcaj.com/">Amazon Athena</a></td></tr>
<tr><td>Study how a sample dataset becomes a chart and a dashboard.</td><td><a href="https://000073.awsfcaj.com/">Amazon QuickSight</a></td></tr>
<tr><td>Read the introduction to Amazon SageMaker in the machine learning track.</td><td><a href="https://cloudjourney.awsfcaj.com/7-aimlservice/">AI/ML on AWS</a></td></tr>
<tr><td>Review learning tracks related to application operations and testing.</td><td><a href="https://cloudjourney.awsfcaj.com/8-fcjworkforce/">FCJ Workforce</a></td></tr>
</tbody>
</table>

### Week 9 Results

- Identified the role of each service in the analytics workflow.
  - **Amazon S3** holds raw and processed data in a data lake.
  - **Amazon Athena** runs SQL queries against data in S3.
  - **Amazon QuickSight** uses datasets to build charts and dashboards.
- Distinguished two questions about message data.
  - Counting daily messages requires receipt times and message identifiers to avoid duplicates.
  - Supervised complaint classification requires labelled examples and data for evaluation.
- **Team progress** – The team began defining the scope and architecture of **OmniInbox**, a shared inbox for multiple channels. My involvement began in [week 10](../1.10-week10/).
