---
title: "Week 7 Worklog"
date: 2026-11-09
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Week 7 objectives

- Learn how application components exchange data and handle message failures.
- Compare REST API calls with sending and receiving messages over WebSocket.

### Tasks for the week

| Day | Task | Start date | Completion date | References |
| --- | --- | --- | --- | --- |
| Mon | - Study event-driven architecture<br>&emsp;+ Synchronous and asynchronous processing<br>&emsp;+ Producers and consumers<br>&emsp;+ Amazon SQS and Amazon SNS | 09/11/2026 | 09/11/2026 | [SQS & SNS](https://000077.awsfcaj.com/)<br>[Book Store – SQS & SNS](https://000083.awsfcaj.com/) |
| Tue | - Review how Lambda processes SQS messages<br>&emsp;+ Standard and FIFO queues<br>&emsp;+ Visibility timeout<br>&emsp;+ Message retention period<br>&emsp;+ Dead-letter queues (DLQs)<br>- Explore how to handle repeated deliveries | 10/11/2026 | 10/11/2026 | [SQS & SNS](https://000077.awsfcaj.com/)<br>[AWS Lambda](https://000078.awsfcaj.com/) |
| Wed | - Study Amazon API Gateway<br>&emsp;+ Resources and methods<br>&emsp;+ Lambda proxy integration<br>&emsp;+ Stages and deployments<br>- Review CORS and Cognito authentication | 11/11/2026 | 11/11/2026 | [API Gateway](https://000079.awsfcaj.com/)<br>[Amazon Cognito](https://000141.awsfcaj.com/) |
| Thu | - Explore WebSocket APIs<br>&emsp;+ Establish a two-way connection<br>&emsp;+ Routes and connection IDs<br>&emsp;+ Close a connection<br>- Compare REST and WebSocket updates | 12/11/2026 | 12/11/2026 | [WebSocket API](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-websocket-api.html)<br>[Serverless Chat](https://000117.awsfcaj.com/) |
| Fri | - Trace a chat application message<br>&emsp;+ Store connection information in DynamoDB<br>&emsp;+ Process messages with Lambda<br>&emsp;+ Deliver to the intended recipient<br>&emsp;+ Handle reconnections | 13/11/2026 | 13/11/2026 | [Serverless Chat](https://000117.awsfcaj.com/)<br>[Amazon DynamoDB](https://000060.awsfcaj.com/) |

### Week 7 outcomes

- Compared **synchronous and asynchronous processing** using a chat example
  - In synchronous processing, the caller waits for the operation to finish and return a result.
  - In asynchronous processing, the system can acknowledge acceptance and queue work for later processing.
  - When checking a message, I need to distinguish acceptance time from the time the recipient sees it.
- Understood the roles of **Amazon SQS** and **Amazon SNS**
  - **SQS** buffers messages for consumers to process as capacity becomes available.
  - **SNS** delivers notifications from a topic to subscribers such as email addresses or SQS queues.
  - One notification can reach multiple queues, allowing each function to work independently.
- Compared two **SQS queue types**
  - A **standard queue** supports high throughput. Messages can arrive more than once or out of order.
  - A **FIFO queue** preserves order within each message group and supports send deduplication.
- Learned how timing affects message processing
  - The **visibility timeout** temporarily hides a message after a consumer receives it.
  - If processing fails and the message remains in the queue, it can become visible again.
  - The **message retention period** limits how long the queue retains a message.
- Understood how **Lambda, SQS and a DLQ** handle failures
  - With an SQS integration, Lambda reads messages in batches and removes successfully processed messages.
  - When a message exceeds the configured receive limit, SQS can move it to a **dead-letter queue** for investigation.
  - Before retrying, I need to identify the cause and check whether an earlier attempt already saved the data.
- Followed a request through **Amazon API Gateway**
  - A **resource** defines the path. A **method** specifies an operation such as GET or POST.
  - With **Lambda proxy integration**, API Gateway passes request details to Lambda and receives the function response.
  - A **deployment** captures an API configuration. A **stage** exposes a deployed version to callers.
  - A **Cognito authorizer** checks user tokens. **CORS** controls when a browser may read a response from another origin.
- Distinguished **REST and WebSocket APIs** in a chat application
  - A client can use REST to load conversations or retrieve message history.
  - WebSocket maintains a two-way connection so the server can push new messages to an open inbox.
- Learned how to manage **WebSocket connections**
  - When a user connects, the application can store the **connection ID** with the user ID in DynamoDB.
  - Lambda looks up the recipient’s connection before sending data through API Gateway.
  - When users reopen the application, the system needs to record new connections and handle stale ones.
