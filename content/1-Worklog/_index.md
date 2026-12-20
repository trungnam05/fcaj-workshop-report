---
title: "Worklog"
date: 2026-10-01
weight: 1
chapter: false
pre: " <b> 1. </b> "
---

This worklog covers **12 weeks** of study with [First Cloud Journey](https://cloudjourney.awsfcaj.com/) and work on the **OmniInbox** team project, from **1 October to 18 December 2026**. The internship at AWS Vietnam continues until 1 January 2027.

The tables cover Monday to Friday, starting on Thursday, 1 October. The Week 12 results also include the alarm check on 19 December.

[**Week 1** · Creating an AWS account and earning $200 in AWS credits](1.1-week1/)

[**Week 2** · Managing access with IAM and exploring Amazon EC2](1.2-week2/)

[**Week 3** · VPC networking and connectivity between EC2 and Amazon RDS](1.3-week3/)

[**Week 4** · Scaling applications and automating EC2 schedules](1.4-week4/)

[**Week 5** · Serving content with CloudFront and storing data in DynamoDB](1.5-week5/)

[**Week 6** · Managing credentials and deploying applications on Amazon ECS](1.6-week6/)

[**Week 7** · Processing orders with Lambda, SQS and SNS in a serverless application](1.7-week7/)

[**Week 8** · Chat application architecture, monitoring and data migration](1.8-week8/)

[**Week 9** · Data analytics on AWS and the start of OmniInbox](1.9-week9/)

[**Week 10** · SSH from Windows and introduction to OmniInbox](1.10-week10/)

[**Week 11** · Configuring OmniInbox alerts and connecting a Node.js application to RDS](1.11-week11/)

[**Week 12** · Testing OmniInbox, measuring latency and completing the monitoring report](1.12-week12/)

*Weeks 1–9 group the learning material by topic using approximate weekly ranges. From week 10, the lab and testing entries follow my notes and the team’s project timeline.*

### First Cloud Journey resources

The directory below groups tutorials by topic for reference. Each weekly table lists the relevant guides in its **Reference** column.

<details>
<summary><strong>1. Explore AWS services</strong></summary>

[Open topic](https://cloudjourney.awsfcaj.com/1-explore/)

- [AWS Free Tier](https://000001.awsfcaj.com/) · [AWS Budgets](https://000007.awsfcaj.com/) · [AWS Support](https://000009.awsfcaj.com/) · [IAM](https://000002.awsfcaj.com/) · [VPC](https://000003.awsfcaj.com/)
- [EC2](https://000004.awsfcaj.com/) · [IAM Role for EC2](https://000048.awsfcaj.com/) · [Cloud9](https://000049.awsfcaj.com/) · [S3](https://000057.awsfcaj.com/) · [RDS](https://000005.awsfcaj.com/)
- [Lightsail](https://000045.awsfcaj.com/) · [Lightsail Containers](https://000046.awsfcaj.com/) · [EC2 Auto Scaling](https://000006.awsfcaj.com/) · [Amazon CloudWatch](https://000008.awsfcaj.com/) · [Route 53](https://000010.awsfcaj.com/)
- [AWS CLI](https://000011.awsfcaj.com/) · [DynamoDB](https://000060.awsfcaj.com/) · [ElastiCache](https://000061.awsfcaj.com/) · [AWS Networking](https://000092.awsfcaj.com/) · [CloudFront](https://000094.awsfcaj.com/)
- [CloudFront](https://000130.awsfcaj.com/) · [Windows](https://000093.awsfcaj.com/) · [Managed Microsoft AD](https://000095.awsfcaj.com/) · [Highly available web applications](https://cloudjourney.awsfcaj.com/1-explore/)

</details>

<details>
<summary><strong>2. Migrate to AWS</strong></summary>

[Open topic](https://cloudjourney.awsfcaj.com/2-migrate/)

- [VM Import/Export](https://000014.awsfcaj.com/) · [DMS & SCT](https://000043.awsfcaj.com/) · [Elastic Disaster Recovery](https://000100.awsfcaj.com/)

</details>

<details>
<summary><strong>3. Optimise the system</strong></summary>

[Open topic](https://cloudjourney.awsfcaj.com/3-optimize/)

- [EBS Multi-Attach](https://100000.awsfcaj.com/) · [EBS & SSM](https://100001.awsfcaj.com/) · [Windows clustering](https://100002.awsfcaj.com/) · [SQL Server 2019](https://100003.awsfcaj.com/) · [SQL Server 2022](https://100004.awsfcaj.com/)
- [Lambda](https://000022.awsfcaj.com/) · [Grafana](https://000029.awsfcaj.com/) · [CloudWatch Advanced](https://cloudjourney.awsfcaj.com/3-optimize/) · [Resource Groups](https://000027.awsfcaj.com/) · [IAM tags](https://000028.awsfcaj.com/)
- [Systems Manager](https://000031.awsfcaj.com/) · [Session Manager](https://000058.awsfcaj.com/) · [CloudFormation](https://000037.awsfcaj.com/) · [CDK](https://000038.awsfcaj.com/) · [Advanced CDK](https://000076.awsfcaj.com/)
- [IaC](https://000102.awsfcaj.com/) · [EC2 sizing](https://000032.awsfcaj.com/) · [VPC Flow Logs](https://000074.awsfcaj.com/) · [Billing IAM](https://000075.awsfcaj.com/) · [Service Quotas](https://000063.awsfcaj.com/)
- [Cost & Usage](https://000064.awsfcaj.com/) · [EBS snapshots](https://000088.awsfcaj.com/) · [AWS Backup](https://000089.awsfcaj.com/) · [AWS Toolkit for VS Code](https://000087.awsfcaj.com/) · [IAM Identity Center](https://000012.awsfcaj.com/)
- [IAM boundaries](https://000030.awsfcaj.com/) · [IAM conditions](https://000044.awsfcaj.com/) · [Security Hub](https://000018.awsfcaj.com/) · [S3 endpoints](https://000111.awsfcaj.com/) · [WAF](https://000026.awsfcaj.com/)
- [KMS](https://000033.awsfcaj.com/) · [Macie](https://000090.awsfcaj.com/) · [Secrets Manager](https://000096.awsfcaj.com/) · [Firewall Manager](https://000097.awsfcaj.com/) · [GuardDuty](https://000098.awsfcaj.com/)
- [EC2 Image Builder](https://000099.awsfcaj.com/) · [Cognito](https://000141.awsfcaj.com/) · [S3 security](https://000069.awsfcaj.com/) · [AWS Backup](https://000013.awsfcaj.com/) · [VPC Peering](https://000019.awsfcaj.com/)
- [Transit Gateway](https://000020.awsfcaj.com/) · [SQS & SNS](https://000077.awsfcaj.com/) · [Docker](https://000015.awsfcaj.com/) · [Amazon ECS](https://000016.awsfcaj.com/) · [ECS & CDK](https://000118.awsfcaj.com/)
- [CI/CD on ECS](https://000017.awsfcaj.com/) · [Continuous deployment](https://000023.awsfcaj.com/) · [CI/CD](https://000152.awsfcaj.com/) · [Storage Gateway](https://000024.awsfcaj.com/) · [FSx](https://000025.awsfcaj.com/)
- [DynamoDB](https://000039.awsfcaj.com/) · [Step Functions](https://000047.awsfcaj.com/) · [Storage performance](https://000068.awsfcaj.com/) · [Savings Plans & RI](https://000042.awsfcaj.com/) · [Cost analysis](https://000034.awsfcaj.com/)
- [Glue & Athena](https://000040.awsfcaj.com/)

</details>

<details>
<summary><strong>4. Modernise applications</strong></summary>

[Open topic](https://cloudjourney.awsfcaj.com/4-modernize/)

- [Monolith](https://000050.awsfcaj.com/) · [CI/CD](https://000051.awsfcaj.com/) · [Microservices](https://000052.awsfcaj.com/) · [Data workflows](https://000053.awsfcaj.com/) · [Events](https://000054.awsfcaj.com/)
- [SPA authentication](https://000055.awsfcaj.com/) · [AI integration](https://000056.awsfcaj.com/) · [Lambda, S3 & DynamoDB](https://000078.awsfcaj.com/) · [Frontend](https://000079.awsfcaj.com/) · [SAM](https://000080.awsfcaj.com/)
- [Cognito](https://000081.awsfcaj.com/) · [DNS & SSL](https://000082.awsfcaj.com/) · [Book Store · SQS & SNS](https://000083.awsfcaj.com/) · [CI/CD](https://000084.awsfcaj.com/) · [Serverless · CloudWatch & X-Ray](https://000085.awsfcaj.com/)
- [AppSync](https://000086.awsfcaj.com/) · [CRUD](https://000133.awsfcaj.com/) · [Amplify](https://000134.awsfcaj.com/) · [API Gateway](https://000135.awsfcaj.com/) · [SAM](https://000136.awsfcaj.com/)
- [CloudFront](https://000137.awsfcaj.com/) · [Search](https://000138.awsfcaj.com/) · [DevOps](https://000139.awsfcaj.com/) · [X-Ray & CloudWatch](https://000085.awsfcaj.com/) · [Serverless APIs](https://000066.awsfcaj.com/)
- [Serverless chat](https://000117.awsfcaj.com/) · [Elastic Beanstalk](https://000112.awsfcaj.com/) · [CDK Pipelines](https://000113.awsfcaj.com/) · [WordPress](https://000021.awsfcaj.com/) · [WordPress & EC2](https://000091.awsfcaj.com/)

</details>

<details>
<summary><strong>5. Container services</strong></summary>

[Open topic](https://cloudjourney.awsfcaj.com/5-container/)

- [ECS & Fargate](https://000067.awsfcaj.com/) · [Amazon EKS](https://000126.awsfcaj.com/) · [EKS Blueprints](https://000065.awsfcaj.com/) · [EKS CI/CD](https://000062.awsfcaj.com/) · [OpenShift](https://000071.awsfcaj.com/)

</details>

<details>
<summary><strong>6. Data and analytics</strong></summary>

[Open topic](https://cloudjourney.awsfcaj.com/6-dataandanalytic/)

- [Data lake](https://000035.awsfcaj.com/) · [S3 data lake](https://000070.awsfcaj.com/) · [Analytics](https://000072.awsfcaj.com/) · [QuickSight](https://000073.awsfcaj.com/) · [Data engineering](https://000105.awsfcaj.com/)
- [Athena](https://000106.awsfcaj.com/) · [PostgreSQL I](https://000115.awsfcaj.com/) · [PostgreSQL II](https://000116.awsfcaj.com/)

</details>

<details>
<summary><strong>7. AI and machine learning</strong></summary>

[Open topic](https://cloudjourney.awsfcaj.com/7-aimlservice/)

- [Amazon SageMaker](https://000200.awsfcaj.com/)

</details>

8. [FCJ Workforce programme](https://cloudjourney.awsfcaj.com/8-fcjworkforce/)
