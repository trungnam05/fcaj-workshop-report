---
title: "Week 2 Worklog"
date: 2026-10-05
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Week 2 Objectives

- Get familiar with the main components of AWS Identity and Access Management (IAM).
- Learn how to launch an EC2 instance and use an IAM role to grant permissions to an application running on it.

### Tasks for the Week

| Day | Task | Planned start | Planned finish | Reference |
| --- | --- | --- | --- | --- |
| Mon | - Explore AWS Identity and Access Management (IAM)<br> + IAM users and user groups<br> + Permissions inherited from a group | 5 Oct 2026 | 5 Oct 2026 | [AWS IAM](https://000002.awsfcaj.com/) |
| Tue | - Read a sample IAM policy<br> + Effect, Action and Resource<br> + Scope of Allow and Deny<br>- Identify permitted actions for each resource | 6 Oct 2026 | 6 Oct 2026 | [AWS IAM](https://000002.awsfcaj.com/) |
| Wed | - Explore Amazon EC2<br> + Amazon Machine Image (AMI)<br> + Instance Type<br> + Key pairs and security groups | 7 Oct 2026 | 7 Oct 2026 | [Amazon EC2](https://000004.awsfcaj.com/) |
| Thu | - Study IAM roles for EC2<br> + Application permissions for S3<br> + Temporary credentials<br>- Trace how an application reads an S3 object | 8 Oct 2026 | 8 Oct 2026 | [IAM Role for EC2](https://000048.awsfcaj.com/) |
| Fri | - Compare two ways to host a website<br> + HTML, CSS and JavaScript files on S3<br> + Server-side request processing on EC2 | 9 Oct 2026 | 9 Oct 2026 | [Amazon S3](https://000057.awsfcaj.com/) |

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
