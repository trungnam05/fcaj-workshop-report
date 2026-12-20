---
title: "Week 11 Worklog"
date: 2026-12-07
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Week 11 Objectives

- Understand how to monitor message normalizer errors in CloudWatch and receive alerts through SNS.
- Learn how to troubleshoot SSH and connect a Node.js application on EC2 to MySQL on Amazon RDS.

### Tasks for the Week

| Day | Task | Planned start | Planned finish | Reference |
| --- | --- | --- | --- | --- |
| Mon | - Trace the OmniInbox inbound message flow<br> + Webhook and Ingest Lambda<br> + SQS queue and Normalizer Lambda<br>- Identify the log group to inspect on failure | 7 Dec 2026 | 7 Dec 2026 | [AWS Lambda](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html) |
| Tue | - Configure the CloudWatch alarm for Normalizer<br> + Metric filter for [NORMALIZER_FAILURE]<br> + Threshold of one or more failures in five minutes<br>- Select the SNS topic for email notifications | 8 Dec 2026 | 8 Dec 2026 | [CloudWatch](https://000008.awsfcaj.com/) |
| Wed | - Connect a Node.js application to Amazon RDS<br> + Connect to EC2 using MobaXterm<br> + Resolve the missing libatomic.so.1 dependency<br> + Verify the MySQL connection | 9 Dec 2026 | 9 Dec 2026 | [RDS](https://000005.awsfcaj.com/) |
| Thu | - Compare two EC2 connection issues<br> + Private key permissions on Windows<br> + A security group allowing only the MySQL port<br>- Distinguish SSH authentication from network connectivity | 10 Dec 2026 | 10 Dec 2026 | [Amazon EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/TroubleshootingInstancesConnecting.html) |
| Fri | - Document EC2 application checks<br> + Node.js listening on port 5000<br> + MySQL endpoint and credentials<br> + Successful RDS connection message | 11 Dec 2026 | 11 Dec 2026 | [Amazon RDS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ConnectToInstance.html) |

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
