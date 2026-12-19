---
title: "Week 2 Worklog"
date: 2026-10-05
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

**5 Oct – 9 Oct · Access permissions and EC2 setup**

### Week 2 objectives

Distinguish AWS user permissions, Linux sign-in and the permissions an application needs on EC2.

### Weekly tasks

*Reading and review dates are approximate.*

| Day | Task | Start date | Completion date | Reference |
| --- | --- | --- | --- | --- |
| Mon | Revisit the budget alert in the context of running a virtual machine. | 5 Oct 2026 | 5 Oct 2026 | [AWS Budgets](https://000007.awsfcaj.com/) |
| Tue | Identify the allowed action and target resource in a sample IAM policy. | 6 Oct 2026 | 6 Oct 2026 | [IAM](https://000002.awsfcaj.com/) |
| Wed | Review how to select an AMI and instance type for a Linux application. | 7 Oct 2026 | 7 Oct 2026 | [EC2](https://000004.awsfcaj.com/) |
| Thu | Compare using a key pair for SSH with assigning a role to an application that reads files from S3. | 8 Oct 2026 | 8 Oct 2026 | [IAM role](https://000048.awsfcaj.com/) |
| Fri | Compare a static site on S3 with an application running on EC2 and storing data in RDS. | 9 Oct 2026 | 9 Oct 2026 | [RDS](https://000005.awsfcaj.com/) |

### Week 2 results

The S3 example helped me separate signing in to a server from giving software on that server access to data.

| Action | What to check |
| --- | --- |
| Use the AWS console | Signed-in identity and IAM permissions |
| Sign in over SSH | Linux username and matching private key |
| Read a file from EC2 | S3 object access granted to the instance role |

<details>
<summary><strong>Related Cloud Journey workshops</strong></summary>

- **Identity and networking** · [IAM](https://000002.awsfcaj.com/) · [VPC](https://000003.awsfcaj.com/) · [EC2](https://000004.awsfcaj.com/) · [EC2 & IAM role](https://000048.awsfcaj.com/)
- **Development and storage** · [Cloud9](https://000049.awsfcaj.com/) · [S3](https://000057.awsfcaj.com/) · [RDS](https://000005.awsfcaj.com/)

</details>
