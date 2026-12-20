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

| Day | Task | Planned start | Planned finish | Reference |
| --- | --- | --- | --- | --- |
| Mon | - Explore AWS Lambda through a file processing example<br> + S3 object creation events<br> + Lambda event data<br> + Store the result in DynamoDB | 9 Nov 2026 | 9 Nov 2026 | [Lambda & DynamoDB](https://000078.awsfcaj.com/) |
| Tue | - Study Amazon API Gateway<br> + Resources and HTTP methods<br> + Lambda integration<br>- Trace a request from the frontend to DynamoDB | 10 Nov 2026 | 10 Nov 2026 | [API Gateway](https://000079.awsfcaj.com/) |
| Wed | - Study how Book Store accepts orders<br> + POST /books/order request<br> + Queue the order in SQS<br> + Publish a new order notification through SNS | 11 Nov 2026 | 11 Nov 2026 | [SQS & SNS](https://000083.awsfcaj.com/) |
| Thu | - Trace how pending orders are processed<br> + Load orders with GET /books/order<br> + Save the processed order in DynamoDB<br> + Delete the corresponding SQS message | 12 Nov 2026 | 12 Nov 2026 | [SQS & SNS](https://000083.awsfcaj.com/) |
| Fri | - Study serverless request monitoring<br> + Logs for each Lambda invocation<br> + Time spent in each step on an AWS X-Ray trace | 13 Nov 2026 | 13 Nov 2026 | [CloudWatch & X-Ray](https://000085.awsfcaj.com/) |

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
