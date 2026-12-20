---
title: "Week 12 Worklog"
date: 2026-12-14
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

### Week 12 Objectives

- Understand how to verify message flows against application logs, CloudWatch alarm history and SNS emails.
- Learn how to summarise REST and WebSocket performance measurements for the OmniInbox workshop.

### Weekly Tasks

| Day | Task | Planned start | Planned finish | Reference |
| --- | --- | --- | --- | --- |
| Mon | - Review the team’s two failure tests<br> + Processing attempts before the message reached the DLQ<br> + Normalizer alarm transition times<br>- Match CloudWatch history to both SNS emails | 14 Dec 2026 | 14 Dec 2026 | [Amazon SQS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html) |
| Tue | - Read REST API access logs<br> + Request method and resource path<br> + HTTP status code<br> + Response and integration latency | 15 Dec 2026 | 15 Dec 2026 | [API Gateway](https://docs.aws.amazon.com/apigateway/latest/developerguide/set-up-logging.html) |
| Wed | - Read WebSocket API access logs<br> + Route key and event type<br> + Status code when posting to a connection<br>- Match the POST to @connections with its log entry | 16 Dec 2026 | 16 Dec 2026 | [API Gateway](https://docs.aws.amazon.com/apigateway/latest/developerguide/websocket-api-logging.html) |
| Thu | - Configure an alarm for omni-inbound-dlq<br> + ApproximateNumberOfMessagesVisible metric<br> + Threshold of one or more visible messages in one minute<br>- Check the initial alarm state | 17 Dec 2026 | 17 Dec 2026 | [SQS & SNS](https://000077.awsfcaj.com/) |
| Fri | - Compile OmniInbox test results<br> + R1812 passed all 17 Playwright tests<br> + R1810 delivered all 20 WebChat messages<br>- Compare REST and WebSocket latency for each message | 18 Dec 2026 | 18 Dec 2026 | [R1810](../../evidence/5-4-4-manual-2026-12-18-R1810-matched.csv) · [R1812](../../evidence/5-4-1-manual-2026-12-18-R1812-final.csv) |
| Sat | - Test the DLQ alarm by sending one WebChat message directly to the DLQ<br> + Monitor the ALARM state in CloudWatch<br> + Check the Amazon SNS email notification<br>- Redrive the message to the inbound queue<br> + Verify the message in DynamoDB and confirm that the alarm returns to OK | 19 Dec 2026 | 19 Dec 2026 | [DLQ · UTC](../../evidence/5-4-3-dlq-20261219.csv) |

### Week 12 Results

- Completed the bilingual **OmniInbox monitoring guide** in section 5.3.7, covering Lambda logs, REST and WebSocket access logs, metric filters, CloudWatch alarms and SNS notifications.
- Matched **two failure tests on 14 December** with CloudWatch history and email notifications.
  - Each message went through five failed processing attempts before reaching the dead-letter queue (DLQ).
  - Both emails, at **21:21 and 22:29** Vietnam time, matched the message normalizer alarm.
- Compiled the team’s 18 December message flow results. **All 17 Playwright tests passed in R1812**, covering 11 scenarios.
  - The team tested live Telegram and three simulated channels, WebChat, Shopee and Zalo.
  - In the WebChat retry case, the API response, WebSocket event and conversation history shared the same message ID. The status changed from `FAILED` to `SENT` and the interface showed one message.
- Verified the **R1810** performance measurements for simulated WebChat in Sydney.
  - The portal received **all 20 messages**. The 95th percentile (p95) for the webhook response was **641.8 ms**.
  - The p95 time from sending to the portal receiving the WebSocket event was **1,505 ms**. The measurement ended before the browser rendered the message.
- Prepared a draft demo video and reviewed the resource cleanup instructions in section 5.6. The review left resources and test data in place.
- Edited an article about scheduling reports with **EventBridge Scheduler and AWS Lambda**.
- On 19 December, I sent one synthetic WebChat message directly to the DLQ. The alarm entered `ALARM` at 19:41:06 and I received the SNS email. After redriving the message to the inbound queue, I verified that DynamoDB held exactly one message. The alarm returned to `OK` at 19:47:06 (UTC+7).
