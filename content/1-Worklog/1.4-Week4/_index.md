---
title: "Week 4 Worklog"
date: 2026-10-19
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

**19 Oct – 23 Oct · Scaling an application and running tasks with Lambda**

### Week 4 objectives

Compare ways to handle more traffic and decide where a scheduled task could run.

### Weekly tasks

*Reading and review dates are approximate.*

| Day | Task | Start date | Completion date | Reference |
| --- | --- | --- | --- | --- |
| Mon | Review how an Auto Scaling group adjusts the number of instances as demand changes. | 19 Oct 2026 | 19 Oct 2026 | [Auto Scaling](https://000006.awsfcaj.com/) |
| Tue | Compare a CPU spike on a chart with application logs for the same period. | 20 Oct 2026 | 20 Oct 2026 | [CloudWatch](https://000008.awsfcaj.com/) |
| Wed | Study an example of Lambda starting and stopping EC2 instances on a schedule. | 21 Oct 2026 | 21 Oct 2026 | [Lambda](https://000022.awsfcaj.com/) |
| Thu | Review how a bucket holds static files and how applications access individual objects. | 22 Oct 2026 | 22 Oct 2026 | [S3](https://000057.awsfcaj.com/) |
| Fri | Trace how a Book Store function interacts with S3 and DynamoDB. | 23 Oct 2026 | 23 Oct 2026 | [Book Store](https://000078.awsfcaj.com/) |

### Week 4 results

For a busy website, I would first check how demand changes. A CPU graph narrows down the time window, and application logs help identify the request that failed.

The EC2 scheduling example showed me a task with a clear start and finish. I returned to that idea in [week 12](../1.12-week12/) when writing about scheduled reports.

<details>
<summary><strong>Related Cloud Journey workshops</strong></summary>

- **Operations** · [Lambda](https://000022.awsfcaj.com/) · [Grafana](https://000029.awsfcaj.com/) · [Kiro](https://000036.awsfcaj.com/) · [Resource Groups](https://000027.awsfcaj.com/) · [IAM tags](https://000028.awsfcaj.com/) · [Systems Manager](https://000031.awsfcaj.com/) · [Session Manager](https://000058.awsfcaj.com/)
- **Resource usage** · [EC2 sizing](https://000032.awsfcaj.com/) · [VPC Flow Logs](https://000074.awsfcaj.com/) · [Billing IAM](https://000075.awsfcaj.com/) · [Service Quotas](https://000063.awsfcaj.com/) · [Cost & Usage](https://000064.awsfcaj.com/) · [EBS snapshots](https://000088.awsfcaj.com/) · [AWS Backup](https://000089.awsfcaj.com/)

</details>
