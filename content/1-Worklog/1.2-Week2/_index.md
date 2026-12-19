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

<table class="study-week">
<thead><tr><th scope="col">Day</th><th scope="col">Task</th><th scope="col">From</th><th scope="col">To</th><th scope="col">Reference</th></tr></thead>
<tbody>
<tr><td rowspan="4">Mon–Fri</td><td>Review user groups and read a sample permissions policy.</td><td rowspan="4">5 Oct 2026</td><td rowspan="4">9 Oct 2026</td><td><a href="https://000002.awsfcaj.com/">AWS IAM</a></td></tr>
<tr><td>Review AMIs, instance types, key pairs and security groups.</td><td><a href="https://000004.awsfcaj.com/">Amazon EC2</a></td></tr>
<tr><td>Study how applications on EC2 access AWS services through an IAM role.</td><td><a href="https://000048.awsfcaj.com/">IAM Role for EC2</a></td></tr>
<tr><td>Compare static website hosting on S3 with running an application on EC2.</td><td><a href="https://000057.awsfcaj.com/">Amazon S3</a></td></tr>
</tbody>
</table>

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
