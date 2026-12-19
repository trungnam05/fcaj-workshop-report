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

<table class="study-week">
<thead><tr><th scope="col">Day</th><th scope="col">Task</th><th scope="col">From</th><th scope="col">To</th><th scope="col">Reference</th></tr></thead>
<tbody>
<tr><td rowspan="5">Mon–Fri</td><td>Follow the diagram from page load and sign-in to conversation access.</td><td rowspan="5">16 Nov 2026</td><td rowspan="5">20 Nov 2026</td><td><a href="https://000117.awsfcaj.com/">Serverless chat</a></td></tr>
<tr><td>Compare log entries, time-series metrics and request traces.</td><td><a href="https://000085.awsfcaj.com/">CloudWatch &amp; X-Ray</a></td></tr>
<tr><td>Study the analysis of cost and usage reports.</td><td><a href="https://000040.awsfcaj.com/">Glue &amp; Athena</a></td></tr>
<tr><td>Review the migration of a virtual machine to AWS.</td><td><a href="https://000014.awsfcaj.com/">VM Import/Export</a></td></tr>
<tr><td>Compare schema conversion and data migration between database engines.</td><td><a href="https://000043.awsfcaj.com/">AWS SCT &amp; DMS</a></td></tr>
</tbody>
</table>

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
