---
title: "Week 12 Worklog"
date: 2026-12-14
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

### Week 12 Objectives

- Compare message flow test results with application logs and alarm emails.
- Compile performance measurements and prepare the assigned sections of the team workshop.

### Weekly Tasks

| Day | Task | Start date | Completion date | Reference |
| --- | --- | --- | --- | --- |
| Mon | Review both languages in Hugo and match CloudWatch and SNS screenshots to the monitoring outline. | 14 Dec 2026 | 14 Dec 2026 | Hugo · FCJ |
| Mon | The team tests two message failures and records delivery to the dead-letter queue (DLQ). | 14 Dec 2026 | 14 Dec 2026 | OmniInbox · 5.4.3 |
| Thu | Check the alarm for messages in the DLQ and record its initial state. | 17 Dec 2026 | 17 Dec 2026 | [SQS & SNS](https://000077.awsfcaj.com/) |
| Fri | Check REST and WebSocket access logs and complete the bilingual monitoring guide. | 18 Dec 2026 | 18 Dec 2026 | OmniInbox · 5.3.7 |
| Fri | Summarise the message flow tests and recalculate latency percentiles from the simulated WebChat data. | 18 Dec 2026 | 18 Dec 2026 | R1810 · R1812 |
| Sat | Match both alarm histories to emails and review the cleanup instructions and each team member’s responsibilities. | 19 Dec 2026 | 19 Dec 2026 | OmniInbox · 5.4, 5.6 |
| Sat | Edit a post about scheduling reports with EventBridge Scheduler and Lambda. | 19 Dec 2026 | 19 Dec 2026 | EventBridge Scheduler |

### Week 12 Results

- Completed the bilingual **OmniInbox monitoring guide** in section 5.3.7, covering Lambda logs, REST and WebSocket access logs, metric filters, CloudWatch alarms and SNS notifications.
- Matched **two failure tests on 14 December** with CloudWatch history and email notifications.
  - Each message went through five failed processing attempts before reaching the dead-letter queue (DLQ).
  - Both emails, at **21:21 and 22:29** Vietnam time, matched the message normalizer alarm.
  - The separate DLQ alarm was created on 17 December. By 19 December, its history showed only a transition from `INSUFFICIENT_DATA` to `OK`. Email delivery for this alarm remains unverified.
- Compiled the team’s 18 December message flow results. **All 17 Playwright tests passed in R1812**, covering 11 scenarios.
  - The team tested live Telegram and three simulated channels, WebChat, Shopee and Zalo.
  - In the WebChat retry case, the API response, WebSocket event and conversation history shared the same message ID. The status changed from `FAILED` to `SENT` and the interface showed one message.
- Verified the **R1810** performance measurements for simulated WebChat in Sydney.
  - The portal received **all 20 messages**. The 95th percentile (p95) for the webhook response was **641.8 ms**.
  - The p95 time from sending to the portal receiving the WebSocket event was **1,505 ms**. The measurement ended before the browser rendered the message.
- Prepared a draft demo video and reviewed the resource cleanup instructions in section 5.6. The review left resources and test data in place.
- Edited an article about scheduling reports with **EventBridge Scheduler and AWS Lambda**.
