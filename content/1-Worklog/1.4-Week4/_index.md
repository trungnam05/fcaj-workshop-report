---
title: "Week 4 Worklog"
date: 2026-10-19
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Week 4 Objectives

- Explore how to distribute requests and adjust the number of EC2 instances as traffic changes.
- Get familiar with CloudWatch metrics and learn how to use Lambda to start and stop EC2 instances on a schedule.

### Tasks for the Week

| Day | Task | Planned start | Planned finish | Reference |
| --- | --- | --- | --- | --- |
| Mon | - Explore Elastic Load Balancing<br> + Listeners and target groups<br> + Health Check<br>- Trace how a request reaches an EC2 instance | 19 Oct 2026 | 19 Oct 2026 | [EC2 Auto Scaling](https://000006.awsfcaj.com/) |
| Tue | - Study EC2 Auto Scaling<br> + Auto Scaling Group<br> + Minimum, desired and maximum capacity<br> + Scaling policies for changing demand | 20 Oct 2026 | 20 Oct 2026 | [EC2 Auto Scaling](https://000006.awsfcaj.com/) |
| Wed | - Read an Amazon CloudWatch chart<br> + EC2 CPUUtilization metric<br> + Time range and metric period<br>- Locate a spike in CPU usage | 21 Oct 2026 | 21 Oct 2026 | [CloudWatch](https://000008.awsfcaj.com/) |
| Thu | - Explore CloudWatch Logs<br> + Log groups, log streams and log events<br>- Match the CPU spike to application logs | 22 Oct 2026 | 22 Oct 2026 | [CloudWatch](https://000008.awsfcaj.com/) |
| Fri | - Review scheduled EC2 operation<br> + Operating hours in the lab<br> + How Lambda starts and stops instances | 23 Oct 2026 | 23 Oct 2026 | [AWS Lambda](https://000022.awsfcaj.com/) |

### Week 4 Results

- Distinguished two functions in the **EC2 Auto Scaling** workshop architecture.
  - **Elastic Load Balancing** distributes requests to healthy targets.
  - An **Auto Scaling group** adjusts instance count within configured limits according to its scaling policy.
- Identified how to investigate an increase in CPU usage in **CloudWatch**.
  - Use CPUUtilization to locate the period of increased load.
  - Check application logs for failed requests during that period.
- Explained how **Lambda** starts instances before use and stops them after hours in the EC2 cost optimisation example.
