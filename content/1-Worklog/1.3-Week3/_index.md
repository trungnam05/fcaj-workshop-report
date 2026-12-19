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

<table class="study-week">
<thead><tr><th scope="col">Day</th><th scope="col">Task</th><th scope="col">From</th><th scope="col">To</th><th scope="col">Reference</th></tr></thead>
<tbody>
<tr><td rowspan="4">Mon–Fri</td><td>Review VPCs, subnets, route tables and internet gateways in the network diagram.</td><td rowspan="4">12 Oct 2026</td><td rowspan="4">16 Oct 2026</td><td><a href="https://000003.awsfcaj.com/">Amazon VPC</a></td></tr>
<tr><td>Review how to restrict the sources allowed to connect to EC2 over SSH.</td><td><a href="https://000004.awsfcaj.com/">Amazon EC2</a></td></tr>
<tr><td>Identify the DB subnet group, endpoint and security group used by RDS.</td><td><a href="https://000005.awsfcaj.com/">Amazon RDS</a></td></tr>
<tr><td>Review how to look up resource information from the command line.</td><td><a href="https://000011.awsfcaj.com/">AWS CLI</a></td></tr>
</tbody>
</table>

### Week 3 Results

- Identified what each component does in the **Amazon VPC** diagram.
  - A VPC defines a private network within a Region. Each subnet belongs to one Availability Zone.
  - A route table determines the next hop. In the public subnet example, the internet route points to the internet gateway.
- Mapped the two connections in the **EC2 and RDS** architecture.
  - **Local computer → EC2** uses SSH on TCP port 22. The relevant checks are the instance address, allowed source and login key.
  - **EC2 → RDS** uses the MySQL endpoint and TCP port 3306 in the lab. The RDS security group must allow traffic from the application.
- Distinguished the **DB subnet group**, which identifies eligible subnets for RDS, from the **security group**, which controls permitted traffic.
