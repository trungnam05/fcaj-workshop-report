---
title: "Week 8 Worklog"
date: 2026-11-16
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Week 8 objectives

- Learn to monitor application behavior and send notifications when errors occur.
- Explore cost estimates, architecture reviews and infrastructure as code.

### Tasks for the week

| Day | Task | Start date | Completion date | References |
| --- | --- | --- | --- | --- |
| Mon | - Explore Amazon CloudWatch<br>&emsp;+ Metrics and dimensions<br>&emsp;+ Log groups and log streams<br>&emsp;+ Log retention<br>&emsp;+ Dashboards<br>- Review Lambda logs | 16/11/2026 | 16/11/2026 | [Amazon CloudWatch](https://000008.awsfcaj.com/)<br>[CloudWatch & X-Ray](https://000085.awsfcaj.com/) |
| Tue | - Review email alerts for errors<br>&emsp;+ Create a log metric filter<br>&emsp;+ Choose a threshold and evaluation period<br>&emsp;+ Configure a CloudWatch alarm<br>&emsp;+ Subscribe an email address to SNS | 17/11/2026 | 17/11/2026 | [Amazon CloudWatch](https://000008.awsfcaj.com/)<br>[SQS & SNS](https://000077.awsfcaj.com/) |
| Wed | - Review AWS cost planning and tracking<br>&emsp;+ Select a Region and services<br>&emsp;+ Estimate requests, storage and network traffic<br>&emsp;+ Build an AWS Pricing Calculator estimate<br>- Review budgets and actual spending | 18/11/2026 | 18/11/2026 | [AWS Pricing Calculator](https://calculator.aws/)<br>[AWS Budgets](https://000007.awsfcaj.com/) |
| Thu | - Study the AWS Well-Architected Framework<br>&emsp;+ Six pillars<br>&emsp;+ Failure recovery<br>&emsp;+ Performance and operating costs<br>- Review how AWS X-Ray traces requests across services | 19/11/2026 | 19/11/2026 | [Well-Architected](https://aws.amazon.com/architecture/well-architected/)<br>[CloudWatch & X-Ray](https://000085.awsfcaj.com/) |
| Fri | - Study infrastructure as code<br>&emsp;+ AWS CloudFormation<br>&emsp;+ AWS SAM<br>&emsp;+ AWS CDK with TypeScript<br>- Compare console deployment with infrastructure as code | 20/11/2026 | 20/11/2026 | [AWS CDK](https://docs.aws.amazon.com/cdk/v2/guide/home.html)<br>[AWS SAM](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/what-is-sam.html) |

### Week 8 outcomes

- Distinguished the types of information available in **Amazon CloudWatch**
  - **Metrics** show invocation counts, errors and execution times over an interval.
  - **Dimensions** help identify a particular resource, such as a Lambda function.
  - **Logs** capture processing details. When the error count rises, I can inspect logs from the same time.
  - A **dashboard** places charts side by side to compare request volume, errors and response time.
- Learned to investigate a single invocation in **CloudWatch Logs**
  - Select the function’s **log group** and narrow the time range.
  - Open a relevant **log stream** or search by request ID to find related entries.
  - Choose **log retention** based on how far back investigations need to go to limit storage costs.
- Understood how a **metric filter** turns log entries into a metric
  - Choose a phrase the application records for a specific failure.
  - Test the filter against both error and success entries to avoid false matches.
  - Each match can add one to the metric. The sum over a period gives the number of matching errors.
- Learned how **CloudWatch alarms and Amazon SNS** work together
  - Choose a metric, a threshold and the number of periods to evaluate.
  - **OK** means the metric is within the threshold. **ALARM** means the alert condition is met. **INSUFFICIENT_DATA** means there is too little data to evaluate it.
  - A state transition can trigger a notification to the configured **SNS topic**.
  - Recipients must confirm their subscriptions. I need to compare alarm history with the email that actually arrived.
- Learned to estimate a small application’s cost with **AWS Pricing Calculator**
  - For **Lambda**, estimate invocations, memory allocation and average duration.
  - For **API Gateway**, identify the API type and expected traffic.
  - For **CloudWatch Logs**, consider log ingestion volume and retention.
  - Comparing estimates for different user counts shows which service contributes most to a cost increase.
- Distinguished **cost estimates**, actual spending in **Cost Explorer** and spending thresholds in **AWS Budgets**.
- Understood the **six pillars of the AWS Well-Architected Framework**
  - **Operational excellence** covers detecting problems and improving operations.
  - **Security** covers data protection and access control.
  - **Reliability** addresses continuity and recovery after failure.
  - **Performance efficiency** matches resources to workload needs.
  - **Cost optimization** identifies unnecessary spending and opportunities to adjust usage.
  - **Sustainability** encourages efficient resource use and a lower environmental impact.
- Learned how **AWS X-Ray** breaks down a request by processing time. A slow step can guide which service logs to inspect first.
- Compared **infrastructure as code** tools
  - **CloudFormation** describes resources in YAML or JSON templates and manages related resources in a stack.
  - **AWS SAM** simplifies definitions of serverless resources such as functions and APIs.
  - **AWS CDK** lets developers describe infrastructure in TypeScript. Constructs are grouped into stacks and synthesized into CloudFormation templates.
- Learned the purpose of common **CDK CLI** commands
  - Use `cdk synth` to generate a CloudFormation template.
  - Use `cdk diff` to review proposed changes before deployment.
  - Use `cdk deploy` to deploy a stack to the selected AWS account.
