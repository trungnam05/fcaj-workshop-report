---
title: "Week 11 Worklog"
date: 2026-12-07
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Week 11 Objectives

- Monitor message normalizer failures with CloudWatch and SNS.
- Resolve the SSH issue and run the Node.js application on EC2 with MySQL.

### Tasks for the Week

| Day | Task | Start date | Completion date | Reference |
| --- | --- | --- | --- | --- |
| Mon | Trace an inbound message from the webhook through SQS to Lambda and identify where to look for failures. | 7 Dec 2026 | 7 Dec 2026 | [AWS Lambda](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html) |
| Tue | Configure a CloudWatch alarm with SNS notifications for OmniInbox message normalization failures. | 8 Dec 2026 | 8 Dec 2026 | [CloudWatch](https://000008.awsfcaj.com/) |
| Wed | Resolve connectivity issues to run the Node.js application on EC2 with MySQL on RDS. | 9 Dec 2026 | 9 Dec 2026 | [RDS](https://000005.awsfcaj.com/) |
| Thu | Contrast the private key permission error with the connectivity issue caused by a security group allowing only MySQL. | 10 Dec 2026 | 10 Dec 2026 | [Amazon EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/TroubleshootingInstancesConnecting.html) |
| Fri | Document how to verify the MySQL connection separately from Node.js startup on EC2. | 11 Dec 2026 | 11 Dec 2026 | [Amazon RDS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ConnectToInstance.html) |

*Dates estimated from weekly notes (Mon, Thu, Fri).*

### Week 11 Results

- Traced incoming **OmniInbox** messages from the webhook through SQS to the normalizer Lambda.
- Configured an **Amazon CloudWatch** alarm in the Sydney Region (`ap-southeast-2`).
  - Created a metric filter for `[NORMALIZER_FAILURE]` in the normalizer logs.
  - Set the threshold for `NormalizerFailures` to **at least one error in five minutes** and selected Amazon SNS for notifications.
  - The initial alarm state was `Insufficient data`. The email verification appears in [week 12](../1.12-week12/).
- Completed the application connectivity steps of the **EC2 and RDS** lab.
  - Found that the EC2 security group only allowed MySQL traffic. After correcting the rule, I signed in over SSH using MobaXterm.
  - Checked the endpoint and MySQL login and resolved the missing `libatomic.so.1` dependency at Node.js startup.
  - The application **listened on port 5000** and **connected successfully to MySQL on RDS**.
