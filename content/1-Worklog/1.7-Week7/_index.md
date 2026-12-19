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

<table class="study-week">
<thead><tr><th scope="col">Day</th><th scope="col">Task</th><th scope="col">From</th><th scope="col">To</th><th scope="col">Reference</th></tr></thead>
<tbody>
<tr><td rowspan="5">Mon–Fri</td><td>Review the example of Lambda processing an S3 event and writing to DynamoDB.</td><td rowspan="5">9 Nov 2026</td><td rowspan="5">13 Nov 2026</td><td><a href="https://000078.awsfcaj.com/">Lambda &amp; DynamoDB</a></td></tr>
<tr><td>Trace how the frontend calls an API to access data through Lambda.</td><td><a href="https://000079.awsfcaj.com/">API Gateway</a></td></tr>
<tr><td>Review how a deployment template describes serverless resources.</td><td><a href="https://000080.awsfcaj.com/">AWS SAM</a></td></tr>
<tr><td>Follow checkout and order handling in Book Store.</td><td><a href="https://000083.awsfcaj.com/">SQS &amp; SNS</a></td></tr>
<tr><td>Review Lambda logs and distributed request tracing.</td><td><a href="https://000085.awsfcaj.com/">CloudWatch &amp; X-Ray</a></td></tr>
</tbody>
</table>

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
