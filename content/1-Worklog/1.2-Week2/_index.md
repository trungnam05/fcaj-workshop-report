---
title: "Week 2 Worklog"
date: 2026-10-05
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Week 2 objectives

- Understand the benefits of cloud computing and how to monitor AWS costs.
- Learn how to grant access and launch an EC2 instance.

### Tasks for the week

| Day | Task | Start date | Completion date | References |
| --- | --- | --- | --- | --- |
| Mon | - Study cloud computing<br>&emsp;+ Six advantages of cloud computing<br>&emsp;+ The AWS shared responsibility model | 05/10/2026 | 05/10/2026 | [Cloud Computing](https://docs.aws.amazon.com/whitepapers/latest/aws-overview/six-advantages-of-cloud-computing.html)<br>[Shared Responsibility](https://aws.amazon.com/compliance/shared-responsibility-model/) |
| Tue | - Explore AWS cost management tools<br>&emsp;+ AWS Billing and Cost Management<br>&emsp;+ AWS Cost Explorer<br>&emsp;+ AWS Budgets<br>- Learn how to set up email alerts for spending | 06/10/2026 | 06/10/2026 | [AWS Budgets](https://000007.awsfcaj.com/) |
| Wed | - Explore AWS IAM<br>&emsp;+ IAM users<br>&emsp;+ IAM groups<br>&emsp;+ IAM roles<br>&emsp;+ IAM policies<br>- Study the principle of least privilege | 07/10/2026 | 07/10/2026 | [AWS IAM](https://000002.awsfcaj.com/) |
| Thu | - Explore Amazon EC2<br>&emsp;+ Amazon Machine Images (AMIs)<br>&emsp;+ Instance types<br>&emsp;+ Pricing options | 08/10/2026 | 08/10/2026 | [Amazon EC2](https://000004.awsfcaj.com/) |
| Fri | - Review how to launch and manage EC2 instances<br>&emsp;+ Select a key pair and configure a security group<br>&emsp;+ Connect over SSH<br>&emsp;+ Attach an EBS volume and assign an IAM role<br>- Compare stopping and terminating an instance | 09/10/2026 | 09/10/2026 | [Amazon EC2](https://000004.awsfcaj.com/)<br>[IAM Role for EC2](https://000048.awsfcaj.com/) |

### Week 2 outcomes

- Understood **six advantages of cloud computing**
  - Pay for usage instead of investing upfront in hardware.
  - Benefit from economies of scale.
  - Reduce the need to predict capacity in advance.
  - Deploy faster and adapt to changes.
  - Spend less time running data centers.
  - Deploy applications worldwide more easily.
- Understood the **AWS shared responsibility model**
  - AWS protects the physical infrastructure, hardware and virtualization layer.
  - Customers manage their data, access permissions and resource security settings.
- Distinguished the roles of AWS cost management tools
  - **Billing and Cost Management** shows invoices and the remaining AWS credit balance.
  - **Cost Explorer** breaks down spending by service and time period.
  - **AWS Budgets** can send email alerts when actual or forecast spending exceeds a threshold.
- Learned how **AWS IAM** manages access
  - An **IAM user** is an identity in an AWS account.
  - An **IAM group** brings together users who need the same permissions.
  - An **IAM role** lets a user or service obtain temporary access.
  - An **IAM policy** allows or denies actions on resources.
  - **Least privilege** means granting only the permissions required for a task.
- Identified the main settings for launching an **Amazon EC2** instance
  - The **AMI** defines the initial operating system and software.
  - The **instance type** determines CPU, memory and networking capacity.
  - A **key pair** authenticates SSH connections.
  - A **security group** controls inbound and outbound traffic.
  - An **EBS volume** provides storage for an EC2 instance.
- Compared **On-Demand, Reserved Instances, Savings Plans and Spot Instances** and identified when each pricing option makes sense.
- Understood the difference between **Stop and Terminate**. EBS storage charges can continue after an instance stops, so I need to check for unused resources after each lab.
