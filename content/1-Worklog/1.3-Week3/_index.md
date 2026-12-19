---
title: "Week 3 Worklog"
date: 2026-10-12
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Week 3 Objectives

- Trace traffic through an Amazon VPC.
- Distinguish administrative access to a server from application access to MySQL.

### Tasks for the Week

| Day | Task | Start date | Completion date | Reference |
| --- | --- | --- | --- | --- |
| Mon | Locate the subnets in the VPC diagram. | 12 Oct 2026 | 12 Oct 2026 | [Amazon VPC](https://000003.awsfcaj.com/) |
| Tue | Trace the route from a public subnet to the internet gateway. | 13 Oct 2026 | 13 Oct 2026 | [Amazon VPC](https://000003.awsfcaj.com/) |
| Wed | Review how to restrict the sources allowed to connect to EC2 over SSH. | 14 Oct 2026 | 14 Oct 2026 | [Amazon EC2](https://000004.awsfcaj.com/) |
| Thu | Identify the DB subnet group, endpoint and security group used by RDS. | 15 Oct 2026 | 15 Oct 2026 | [Amazon RDS](https://000005.awsfcaj.com/) |
| Fri | Review how to look up resource information from the command line. | 16 Oct 2026 | 16 Oct 2026 | [AWS CLI](https://000011.awsfcaj.com/) |

*The daily dates are estimates based on the weekly study schedule.*

### Week 3 Results

- Identified what each component does in the **Amazon VPC** diagram.
  - A VPC defines a private network within a Region. Each subnet belongs to one Availability Zone.
  - A route table determines the next hop. In the public subnet example, the internet route points to the internet gateway.
- Mapped the two connections in the **EC2 and RDS** architecture.
  - **Local computer → EC2** uses SSH on TCP port 22. The relevant checks are the instance address, allowed source and login key.
  - **EC2 → RDS** uses the MySQL endpoint and TCP port 3306 in the lab. The RDS security group must allow traffic from the application.
- Distinguished the **DB subnet group**, which identifies eligible subnets for RDS, from the **security group**, which controls permitted traffic.
