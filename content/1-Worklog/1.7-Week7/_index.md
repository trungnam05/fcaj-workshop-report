---
title: "Week 7 Worklog"
date: 2026-11-09
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Week 7 Objectives

- Trace requests from the Book Store interface to API Gateway and Lambda.
- Identify how the application accepts orders, notifies the administrator and records completed orders.

### Tasks for the Week

| Day | Task | Start date | Completion date | Reference |
| --- | --- | --- | --- | --- |
| Mon | Review the example of Lambda processing an S3 event and writing to DynamoDB. | 9 Nov 2026 | 9 Nov 2026 | [Lambda & DynamoDB](https://000078.awsfcaj.com/) |
| Tue | Trace how the frontend calls an API to access data through Lambda. | 10 Nov 2026 | 10 Nov 2026 | [API Gateway](https://000079.awsfcaj.com/) |
| Wed | Review how a deployment template describes serverless resources. | 11 Nov 2026 | 11 Nov 2026 | [AWS SAM](https://000080.awsfcaj.com/) |
| Thu | Follow checkout and order handling in Book Store. | 12 Nov 2026 | 12 Nov 2026 | [SQS & SNS](https://000083.awsfcaj.com/) |
| Fri | Review Lambda logs and distributed request tracing. | 13 Nov 2026 | 13 Nov 2026 | [CloudWatch & X-Ray](https://000085.awsfcaj.com/) |

*The daily dates are estimates based on the weekly study schedule.*

### Week 7 Results

- Identified two ways of invoking **AWS Lambda** in the serverless workshops.
  - The file processing function receives an event from Amazon S3.
  - API Gateway invokes the function that handles a frontend request.
- Mapped the **Book Store** order flow from checkout to completion.
  - The `POST /books/order` endpoint queues the order in SQS and publishes a notification through SNS.
  - The `GET /books/order` endpoint retrieves pending orders from SQS and processed orders from DynamoDB.
  - When the administrator selects Handle, the application saves the order in DynamoDB and removes its message from the queue.
- Distinguished **acceptance** from **completion**. The new order notification is sent at the acceptance stage.
- Learned where to inspect individual function logs in CloudWatch and follow a request across services in X-Ray.
