---
title: "Week 12 Worklog"
date: 2026-12-14
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

### Week 12 objectives

- Check message delivery with the team and compare results with logs and alert emails.
- Summarize the tests, review delivery times and complete the workshop instructions.

### Tasks for the week

| Day | Task | Start date | Completion date | References |
| --- | --- | --- | --- | --- |
| Mon | - Check Normalizer alerts<br>&emsp;+ CloudWatch alarm history<br>&emsp;+ Email notifications<br>&emsp;+ Retry results | 14/12/2026 | 14/12/2026 | [CloudWatch Alarms](https://000008.awsfcaj.com/5-cloud-watch-alarm/) |
| Tue | - Review API Gateway access logs<br>&emsp;+ REST API requests<br>&emsp;+ WebSocket connections | 15/12/2026 | 15/12/2026 | [REST API Logs](https://docs.aws.amazon.com/apigateway/latest/developerguide/set-up-access-logging.html)<br>[WebSocket API Logs](https://docs.aws.amazon.com/apigateway/latest/developerguide/websocket-api-logging.html) |
| Wed | - Check conversations on the Portal with the team<br>&emsp;+ Message content and order<br>&emsp;+ History after refreshing the page | 16/12/2026 | 16/12/2026 | [Testing the chat app](https://000117.awsfcaj.com/6-identity/6.5-results/) |
| Thu | - Set up the DLQ alarm<br>&emsp;+ Visible message count<br>&emsp;+ Alarm condition and SNS notification | 17/12/2026 | 17/12/2026 | [DLQ alarms](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/dead-letter-queues-alarms-cloudwatch.html) |
| Fri | - Compile test results and prepare documentation<br>&emsp;+ WebChat delivery times<br>&emsp;+ Screenshots and demo material<br>&emsp;+ Resource cleanup steps | 18/12/2026 | 18/12/2026 | [AWS resource management](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/checklistforunwantedcharges.html) |

### Week 12 outcomes

- Matched **two Normalizer alert emails** on 14 December to CloudWatch alarm history.
- Compiled **message flow test results** from 18 December
  - The team passed **17 of 17 tests** covering 11 scenarios on the tested version.
  - My teammates and I checked message content, display order and conversation history after refreshing the page.
- Distinguished two points in **WebChat delivery timing**
  - The API response confirms acceptance. The display time shows when a staff member can read the message.
  - In a separate run with **20 simulated WebChat messages**, all 20 appeared on the Portal.
- Completed **workshop instructions** in Vietnamese and English
  - I organized screenshots to show monitoring setup, alert checks and how to compare results.
  - I prepared demo material and listed resources to check before cleanup.
