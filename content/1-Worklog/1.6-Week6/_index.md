---
title: "Week 6 Worklog"
date: 2026-11-02
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 objectives

- Learn to protect data and manage application settings.
- Study sign-in with Amazon Cognito and activity lookup in AWS CloudTrail.

### Tasks for the week

| Day | Task | Start date | Completion date | References |
| --- | --- | --- | --- | --- |
| Mon | - Study data protection on AWS<br>&emsp;+ Encryption at rest<br>&emsp;+ Encryption in transit<br>&emsp;+ Key management with AWS KMS | 02/11/2026 | 02/11/2026 | [AWS KMS](https://000033.awsfcaj.com/)<br>[S3 Security](https://000069.awsfcaj.com/) |
| Tue | - Review application configuration<br>&emsp;+ String, StringList and SecureString<br>&emsp;+ Parameter permissions<br>&emsp;+ Naming by environment<br>- Compare Parameter Store and Secrets Manager | 03/11/2026 | 03/11/2026 | [Parameter Store](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html)<br>[AWS Secrets Manager](https://000096.awsfcaj.com/) |
| Wed | - Explore Amazon Cognito<br>&emsp;+ User pools and identity pools<br>&emsp;+ App clients<br>&emsp;+ Password policies<br>&emsp;+ Multi-factor authentication (MFA) | 04/11/2026 | 04/11/2026 | [Amazon Cognito](https://000141.awsfcaj.com/) |
| Thu | - Study sign-in sessions<br>&emsp;+ JSON Web Token (JWT) structure<br>&emsp;+ ID and access tokens<br>&emsp;+ Refresh tokens<br>- Review how an API checks access | 05/11/2026 | 05/11/2026 | [Cognito Tokens](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-tokens-with-identity-providers.html)<br>[API Gateway](https://000079.awsfcaj.com/) |
| Fri | - Explore AWS CloudTrail activity history<br>&emsp;+ Event history<br>&emsp;+ Management and data events<br>&emsp;+ Log delivery to Amazon S3<br>- Compare CloudTrail with CloudWatch | 06/11/2026 | 06/11/2026 | [CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html)<br>[Amazon CloudWatch](https://000008.awsfcaj.com/) |

### Week 6 outcomes

- Distinguished two uses of **encryption**
  - **Encryption at rest** protects stored data on disks, in databases and in S3.
  - **Encryption in transit** protects data as it travels. A browser can use HTTPS to submit sign-in details.
- Understood the role of **AWS Key Management Service (KMS)**
  - AWS KMS creates and manages encryption keys for AWS services.
  - Key administration and permission to encrypt or decrypt data are separate responsibilities.
- Learned to store application settings in **Systems Manager Parameter Store**
  - **String** holds one text value such as a table name.
  - **StringList** holds comma-separated values.
  - **SecureString** uses AWS KMS to encrypt sensitive values.
  - Hierarchical names separate test and production parameters and help scope access.
- Compared **Parameter Store** for application settings with **Secrets Manager** for tasks such as scheduled database password rotation.
- Identified the main components of **Amazon Cognito**
  - A **user pool** manages user accounts and authenticates sign-ins.
  - An **app client** defines how an application uses the user pool and which sign-in flows it supports.
  - An **identity pool** can issue temporary AWS credentials for permitted resources.
  - **MFA** adds another verification step to password sign-in.
- Understood how an application maintains a **sign-in session**
  - An **ID token** carries identity details such as the user ID and, when available, email address.
  - An **access token** carries scopes for API requests.
  - A valid **refresh token** lets the application obtain fresh tokens.
  - I identified the header, payload and signature of a **JWT** and learned why an API validates the token before processing a request.
- Learned to investigate account changes with **AWS CloudTrail**
  - **Event history** shows who performed a management action, when it happened and in which Region.
  - **Management events** include actions such as updating a Lambda function configuration.
  - **Data events** can record actions such as reading an S3 object when logging is enabled for that resource.
  - A **trail** can deliver log files to S3 for longer retention.
- Learned to use **CloudWatch** to find when a function began reporting errors and **CloudTrail** to look for configuration changes around that time.
