---
title: "Week 3 Worklog"
date: 2026-10-12
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

**12 Oct – 16 Oct · Tracing the network path from a laptop to EC2 and RDS**

### Week 3 objectives

Read a VPC diagram and identify where a connection to a server or database could fail.

### Weekly tasks

*Reading and review dates are approximate.*

| Day | Task | Start date | Completion date | Reference |
| --- | --- | --- | --- | --- |
| Mon | Locate the VPC, subnets and Availability Zones in a network diagram. | 12 Oct 2026 | 12 Oct 2026 | [AWS Networking](https://000092.awsfcaj.com/) |
| Tue | Trace the route from a public subnet to an internet gateway. | 13 Oct 2026 | 13 Oct 2026 | [VPC](https://000003.awsfcaj.com/) |
| Wed | Check the source allowed by the inbound SSH rule on EC2. | 14 Oct 2026 | 14 Oct 2026 | [EC2](https://000004.awsfcaj.com/) |
| Thu | Identify the MySQL client and where to find the RDS endpoint. | 15 Oct 2026 | 15 Oct 2026 | [RDS](https://000005.awsfcaj.com/) |
| Fri | Review DNS resolution and how the AWS CLI displays resource details. | 16 Oct 2026 | 16 Oct 2026 | [Route 53](https://000010.awsfcaj.com/) |

### Week 3 results

The lab uses port 22 for SSH from my computer to EC2. The application on EC2 then connects to the RDS MySQL endpoint on port 3306. Each connection has its own source and network rules.

I used this distinction to investigate the [SSH problem in week 11](../1.11-week11/). The instance was running, but its security group only allowed MySQL traffic.

<details>
<summary><strong>Related Cloud Journey workshops</strong></summary>

- **Compute and monitoring** · [Lightsail](https://000045.awsfcaj.com/) · [Lightsail Containers](https://000046.awsfcaj.com/) · [EC2 Auto Scaling](https://000006.awsfcaj.com/) · [CloudWatch](https://000008.awsfcaj.com/) · [Route 53](https://000010.awsfcaj.com/) · [AWS CLI](https://000011.awsfcaj.com/)
- **Enterprise workloads** · [Windows](https://000093.awsfcaj.com/) · [Managed Microsoft AD](https://000095.awsfcaj.com/) · [AWS Service Screener](https://000101.awsfcaj.com/)

</details>
