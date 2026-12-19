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

<table class="study-week">
<thead><tr><th scope="col">Day</th><th scope="col">Task</th><th scope="col">From</th><th scope="col">To</th><th scope="col">Reference</th></tr></thead>
<tbody>
<tr><td rowspan="5">Mon–Fri</td><td>Review how an application on Fargate accesses RDS credentials.</td><td rowspan="5">2 Nov 2026</td><td rowspan="5">6 Nov 2026</td><td><a href="https://000096.awsfcaj.com/">Secrets Manager</a></td></tr>
<tr><td>Study how KMS keys protect objects stored in S3.</td><td><a href="https://000033.awsfcaj.com/">AWS KMS</a></td></tr>
<tr><td>Review application sign-in with Cognito.</td><td><a href="https://000141.awsfcaj.com/">Amazon Cognito</a></td></tr>
<tr><td>Review how to push an image to ECR, define a task and create an ECS service.</td><td><a href="https://000016.awsfcaj.com/">Amazon ECS</a></td></tr>
<tr><td>Identify the stages that update the application after a code change.</td><td><a href="https://000017.awsfcaj.com/">CI/CD for ECS</a></td></tr>
</tbody>
</table>

### Week 6 Results

- Distinguished the roles of three services in the security workshops.
  - **Secrets Manager** stores the credentials an application needs to connect to RDS.
  - **AWS KMS** manages encryption keys, including keys used to protect files in S3.
  - **Amazon Cognito** handles sign-up and sign-in for application users.
- Outlined the deployment of a Docker application on **Amazon ECS**.
  - Push the container image to Amazon ECR and reference it in a task definition.
  - ECS uses the task definition to launch tasks. An ECS service maintains the desired task count.
- Identified when to check the CI/CD build log and when to inspect the logs of a newly started ECS task.
