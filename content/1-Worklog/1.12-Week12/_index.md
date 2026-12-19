---
title: "Week 12 Worklog"
date: 2026-12-14
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

**14 Dec – 19 Dec · Testing message flows, measuring latency and checking OmniInbox alerts**

### Week 12 objectives

Find out how far a message travels when processing fails. Compare the team’s test results with logs, emails and measurements from AWS Sydney.

### Weekly tasks

| Day | Task | Start date | Completion date | Reference |
| --- | --- | --- | --- | --- |
| Mon | Review both languages in Hugo and match CloudWatch and SNS screenshots to the monitoring outline. | 14 Dec 2026 | 14 Dec 2026 | Hugo · FCJ |
| Mon | Use the team’s two failure tests to check processing attempts, the dead-letter queue (DLQ) and notification times. | 14 Dec 2026 | 14 Dec 2026 | OmniInbox · 5.4.3 |
| Thu | Check the alarm for messages in the DLQ and record its initial state. | 17 Dec 2026 | 17 Dec 2026 | [SQS & SNS](https://000077.awsfcaj.com/) |
| Fri | Check REST and WebSocket access logs and complete the bilingual monitoring guide. | 18 Dec 2026 | 18 Dec 2026 | OmniInbox · 5.3.7 |
| Fri | Summarise the message flow tests and recalculate latency percentiles from the simulated WebChat data. | 18 Dec 2026 | 18 Dec 2026 | R1810 · R1812 |
| Sat | Match both alarm histories to emails and review the cleanup instructions and each team member’s responsibilities. | 19 Dec 2026 | 19 Dec 2026 | OmniInbox · 5.4, 5.6 |
| Sat | Edit a post about scheduling reports with EventBridge Scheduler and Lambda. | 19 Dec 2026 | 19 Dec 2026 | EventBridge Scheduler |

### Week 12 results

**Which alarm sent the emails?** In each test on 14 December, the message reached the DLQ after five failed processing attempts. I matched the two emails at 21:21 and 22:29 Vietnam time to the CloudWatch history for the normalizer alarm.

The separate DLQ alarm was created on 17 December. By 19 December, its history showed only a transition from `INSUFFICIENT_DATA` to `OK`. Email delivery for this alarm remains unverified.

**Team test results on 18 December**

| Run | Result | Scope |
| --- | --- | --- |
| R1812 | **17/17 Playwright tests passed** | 11 message flow scenarios using live Telegram and simulated WebChat, Shopee and Zalo channels. |
| R1810 | **20/20 messages reached the portal** | Simulated WebChat. Webhook p95 was 641.8 ms. The p95 time from sending to the portal receiving the event was 1,505 ms. |

For the WebChat retry, I matched the message identifier across the API response, WebSocket event and conversation history. The status changed from `FAILED` to `SENT` and the interface showed one message. In R1810, the timing ended when the portal received the event, before the browser rendered the message.

I compiled the monitoring and test results and prepared a draft demo video. For section 5.6, I documented the cleanup order and reviewed the list of owners. The review left the resources and test data in place.

<details>
<summary><strong>Related Cloud Journey workshops</strong></summary>

- **Pre-submission review** · [CloudWatch](https://000008.awsfcaj.com/) · [CloudWatch & X-Ray](https://000085.awsfcaj.com/) · [SQS & SNS](https://000083.awsfcaj.com/)
- **Programme** · [Learning tracks, projects and FAQ](https://cloudjourney.awsfcaj.com/8-fcjworkforce/)

</details>
