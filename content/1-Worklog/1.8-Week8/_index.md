---
title: "Week 8 Worklog"
date: 2026-11-16
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

**16 Nov – 20 Nov · Monitoring a chat application and managing infrastructure**

### Week 8 objectives

Find ways to test history retrieval and live updates separately, then compare deployment options and operating costs.

### Weekly tasks

*Reading and review dates are approximate.*

| Day | Task | Start date | Completion date | Reference |
| --- | --- | --- | --- | --- |
| Mon | Review how logs and traces follow a request across services. | 16 Nov 2026 | 16 Nov 2026 | [CloudWatch & X-Ray](https://000085.awsfcaj.com/) |
| Tue | Compare opening a conversation with receiving live updates over WebSocket. | 17 Nov 2026 | 17 Nov 2026 | [Serverless chat](https://000117.awsfcaj.com/) |
| Wed | Study an example of analysing costs by service and hours of use. | 18 Nov 2026 | 18 Nov 2026 | [Glue & Athena](https://000040.awsfcaj.com/) |
| Thu | Compare VM and database migration and review how to check the migrated records. | 19 Nov 2026 | 19 Nov 2026 | [DMS & SCT](https://000043.awsfcaj.com/) |
| Fri | Compare console settings with CloudFormation and CDK examples and review container deployment on ECS. | 20 Nov 2026 | 20 Nov 2026 | [AWS CDK](https://000038.awsfcaj.com/) |

### Week 8 results

A chat page can load old messages even when its live connection has dropped. I would open the conversation to check saved messages, then keep it open while the other side sends a new one.

For a migration, I would compare row counts and retrieve a sample order through the application. The CDK example showed how to compare settings across environments in code. This week I worked from the guides.

<details>
<summary><strong>Related Cloud Journey workshops</strong></summary>

- **Migration and recovery** · [VM Import/Export](https://000014.awsfcaj.com/) · [DMS & SCT](https://000043.awsfcaj.com/) · [Elastic Disaster Recovery](https://000100.awsfcaj.com/)
- **Infrastructure as code** · [CloudFormation](https://000037.awsfcaj.com/) · [CDK](https://000038.awsfcaj.com/) · [Advanced CDK](https://000076.awsfcaj.com/) · [IaC](https://000102.awsfcaj.com/) · [AWS Toolkit for VS Code](https://000087.awsfcaj.com/)
- **Failover** · [EBS Multi-Attach](https://100000.awsfcaj.com/) · [EBS & SSM](https://100001.awsfcaj.com/) · [Windows clustering](https://100002.awsfcaj.com/) · [SQL Server 2019](https://100003.awsfcaj.com/) · [SQL Server 2022](https://100004.awsfcaj.com/)
- **Costs** · [Savings Plans & RI](https://000042.awsfcaj.com/) · [Cost analysis](https://000034.awsfcaj.com/) · [Glue & Athena](https://000040.awsfcaj.com/)
- **Document management** · [CRUD](https://000133.awsfcaj.com/) · [Amplify](https://000134.awsfcaj.com/) · [API Gateway](https://000135.awsfcaj.com/) · [SAM](https://000136.awsfcaj.com/) · [CloudFront](https://000137.awsfcaj.com/) · [Search](https://000138.awsfcaj.com/) · [DevOps](https://000139.awsfcaj.com/) · [Document management](https://000140.awsfcaj.com/)
- **Web applications** · [Serverless APIs](https://000066.awsfcaj.com/) · [Serverless chat](https://000117.awsfcaj.com/) · [Elastic Beanstalk](https://000112.awsfcaj.com/) · [CDK Pipelines](https://000113.awsfcaj.com/) · [WordPress](https://000021.awsfcaj.com/) · [WordPress & EC2](https://000091.awsfcaj.com/)
- **Containers** · [Lightsail](https://000046.awsfcaj.com/) · [ECS & Fargate](https://000067.awsfcaj.com/) · [CDK](https://000118.awsfcaj.com/) · [DevOps](https://000152.awsfcaj.com/) · [Kubernetes](https://000126.awsfcaj.com/) · [EKS Blueprints](https://000065.awsfcaj.com/) · [EKS CI/CD](https://000062.awsfcaj.com/) · [OpenShift](https://000071.awsfcaj.com/)

</details>
