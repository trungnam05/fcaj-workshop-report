---
title: "Week 8 Worklog"
date: 2026-11-16
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Week 8 Objectives

- Get familiar with the architecture of the First Cloud Journey serverless chat application.
- Explore how CloudWatch and X-Ray help explain slow responses.

### Tasks for the Week

| Day | Task | Planned start | Planned finish | Reference |
| --- | --- | --- | --- | --- |
| Mon | - Explore the Serverless Chat architecture<br> + Host frontend files on Amazon S3<br> + Deliver content through CloudFront | 16 Nov 2026 | 16 Nov 2026 | [Serverless chat](https://000117.awsfcaj.com/) |
| Tue | - Study how users access the chat application<br> + Sign in through Cognito<br> + Send a request to API Gateway | 17 Nov 2026 | 17 Nov 2026 | [Serverless chat](https://000117.awsfcaj.com/) |
| Wed | - Trace how conversation history loads<br> + Lambda receives the request from API Gateway<br> + Read conversation data from DynamoDB | 18 Nov 2026 | 18 Nov 2026 | [Serverless chat](https://000117.awsfcaj.com/) |
| Thu | - Compare CloudWatch metrics and logs<br> + Identify when a metric changes<br> + Find request logs in the same time window | 19 Nov 2026 | 19 Nov 2026 | [CloudWatch & X-Ray](https://000085.awsfcaj.com/) |
| Fri | - Learn to read an AWS X-Ray trace<br> + Service call order<br> + Response time for each step | 20 Nov 2026 | 20 Nov 2026 | [CloudWatch & X-Ray](https://000085.awsfcaj.com/) |

### Week 8 Results

- Mapped the components of the **Serverless Chat** workshop.
  - CloudFront serves the frontend from a private S3 bucket. Cognito manages users and sign-in.
  - API Gateway receives browser requests. Lambda handles them and accesses conversation data in DynamoDB.
- Distinguished three sources of information when investigating a failed request.
  - **CloudWatch Metrics** shows when a metric changed and by how much.
  - **CloudWatch Logs** records details of individual executions.
  - **AWS X-Ray** shows the stages of a request and the time spent in each.
