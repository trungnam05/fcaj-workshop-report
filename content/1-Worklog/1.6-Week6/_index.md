---
title: "Week 6 Worklog"
date: 2026-11-02
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 Objectives

- Learn how to store credentials in AWS Secrets Manager and manage encryption keys with AWS KMS.
- Understand how Amazon Cognito authenticates web application users.

### Tasks for the Week

| Day | Task | Planned start | Planned finish | Reference |
| --- | --- | --- | --- | --- |
| Mon | - Explore AWS Secrets Manager<br> + Database credentials<br> + How an application retrieves RDS credentials | 2 Nov 2026 | 2 Nov 2026 | [Secrets Manager](https://000096.awsfcaj.com/) |
| Tue | - Explore AWS Key Management Service (KMS)<br> + Encryption keys and key permissions<br>- Review an example of S3 object encryption | 3 Nov 2026 | 3 Nov 2026 | [AWS KMS](https://000033.awsfcaj.com/) |
| Wed | - Explore Amazon Cognito<br> + User Pool<br> + App Client<br> + User sign-in credentials | 4 Nov 2026 | 4 Nov 2026 | [Amazon Cognito](https://000141.awsfcaj.com/) |
| Thu | - Trace web application sign-in<br> + Submit credentials to Cognito<br> + Receive tokens after successful authentication | 5 Nov 2026 | 5 Nov 2026 | [Amazon Cognito](https://000141.awsfcaj.com/) |
| Fri | - Compare credential types<br> + User tokens after sign-in<br> + Application credentials for the database<br>- Compare these with AWS access through an IAM role | 6 Nov 2026 | 6 Nov 2026 | [Amazon Cognito](https://000141.awsfcaj.com/)<br>[Secrets Manager](https://000096.awsfcaj.com/)<br>[IAM Role for EC2](https://000048.awsfcaj.com/) |

### Week 6 Results

- Distinguished the roles of three services in the security workshops.
  - **Secrets Manager** stores the credentials an application needs to connect to RDS.
  - **AWS KMS** manages encryption keys, including keys used to protect files in S3.
  - **Amazon Cognito** handles sign-up and sign-in for application users.
