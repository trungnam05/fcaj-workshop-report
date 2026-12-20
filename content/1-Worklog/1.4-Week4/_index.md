---
title: "Week 4 Worklog"
date: 2026-10-19
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Week 4 objectives

- Study how to adjust server capacity and distribute incoming requests as traffic changes.
- Learn how to run a Lambda function, read logs and choose a storage service.

### Tasks for the week

| Day | Task | Start date | Completion date | References |
| --- | --- | --- | --- | --- |
| Mon | - Study application scaling on EC2<br>&emsp;+ Scalability and elasticity<br>&emsp;+ Amazon EC2 Auto Scaling<br>&emsp;+ Elastic Load Balancing<br>- Review target health checks | 19/10/2026 | 19/10/2026 | [EC2 Auto Scaling](https://000006.awsfcaj.com/) |
| Tue | - Compare ways to run applications on AWS<br>&emsp;+ Amazon EC2 instances<br>&emsp;+ Containers on Amazon ECS and Amazon EKS<br>&emsp;+ AWS Fargate and AWS Lambda | 20/10/2026 | 20/10/2026 | [Lambda & EC2](https://000022.awsfcaj.com/)<br>[AWS Lambda](https://000078.awsfcaj.com/) |
| Wed | - Review how to create and test a Lambda function<br>&emsp;+ Runtime and handler<br>&emsp;+ Execution role<br>&emsp;+ Environment variables and input data<br>- Learn to read the results in CloudWatch Logs | 21/10/2026 | 21/10/2026 | [AWS Lambda](https://000078.awsfcaj.com/)<br>[Amazon CloudWatch](https://000008.awsfcaj.com/) |
| Thu | - Compare AWS storage options<br>&emsp;+ Block storage with Amazon EBS<br>&emsp;+ File storage with Amazon EFS<br>&emsp;+ Object storage with Amazon S3 | 22/10/2026 | 22/10/2026 | [Amazon EC2](https://000004.awsfcaj.com/)<br>[Amazon S3](https://000057.awsfcaj.com/) |
| Fri | - Explore Amazon S3 data management<br>&emsp;+ Create a bucket and upload or download files<br>&emsp;+ Storage classes and lifecycle rules<br>&emsp;+ Versioning<br>- Review how to restrict bucket access | 23/10/2026 | 23/10/2026 | [Amazon S3](https://000057.awsfcaj.com/)<br>[S3 Security](https://000069.awsfcaj.com/) |

### Week 4 outcomes

- Distinguished **scalability** and **elasticity** using a website with daily traffic changes
  - A growing site can use a larger instance or add instances to share the load.
  - Elasticity allows capacity to expand during peak hours and shrink when traffic returns to normal.
- Understood three **EC2 Auto Scaling group** settings
  - **Minimum capacity** sets the lower limit for the group.
  - **Desired capacity** is the current target for the group.
  - **Maximum capacity** sets the upper limit.
- Learned how **Elastic Load Balancing** distributes traffic
  - An **Application Load Balancer** can route HTTP and HTTPS requests by host and path.
  - A **Network Load Balancer** handles connections such as TCP or UDP.
  - A **health check** identifies which targets are responding normally.
- Compared application deployment options
  - With **EC2**, I manage the operating system and install software.
  - **ECS** and **EKS** manage containers. **Fargate** lets me run them without managing the underlying servers.
  - **Lambda** suits tasks triggered by a request or data from another service.
- Identified the main parts of an **AWS Lambda** function
  - The **runtime** runs the code. The **handler** receives input and processes the request.
  - The **execution role** determines which resources the function can access.
  - **Environment variables** let me change settings such as a bucket name without editing the code.
- Learned to interpret a test run in **CloudWatch Logs**
  - The **request ID** identifies log entries from the same invocation.
  - **Duration** and **Max Memory Used** show execution time and peak memory usage.
- Matched three storage options to different needs
  - **EBS** supplies block volumes for EC2.
  - **EFS** lets multiple instances share a file system.
  - **S3** stores objects in buckets and suits images, documents and static website files.
- Learned to manage and protect data in **Amazon S3**
  - **Versioning** helps recover earlier copies after a file is overwritten.
  - **Lifecycle** rules can move older data to another storage class or expire it after a retention period.
  - **Block Public Access** guards against accidental exposure. A **bucket policy** defines who can perform which actions on the bucket and its objects.
