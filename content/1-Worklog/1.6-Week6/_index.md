---
title: "Week 6 Worklog"
date: 2026-11-02
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 Objectives

- Distinguish credential storage, encryption key management and user authentication.
- Follow the process of packaging and deploying an application on Amazon ECS.

### Tasks for the Week

| Day | Task | Start date | Completion date | Reference |
| --- | --- | --- | --- | --- |
| Mon | Review how an application on Fargate accesses RDS credentials. | 2 Nov 2026 | 2 Nov 2026 | [Secrets Manager](https://000096.awsfcaj.com/) |
| Tue | Study how KMS keys protect objects stored in S3. | 3 Nov 2026 | 3 Nov 2026 | [AWS KMS](https://000033.awsfcaj.com/) |
| Wed | Review application sign-in with Cognito. | 4 Nov 2026 | 4 Nov 2026 | [Amazon Cognito](https://000141.awsfcaj.com/) |
| Thu | Review how to push an image to ECR, define a task and create an ECS service. | 5 Nov 2026 | 5 Nov 2026 | [Amazon ECS](https://000016.awsfcaj.com/) |
| Fri | Identify the stages that update the application after a code change. | 6 Nov 2026 | 6 Nov 2026 | [CI/CD for ECS](https://000017.awsfcaj.com/) |

*The daily dates are estimates based on the weekly study schedule.*

### Week 6 Results

- Distinguished the roles of three services in the security workshops.
  - **Secrets Manager** stores the credentials an application needs to connect to RDS.
  - **AWS KMS** manages encryption keys, including keys used to protect files in S3.
  - **Amazon Cognito** handles sign-up and sign-in for application users.
- Outlined the deployment of a Docker application on **Amazon ECS**.
  - Push the container image to Amazon ECR and reference it in a task definition.
  - ECS uses the task definition to launch tasks. An ECS service maintains the desired task count.
- Identified when to check the CI/CD build log and when to inspect the logs of a newly started ECS task.
