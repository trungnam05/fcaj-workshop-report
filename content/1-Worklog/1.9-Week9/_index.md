---
title: "Week 9 Worklog"
date: 2026-11-23
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

**23 Nov – 27 Nov · Message data and the initial plans for OmniInbox**

### Week 9 objectives

Identify the data needed to count daily messages and classify their content.

### Weekly tasks

*Reading and review dates are approximate.*

| Day | Task | Start date | Completion date | Reference |
| --- | --- | --- | --- | --- |
| Mon | Study the distinction between raw files and data prepared for queries. | 23 Nov 2026 | 23 Nov 2026 | [Data lake](https://000035.awsfcaj.com/) |
| Tue | Review daily counts in Athena and how to display them in QuickSight. | 24 Nov 2026 | 24 Nov 2026 | [Athena](https://000106.awsfcaj.com/) |
| Wed | Revisit the EC2–RDS diagram and note where to find the MySQL endpoint and port. | 25 Nov 2026 | 25 Nov 2026 | [Amazon RDS](https://000005.awsfcaj.com/) |
| Thu | Read about preparing training data and evaluating a classifier. | 26 Nov 2026 | 26 Nov 2026 | [AI/ML](https://cloudjourney.awsfcaj.com/7-aimlservice/) |
| Fri | Compare FCJ learning tracks with my interest in monitoring and testing. | 27 Nov 2026 | 27 Nov 2026 | [FCJ Workforce](https://cloudjourney.awsfcaj.com/8-fcjworkforce/) |

### Week 9 results

Counting daily messages requires a timestamp and an identifier to eliminate duplicates. Classifying complaints also requires labelled examples to evaluate predictions. I studied the machine learning example in the guide.

The team began defining the scope and architecture of **OmniInbox** this week. I started looking into the project [around 5 December](../1.10-week10/), focusing on what happens when a customer sends a message that an agent cannot see.

<details>
<summary><strong>Related Cloud Journey workshops</strong></summary>

- **Data and analytics** · [Data lake](https://000035.awsfcaj.com/) · [S3 data lake](https://000070.awsfcaj.com/) · [Analytics](https://000072.awsfcaj.com/) · [QuickSight](https://000073.awsfcaj.com/) · [Data engineering](https://000105.awsfcaj.com/) · [Athena](https://000106.awsfcaj.com/) · [PostgreSQL I](https://000115.awsfcaj.com/) · [PostgreSQL II](https://000116.awsfcaj.com/)
- **Artificial intelligence and machine learning** · [SageMaker & Immersion Day](https://000200.awsfcaj.com/)
- **Programme** · [Learning tracks, projects and FAQ](https://cloudjourney.awsfcaj.com/8-fcjworkforce/)

</details>
