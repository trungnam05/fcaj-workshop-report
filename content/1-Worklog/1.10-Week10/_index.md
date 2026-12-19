---
title: "Week 10 Worklog"
date: 2026-11-30
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 Objectives

- Attempt an EC2 connection from PowerShell and diagnose why SSH rejects the key.
- Understand how agents receive and manage conversations in OmniInbox.

### Tasks for the Week

| Day | Task | Start date | Completion date | Reference |
| --- | --- | --- | --- | --- |
| Fri | Organise my AWS Budgets, AWS Support and IAM notes for use during the lab. | 4 Dec 2026 | 4 Dec 2026 | [Cloud Journey](https://cloudjourney.awsfcaj.com/1-explore/) |
| Fri | Try SSH from PowerShell and inspect the permissions on the `.pem` file after OpenSSH rejects it. | 4 Dec 2026 | 4 Dec 2026 | [EC2](https://000004.awsfcaj.com/) |
| Sat | Consider how two agents looking at the same conversation can tell who is responsible for replying. | ~5 Dec 2026 | ~5 Dec 2026 | OmniInbox |

### Week 10 Results

- Organised my **AWS Budgets, AWS Support and IAM** notes for use during the labs.
- Identified why OpenSSH ignored the `.pem` key file on Windows.
  - PowerShell reported `Permission denied (publickey)`. An earlier warning showed that another Windows group could read the private key.
  - OpenSSH still rejected the key after the first permissions change. The successful session is recorded in [week 11](../1.11-week11/).
- Started exploring **OmniInbox** around 5 December and identified two cases to check in the agent interface.
  - Two agents viewing the same conversation need to see who is responsible for the reply.
  - When a customer sends a message, the live update and the saved conversation history both need checking.
