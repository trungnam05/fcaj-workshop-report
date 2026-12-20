---
title: "Week 3 Worklog"
date: 2026-10-12
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Week 3 objectives

- Understand how AWS organizes its infrastructure and how to choose a Region.
- Learn how to divide a network, route traffic and control access in Amazon VPC.

### Tasks for the week

| Day | Task | Start date | Completion date | References |
| --- | --- | --- | --- | --- |
| Mon | - Explore AWS global infrastructure<br>&emsp;+ Regions<br>&emsp;+ Availability Zones<br>&emsp;+ Edge locations<br>- Review criteria for selecting a Region | 12/10/2026 | 12/10/2026 | [Amazon VPC](https://000003.awsfcaj.com/)<br>[Amazon EC2](https://000004.awsfcaj.com/) |
| Tue | - Study Amazon VPC components<br>&emsp;+ CIDR ranges<br>&emsp;+ Public and private subnets<br>&emsp;+ Route tables | 13/10/2026 | 13/10/2026 | [Amazon VPC](https://000003.awsfcaj.com/) |
| Wed | - Review internet connectivity in a VPC<br>&emsp;+ Internet gateway<br>&emsp;+ NAT gateway<br>&emsp;+ Traffic paths from each subnet type<br>- Examine a two-zone subnet layout | 14/10/2026 | 14/10/2026 | [Amazon VPC](https://000003.awsfcaj.com/) |
| Thu | - Compare network access controls<br>&emsp;+ Security groups<br>&emsp;+ Network ACLs<br>&emsp;+ Inbound and outbound rules<br>- Review what SSH access to EC2 requires | 15/10/2026 | 15/10/2026 | [Amazon VPC](https://000003.awsfcaj.com/)<br>[Amazon EC2](https://000004.awsfcaj.com/) |
| Fri | - Explore the AWS CLI and AWS CloudShell<br>&emsp;+ Check the current identity<br>&emsp;+ List EC2 instances<br>&emsp;+ List S3 buckets | 16/10/2026 | 16/10/2026 | [AWS CLI](https://000011.awsfcaj.com/)<br>[AWS CloudShell](https://docs.aws.amazon.com/cloudshell/latest/userguide/welcome.html) |

### Week 3 outcomes

- Distinguished the main parts of **AWS global infrastructure**
  - A **Region** is a geographic area where AWS offers services.
  - Each Region has multiple **Availability Zones (AZs)**. Spreading servers across zones helps an application withstand a zone failure.
  - An **edge location** delivers content closer to users.
- Learned to select a **Region** based on user location, price, service availability and data residency requirements.
- Understood how to divide a network in **Amazon VPC**
  - A **CIDR block** defines the VPC address range. Each subnet uses a distinct portion of it.
  - In a `10.0.0.0/16` VPC, I could allocate `10.0.1.0/24` to web servers and `10.0.2.0/24` to databases.
  - Each subnet belongs to one AZ. Subnets in a second AZ need separate address ranges.
- Learned to identify **public and private subnets** from their route tables
  - A **public subnet** routes directly to an internet gateway. For IPv4, an instance also needs a public address and suitable access rules.
  - An instance in a **private subnet** can download updates through a public NAT gateway.
- Understood two levels of traffic control
  - A **security group** applies to a network interface and automatically permits response traffic for allowed connections.
  - A **network ACL** applies to a subnet. Inbound and outbound rules must account for return traffic separately.
- Identified what to check for **SSH access** to EC2 over the internet, including the address, route, port 22 access and login key.
- Reviewed useful **AWS CLI** commands in **CloudShell**
  - Use `aws sts get-caller-identity` to check the current account and identity.
  - Use `aws ec2 describe-instances` to review instances in the selected Region.
  - Use `aws s3 ls` to list account buckets when permitted.
