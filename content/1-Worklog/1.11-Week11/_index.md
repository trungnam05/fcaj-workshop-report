---
title: "Week 11 Worklog"
date: 2026-12-07
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

**7 Dec – 11 Dec · Setting up OmniInbox alerts and running Node.js with RDS**

### Week 11 objectives

Monitor the OmniInbox message normalizer in CloudWatch and connect the Node.js application to MySQL in my individual lab.

### Weekly tasks

| Day | Task | Start date | Completion date | Reference |
| --- | --- | --- | --- | --- |
| Tue | Run the interface with mock data and trace messages from the webhook through SQS to the normalizer Lambda. | 8 Dec 2026 | 8 Dec 2026 | OmniInbox |
| Tue | Check the Sydney log groups, create a metric filter for normalization failures and configure an alarm with SNS. | 8 Dec 2026 | 8 Dec 2026 | [CloudWatch](https://000008.awsfcaj.com/) |
| Wed | Inspect the security group after MobaXterm fails to connect, correct the rule and sign in over SSH. | 9 Dec 2026 | 9 Dec 2026 | [EC2](https://000004.awsfcaj.com/) |
| Wed | Check the MySQL endpoint and login, leave the `mysql>` prompt to run Linux commands and resolve a missing Node.js dependency. | 9 Dec 2026 | 9 Dec 2026 | [RDS](https://000005.awsfcaj.com/) |
| Thu–Fri | Review alarm states and how to match a failure log to an email notification. | 10 Dec 2026 | 11 Dec 2026 | [CloudWatch & X-Ray](https://000085.awsfcaj.com/) |

### Week 11 results

**OmniInbox monitoring.** In Sydney, I used the pattern `[NORMALIZER_FAILURE]` to count errors in the Lambda logs. I set the alarm threshold on `NormalizerFailures` to at least one error in five minutes and selected SNS for email notifications.

The screenshot showed `Insufficient data`. I checked the alarm history against the emails in [week 12](../1.12-week12/). The local interface used mock data, so I left delivery timing to the AWS tests.

**EC2–RDS lab**

| Symptom | Finding |
| --- | --- |
| EC2 was running but SSH failed | The security group only allowed MySQL traffic. I could sign in after correcting the rule. |
| Node.js could not load `libatomic.so.1` | After resolving the dependency, the app listened on port `5000` and connected to MySQL. |

I encountered RDS deletion protection after the lab. I could not confirm that the database had been deleted.

<details>
<summary><strong>Related Cloud Journey workshops</strong></summary>

- **Investigating failures** · [RDS](https://000005.awsfcaj.com/) · [SNS & SQS](https://000077.awsfcaj.com/) · [Serverless monitoring](https://000085.awsfcaj.com/) · [Document management](https://000140.awsfcaj.com/)

</details>
