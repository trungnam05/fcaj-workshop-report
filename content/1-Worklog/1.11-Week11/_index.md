---
title: "Week 11 Worklog"
date: 2026-12-07
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Week 11 objectives

- Set up alerts to monitor message processing.
- Prepare checks for delayed, duplicated or missing messages on the Portal.

### Tasks for the week

| Day | Task | Start date | Completion date | References |
| --- | --- | --- | --- | --- |
| Mon | - Review message processing with the team<br>&emsp;+ Lambda functions to monitor<br>&emsp;+ Logs for each function<br>&emsp;+ Log retention | 07/12/2026 | 07/12/2026 | [CloudWatch Logs](https://000085.awsfcaj.com/2-cloudwatch-monitor/2-1-cloudwatch-log/) |
| Tue | - Set up CloudWatch and SNS monitoring<br>&emsp;+ Lambda log groups<br>&emsp;+ Notification topic<br>&emsp;+ Email subscription | 08/12/2026 | 08/12/2026 | [CloudWatch and SNS](https://000085.awsfcaj.com/2-cloudwatch-monitor/2-3-cloudwatch-alarm/) |
| Wed | - Review how to detect Normalizer failures<br>&emsp;+ Error log entry<br>&emsp;+ Filter pattern and error count<br>&emsp;+ Alarm condition | 09/12/2026 | 09/12/2026 | [CloudWatch Metric Filter](https://000008.awsfcaj.com/4-cloud-watch-logs/4.3-metric-filter/) |
| Thu | - Review failed message handling<br>&emsp;+ SQS retries<br>&emsp;+ Conditions for moving messages to the DLQ<br>&emsp;+ Queue metrics to watch | 10/12/2026 | 10/12/2026 | [Amazon SQS – DLQ](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html) |
| Fri | - Prepare test cases with the team<br>&emsp;+ Send and receive messages<br>&emsp;+ Resend the same message<br>&emsp;+ Reload a conversation after a disconnection | 11/12/2026 | 11/12/2026 | [WebSocket chat](https://docs.aws.amazon.com/apigateway/latest/developerguide/websocket-api-chat-app.html) |

### Week 11 outcomes

- Mapped each step to the relevant **log groups**
  - When a message fails to enter the system, I check the webhook ingestion logs.
  - When a queued message is missing from history, I check the **Normalizer** logs.
  - When a customer has not received a reply, I check outbound processing.
- Set up **Amazon SNS** email notifications
  - Created a topic for CloudWatch notifications and subscribed an email address.
  - Learned to check subscription status before testing an alert.
- Configured **CloudWatch** alerts for processing failures
  - The Normalizer can handle an exception and log it internally. The Lambda **Errors** metric alone may miss such failures.
  - I used a **metric filter** to count entries containing `[NORMALIZER_FAILURE]` and configured an alarm on that count.
  - When the count meets the threshold, CloudWatch changes the alarm state and sends a notification through SNS.
- Distinguished two situations that need **separate monitoring**
  - A single processing failure may be resolved on the next attempt.
  - A message in the **DLQ** needs investigation before retrying. The relevant metric is the number of visible messages in that queue.
- Agreed on checks for **conversation testing**
  - The content, channel and conversation should match the original message.
  - Resending the same request should produce only one visible message.
  - After a reload, message history should remain complete and in order.
