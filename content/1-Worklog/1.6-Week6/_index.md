---
title: "Week 6 Worklog"
date: 2026-11-02
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

**2 Nov – 6 Nov · Protecting data and deploying applications**

### Week 6 objectives

Understand how to keep credentials out of source code and locate failures during a release.

### Weekly tasks

*Reading and review dates are approximate.*

| Day | Task | Start date | Completion date | Reference |
| --- | --- | --- | --- | --- |
| Mon | Read how an application retrieves a database password at runtime and compare this with the role of a KMS key. | 2 Nov 2026 | 2 Nov 2026 | [Secrets Manager](https://000096.awsfcaj.com/) |
| Tue | Review policy conditions and the permissions boundary on an IAM role. | 3 Nov 2026 | 3 Nov 2026 | [IAM conditions](https://000044.awsfcaj.com/) |
| Wed | Review how an application authenticates users before granting access to data. | 4 Nov 2026 | 4 Nov 2026 | [Cognito](https://000141.awsfcaj.com/) |
| Thu | Follow the Docker packaging example and see how ECS runs a task from an image. | 5 Nov 2026 | 5 Nov 2026 | [ECS](https://000016.awsfcaj.com/) |
| Fri | Follow a change from source through the build and deployment stages. | 6 Nov 2026 | 6 Nov 2026 | [CodePipeline](https://000017.awsfcaj.com/) |

### Week 6 results

The database password lets the application sign in. An encryption key protects the stored secret. In the example, I paid particular attention to which secrets the application role could retrieve.

If packaging fails, I would check the build log first. If the ECS task starts but cannot connect to the database, I would check the runtime settings and permission to retrieve credentials.

<details>
<summary><strong>Related Cloud Journey workshops</strong></summary>

- **Access** · [IAM Identity Center](https://000012.awsfcaj.com/) · [IAM boundaries](https://000030.awsfcaj.com/) · [IAM conditions](https://000044.awsfcaj.com/) · [Security Hub](https://000018.awsfcaj.com/) · [S3 endpoints](https://000111.awsfcaj.com/) · [Cognito](https://000141.awsfcaj.com/)
- **Protecting data and apps** · [WAF](https://000026.awsfcaj.com/) · [KMS](https://000033.awsfcaj.com/) · [Macie](https://000090.awsfcaj.com/) · [Secrets Manager](https://000096.awsfcaj.com/) · [Firewall Manager](https://000097.awsfcaj.com/) · [GuardDuty](https://000098.awsfcaj.com/) · [EC2 Image Builder](https://000099.awsfcaj.com/) · [S3 security](https://000069.awsfcaj.com/)
- **Packaging and delivery** · [Docker](https://000015.awsfcaj.com/) · [ECS](https://000016.awsfcaj.com/) · [ECS & CDK](https://000118.awsfcaj.com/) · [CodePipeline](https://000017.awsfcaj.com/) · [Continuous deployment](https://000023.awsfcaj.com/) · [DevOps](https://000152.awsfcaj.com/)
- **Storage and workflows** · [Storage Gateway](https://000024.awsfcaj.com/) · [FSx](https://000025.awsfcaj.com/) · [DynamoDB](https://000039.awsfcaj.com/) · [Step Functions](https://000047.awsfcaj.com/) · [Storage performance](https://000068.awsfcaj.com/)

</details>
