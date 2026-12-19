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

<table class="study-week">
<thead><tr><th scope="col">Day</th><th scope="col">Task</th><th scope="col">From</th><th scope="col">To</th><th scope="col">Reference</th></tr></thead>
<tbody>
<tr><td rowspan="3">Mon–Fri</td><td>Review the application architecture with Elastic Load Balancing and an Auto Scaling group.</td><td rowspan="3">19 Oct 2026</td><td rowspan="3">23 Oct 2026</td><td><a href="https://000006.awsfcaj.com/">EC2 Auto Scaling</a></td></tr>
<tr><td>Compare CPU metrics with application logs over the same interval.</td><td><a href="https://000008.awsfcaj.com/">CloudWatch</a></td></tr>
<tr><td>Study scheduled start and stop operations for instances used during specific hours.</td><td><a href="https://000022.awsfcaj.com/">AWS Lambda</a></td></tr>
</tbody>
</table>

### Week 4 Results

- Distinguished two functions in the **EC2 Auto Scaling** workshop architecture.
  - **Elastic Load Balancing** distributes requests to healthy targets.
  - An **Auto Scaling group** adjusts instance count within configured limits according to its scaling policy.
- Identified how to investigate an increase in CPU usage in **CloudWatch**.
  - Use CPUUtilization to locate the period of increased load.
  - Check application logs for failed requests during that period.
- Explained how **Lambda** starts instances before use and stops them after hours in the EC2 cost optimisation example.
