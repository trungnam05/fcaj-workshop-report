---
title: "Blog 4"
date: 2026-12-19
weight: 4
chapter: false
pre: " <b> 3.4. </b> "
---

## Moving recurring jobs from crontab on EC2 to EventBridge Scheduler and AWS Lambda

**Posted by** Duong Trung Nam · [Read the original post on Facebook](https://www.facebook.com/groups/awsstudygroupfcj/posts/2376039456494346/)

Suppose an application emails a report at **8 a.m. every day**. With a single EC2 instance, a crontab entry is enough to schedule the job. What happens when the number of instances changes?

### Why might a report be sent three times?

Assume every EC2 instance has the same crontab entry. The application has no mechanism to catch up on missed runs or prevent duplicate emails.

| Situation at 8 a.m. | Outcome |
| --- | --- |
| One EC2 instance is running. | The report is sent once. |
| The only instance is restarting and comes back online at 8:05 a.m. | The application misses that morning’s scheduled run. |
| Auto Scaling increases the instance count from one to three before 8 a.m. | Each instance sends one email, so the recipient gets three identical copies. |

### Moving the schedule off EC2

I use Amazon EventBridge Scheduler to create a single schedule with the expression `cron(0 8 * * ? *)` and the time zone `Asia/Ho_Chi_Minh`. Scheduler invokes an AWS Lambda function to compile the data and email the report. Adding EC2 instances leaves the schedule unchanged.

![EventBridge Scheduler invokes Lambda to generate the daily report](/images/3-BlogsPosted/so-do-eventbridge-lambda.png)

### Why can a retry still produce a duplicate?

The email service might accept a request just before Lambda times out. If the function has yet to record the report as sent, a retry could send another email.

If the email service supports idempotency keys, Lambda can reuse the original key whenever it retries the same email. This lets the service recognize a request it has already processed and avoid sending another copy.
