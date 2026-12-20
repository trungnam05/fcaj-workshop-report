---
title: "Week 9 Worklog"
date: 2026-11-23
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Week 9 objectives

- Agree on user needs, key features and project scope with the team.
- Review the architecture and identify what to monitor when testing message delivery.

### Tasks for the week

| Day | Task | Start date | Completion date | References |
| --- | --- | --- | --- | --- |
| Mon | - Discuss the OmniInbox proposal<br>&emsp;+ Problems with managing multiple messaging channels<br>&emsp;+ Shared inbox features<br>- Agree on scope and responsibilities | 23/11/2026 | 23/11/2026 | [AWS Serverless Architecture](https://aws.amazon.com/architecture/serverless/) |
| Tue | - Review how staff use the application<br>&emsp;+ Sign in and view conversations<br>&emsp;+ Receive and reply to messages<br>&emsp;+ Review chat history<br>- Identify suitable AWS services | 24/11/2026 | 24/11/2026 | [AWS Architecture Center](https://aws.amazon.com/architecture/) |
| Wed | - Review the architecture with the team<br>&emsp;+ Incoming messages from each channel<br>&emsp;+ Message processing and storage<br>&emsp;+ Conversation updates on the Portal<br>- Identify where logs are needed | 25/11/2026 | 25/11/2026 | [AWS Architecture Icons](https://aws.amazon.com/architecture/icons/) |
| Thu | - Review the team estimate<br>&emsp;+ Expected user and message counts<br>&emsp;+ API traffic and log volume<br>&emsp;+ Monthly operating budget | 26/11/2026 | 26/11/2026 | [AWS Pricing Calculator](https://calculator.aws/) |
| Fri | - Discuss scenarios to test<br>&emsp;+ Duplicate messages<br>&emsp;+ Message processing failures<br>&emsp;+ Disconnections during a conversation<br>- Identify how to monitor each case | 27/11/2026 | 27/11/2026 | [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/) |

### Week 9 outcomes

- Agreed on **OmniInbox, a multichannel customer support system on AWS**, with the team
  - Staff can receive and answer messages in one inbox, reducing the risk of missing a conversation when switching channels.
  - The team chose **Telegram** as the live integration and simulated **Shopee, Zalo and WebChat** to test messages from multiple sources.
- Identified **my responsibilities** in the project
  - Monitor message processing and configure failure alerts.
  - Work with teammates to check message delivery and summarize test results.
  - Prepare demo material and write workshop instructions in Vietnamese and English.
- Understood why the team chose a **serverless architecture** with a queue
  - Separate Lambda functions handle ingestion, normalization and replies.
  - SQS buffers incoming messages so the application can accept new requests while earlier messages are being processed.
  - When a message fails, the team can examine the relevant step using logs and queue state.
- Traced the **message path** through the architecture
  - API Gateway receives the request and a Lambda function passes the message to SQS.
  - The **Normalizer** converts channel-specific payloads to a shared format for DynamoDB.
  - Online staff can receive new messages on the **Portal** through WebSocket.
  - When staff reopen a conversation, the REST API retrieves saved messages.
- Identified what to compare when **checking one message**
  - The channel, message ID and conversation ID identify the correct record.
  - Send time, API response time and display time help locate delays.
  - The number of copies in the conversation history helps reveal duplicates.
- Reviewed the **cost assumptions** for the team’s Sydney deployment
  - The estimate assumes two support staff and about 6,000 messages per month.
  - The proposal estimates **USD 8.45 per month** in infrastructure costs before tax.
  - For a proposed **USD 10 monthly budget**, the 80% and 100% alerts correspond to USD 8 and USD 10.
- Identified **test scenarios** with the team
  - When a message is sent again, check the inbox for duplicates.
  - After repeated failures, inspect the function logs and messages moved to the **DLQ**.
  - After a disconnection, reopen the conversation and compare the message history for missing items.
