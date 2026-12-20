---
title: "Week 10 Worklog"
date: 2026-11-30
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 objectives

- Follow the team’s authentication and access control work for OmniInbox.
- Prepare test cases and identify what to record when a request fails.

### Tasks for the week

| Day | Task | Start date | Completion date | References |
| --- | --- | --- | --- | --- |
| Mon | - Review staff sign-in on the Portal<br>&emsp;+ Amazon Cognito user pool<br>&emsp;+ App client<br>&emsp;+ Session information | 30/11/2026 | 30/11/2026 | [Amazon Cognito](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools.html) |
| Tue | - Prepare sign-in checks<br>&emsp;+ Valid account<br>&emsp;+ Incorrect credentials<br>&emsp;+ Expired session | 01/12/2026 | 01/12/2026 | [Cognito sign-in](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-authentication-flow-methods.html) |
| Wed | - Review how the team manages application settings<br>&emsp;+ Parameters read by Lambda<br>&emsp;+ Parameter Store permissions<br>- Identify sensitive information to hide in screenshots | 02/12/2026 | 02/12/2026 | [SSM Parameter Store](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html) |
| Thu | - Match Lambda responsibilities to permissions<br>&emsp;+ Write CloudWatch logs<br>&emsp;+ Read SQS messages<br>&emsp;+ Store data in DynamoDB | 03/12/2026 | 03/12/2026 | [Lambda IAM role](https://docs.aws.amazon.com/lambda/latest/dg/lambda-intro-execution-role.html) |
| Fri | - Prepare a test record format<br>&emsp;+ Input data and steps<br>&emsp;+ Expected result<br>&emsp;+ System response and screenshots | 04/12/2026 | 04/12/2026 | [Testing serverless applications](https://docs.aws.amazon.com/lambda/latest/dg/testing-guide.html) |

### Week 10 outcomes

- Understood **staff authentication** in OmniInbox
  - Staff sign in to the Portal with accounts managed in **Amazon Cognito**.
  - After sign-in, the application uses a token to call protected APIs.
- Defined expected results for **sign-in scenarios**
  - Valid credentials allow staff to open the inbox and view conversations.
  - An incorrect password should produce an error and keep the user on the sign-in screen.
  - For an expired session, I need to check whether the application renews the session or asks the user to sign in again.
- Learned how the team protects **application settings**
  - Sensitive values such as Telegram credentials are managed in **Parameter Store**.
  - Screenshots should show configuration status while hiding sensitive values.
- Learned to check **IAM permissions** when a function fails
  - The ingestion function needs queue send permissions. The processing function needs queue read and database write permissions.
  - If logs are missing, I need to check whether the function ran and whether its execution role can write to CloudWatch Logs.
- Defined what to include in **test records**
  - Each case needs steps, expected behavior and actual behavior so teammates can repeat it.
  - For a failure, I record the time, visible error and request ID when available for log searches.
  - Mark a case as passed only after comparing the observed result with the expected behavior.
