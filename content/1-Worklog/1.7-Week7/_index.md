---
title: "Week 7 Worklog"
date: 2026-11-09
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

**9 Nov – 13 Nov · Processing events with Lambda, SQS and SNS**

### Week 7 objectives

Follow an order through several services and distinguish request acceptance from notification delivery.

### Weekly tasks

*Reading and review dates are approximate.*

| Day | Task | Start date | Completion date | Reference |
| --- | --- | --- | --- | --- |
| Mon | Review how extracting one feature from a monolith affects its data. | 9 Nov 2026 | 9 Nov 2026 | [DevAx](https://000050.awsfcaj.com/) |
| Tue | Compare an hourly GPU idea with a small web application, including idle time between demos. | 10 Nov 2026 | 10 Nov 2026 | [AWS Free Tier](https://000001.awsfcaj.com/) |
| Wed | Trace a Book Store request from the browser through API Gateway to Lambda. | 11 Nov 2026 | 11 Nov 2026 | [API Gateway](https://000079.awsfcaj.com/) |
| Thu | Review how the example queues an order and notifies subscribers. | 12 Nov 2026 | 12 Nov 2026 | [SQS & SNS](https://000083.awsfcaj.com/) |
| Fri | Look up where to find logs for each step when a notification is missing. | 13 Nov 2026 | 13 Nov 2026 | [CloudWatch & X-Ray](https://000085.awsfcaj.com/) |

### Week 7 results

An accepted order may still be waiting for processing. I used two questions to read the Book Store diagram.

| Question | Where to look |
| --- | --- |
| Where is the work waiting? | The SQS queue and its consumer |
| Who receives updates? | The SNS topic and its subscriptions |

For the final project, I preferred a web application where we could demonstrate both a successful request and a failure partway through processing.

<details>
<summary><strong>Related Cloud Journey workshops</strong></summary>

- **DevAx** · [Monolith](https://000050.awsfcaj.com/) · [CI/CD](https://000051.awsfcaj.com/) · [Microservices](https://000052.awsfcaj.com/) · [Data workflows](https://000053.awsfcaj.com/) · [Events](https://000054.awsfcaj.com/) · [SPA authentication](https://000055.awsfcaj.com/) · [AI integration](https://000056.awsfcaj.com/)
- **Book Store** · [Lambda](https://000078.awsfcaj.com/) · [Frontend](https://000079.awsfcaj.com/) · [SAM](https://000080.awsfcaj.com/) · [Cognito](https://000081.awsfcaj.com/) · [DNS & SSL](https://000082.awsfcaj.com/) · [SQS & SNS](https://000083.awsfcaj.com/) · [CI/CD](https://000084.awsfcaj.com/) · [Monitoring](https://000085.awsfcaj.com/) · [AppSync](https://000086.awsfcaj.com/)

</details>
