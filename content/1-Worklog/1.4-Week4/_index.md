---
title: "Week 4 Worklog"
date: 2026-10-19
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Week 4 Objectives

- Understand how to distribute requests and adjust EC2 capacity as traffic changes.
- Interpret CloudWatch metrics and study scheduled EC2 operations with Lambda.

### Tasks for the Week

| Day | Task | Start date | Completion date | Reference |
| --- | --- | --- | --- | --- |
| Mon | Study how Elastic Load Balancing distributes requests to EC2 instances. | 19 Oct 2026 | 19 Oct 2026 | [EC2 Auto Scaling](https://000006.awsfcaj.com/) |
| Tue | Review how an Auto Scaling group adjusts capacity to demand. | 20 Oct 2026 | 20 Oct 2026 | [EC2 Auto Scaling](https://000006.awsfcaj.com/) |
| Wed | Read the CPUUtilization chart in CloudWatch. | 21 Oct 2026 | 21 Oct 2026 | [CloudWatch](https://000008.awsfcaj.com/) |
| Thu | Compare CPU metrics with application logs over the same interval. | 22 Oct 2026 | 22 Oct 2026 | [CloudWatch](https://000008.awsfcaj.com/) |
| Fri | Study scheduled start and stop operations for instances used during specific hours. | 23 Oct 2026 | 23 Oct 2026 | [AWS Lambda](https://000022.awsfcaj.com/) |

*The daily dates are estimates based on the weekly study schedule.*

### Week 4 Results

- Distinguished two functions in the **EC2 Auto Scaling** workshop architecture.
  - **Elastic Load Balancing** distributes requests to healthy targets.
  - An **Auto Scaling group** adjusts instance count within configured limits according to its scaling policy.
- Identified how to investigate an increase in CPU usage in **CloudWatch**.
  - Use CPUUtilization to locate the period of increased load.
  - Check application logs for failed requests during that period.
- Explained how **Lambda** starts instances before use and stops them after hours in the EC2 cost optimisation example.
