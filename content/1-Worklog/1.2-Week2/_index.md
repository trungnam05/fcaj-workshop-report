---
title: "Week 2 Worklog"
date: 2026-10-05
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Week 2 Objectives

- Distinguish the main components of AWS Identity and Access Management (IAM).
- Identify the settings needed to launch an instance and grant access to an application running on EC2.

### Tasks for the Week

| Day | Task | Start date | Completion date | Reference |
| --- | --- | --- | --- | --- |
| Mon | Review how IAM groups organise users. | 5 Oct 2026 | 5 Oct 2026 | [AWS IAM](https://000002.awsfcaj.com/) |
| Tue | Analyse resource permissions in a sample IAM policy. | 6 Oct 2026 | 6 Oct 2026 | [AWS IAM](https://000002.awsfcaj.com/) |
| Wed | Review AMIs, instance types, key pairs and security groups. | 7 Oct 2026 | 7 Oct 2026 | [Amazon EC2](https://000004.awsfcaj.com/) |
| Thu | Study how applications on EC2 access AWS services through an IAM role. | 8 Oct 2026 | 8 Oct 2026 | [IAM Role for EC2](https://000048.awsfcaj.com/) |
| Fri | Compare static website hosting on S3 with running an application on EC2. | 9 Oct 2026 | 9 Oct 2026 | [Amazon S3](https://000057.awsfcaj.com/) |

*The daily dates are estimates based on the weekly study schedule.*

### Week 2 Results

- Distinguished the main **AWS IAM** components in the group permissions example.
  - A **user** represents an identity in an AWS account.
  - A **group** collects users who need the same permissions.
  - A **policy** specifies which actions are allowed or denied on a resource.
  - A **role** lets an application obtain temporary credentials to call AWS services.
- Identified the main choices when launching an **EC2 instance**.
  - The AMI supplies the initial operating system and software. The instance type determines CPU and memory capacity.
  - A key pair supports SSH authentication. A security group controls inbound and outbound traffic.
- Explained how an EC2 application reads an **S3** object using permissions from its instance role.
