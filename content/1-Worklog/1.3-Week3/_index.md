---
title: "Week 3 Worklog"
date: 2026-10-12
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Week 3 Objectives

- Explore how network traffic flows between subnets in an Amazon VPC.
- Understand how to connect to EC2 over SSH and how an application on EC2 accesses MySQL on Amazon RDS.

### Tasks for the Week

| Day | Task | Planned start | Planned finish | Reference |
| --- | --- | --- | --- | --- |
| Mon | - Read an Amazon VPC diagram<br> + VPC and subnet CIDR blocks<br> + Public and private subnets | 12 Oct 2026 | 12 Oct 2026 | [Amazon VPC](https://000003.awsfcaj.com/) |
| Tue | - Study VPC routing<br> + Route Table<br> + Internet Gateway<br>- Trace the route from a public subnet to the internet | 13 Oct 2026 | 13 Oct 2026 | [Amazon VPC](https://000003.awsfcaj.com/) |
| Wed | - Review EC2 security groups<br> + Inbound and outbound rules<br> + Restrict SSH access on port 22 by source IP | 14 Oct 2026 | 14 Oct 2026 | [Amazon EC2](https://000004.awsfcaj.com/) |
| Thu | - Study how EC2 connects to Amazon RDS<br> + DB Subnet Group<br> + MySQL endpoint and port 3306<br> + Allowed sources in the RDS security group | 15 Oct 2026 | 15 Oct 2026 | [Amazon RDS](https://000005.awsfcaj.com/) |
| Fri | - Explore the AWS CLI<br> + Region and profile settings<br>- Read the results of an EC2 instance query | 16 Oct 2026 | 16 Oct 2026 | [AWS CLI](https://000011.awsfcaj.com/) |

### Week 3 Results

- Identified what each component does in the **Amazon VPC** diagram.
  - A VPC defines a private network within a Region. Each subnet belongs to one Availability Zone.
  - A route table determines the next hop. In the public subnet example, the internet route points to the internet gateway.
- Mapped the two connections in the **EC2 and RDS** architecture.
  - **Local computer → EC2** uses SSH on TCP port 22. The relevant checks are the instance address, allowed source and login key.
  - **EC2 → RDS** uses the MySQL endpoint and TCP port 3306 in the lab. The RDS security group must allow traffic from the application.
- Distinguished the **DB subnet group**, which identifies eligible subnets for RDS, from the **security group**, which controls permitted traffic.
