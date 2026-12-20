---
title: "Week 9 Worklog"
date: 2026-11-23
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Week 9 Objectives

- Get familiar with storing data in S3, querying it with Athena and visualising it in QuickSight.
- Understand how to count distinct message IDs when an event is delivered more than once.

### Tasks for the Week

| Day | Task | Planned start | Planned finish | Reference |
| --- | --- | --- | --- | --- |
| Mon | - Study data organisation on S3<br> + Raw and processed data<br> + Group data by query needs | 23 Nov 2026 | 23 Nov 2026 | [Data Lake on AWS](https://000035.awsfcaj.com/) |
| Tue | - Explore Amazon Athena<br> + Source data in S3<br> + SQL filters and aggregations | 24 Nov 2026 | 24 Nov 2026 | [Amazon Athena](https://000106.awsfcaj.com/) |
| Wed | - Review an AWS cost analysis example<br> + AWS Glue Data Catalog<br> + Query cost by service in Athena | 25 Nov 2026 | 25 Nov 2026 | [Glue & Athena](https://000040.awsfcaj.com/) |
| Thu | - Explore Amazon QuickSight<br> + Datasets and charts<br> + Add charts to a dashboard | 26 Nov 2026 | 26 Nov 2026 | [Amazon QuickSight](https://000073.awsfcaj.com/) |
| Fri | - Apply aggregation concepts to message data<br> + Group messages by receipt date<br> + Use message IDs to avoid double counting | 27 Nov 2026 | 27 Nov 2026 | [Amazon Athena](https://000106.awsfcaj.com/) |

### Week 9 Results

- Identified the role of each service in the analytics workflow.
  - **Amazon S3** holds raw and processed data in a data lake.
  - **Amazon Athena** runs SQL queries against data in S3.
  - **Amazon QuickSight** uses datasets to build charts and dashboards.
- Counting distinct message IDs within a conversation prevents duplicate deliveries from inflating the message count.
