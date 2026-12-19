---
title: "Week 10 Worklog"
date: 2026-11-30
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

**30 Nov – 5 Dec · Connecting to EC2 from Windows and exploring OmniInbox**

### Week 10 objectives

Try signing in to EC2 from Windows and learn how agents follow a conversation in OmniInbox.

### Weekly tasks

| Day | Task | Start date | Completion date | Reference |
| --- | --- | --- | --- | --- |
| Mon–Thu | Match the instance address, username and key file to the SSH command arguments. | 30 Nov 2026 | 3 Dec 2026 | [EC2](https://000004.awsfcaj.com/) |
| Fri | Organise my AWS Budgets, AWS Support and IAM notes for use during the lab. | 4 Dec 2026 | 4 Dec 2026 | [Cloud Journey](https://cloudjourney.awsfcaj.com/1-explore/) |
| Fri | Try SSH from PowerShell and inspect the permissions on the `.pem` file after OpenSSH rejects it. | 4 Dec 2026 | 4 Dec 2026 | [EC2](https://000004.awsfcaj.com/) |
| Sat | Consider how two agents looking at the same conversation can tell who is responsible for replying. | 5 Dec 2026 | 5 Dec 2026 | OmniInbox |

### Week 10 results

The last line in PowerShell said `Permission denied (publickey)`. An earlier warning explained that OpenSSH had ignored the key because another Windows group could read it. My first permissions change did not resolve the issue.

For OmniInbox, I considered a message that only appears after a refresh. I wanted to know when the system saved it and whether it sent a live update to the agent. I followed that path in [week 11](../1.11-week11/).

<details>
<summary><strong>Related Cloud Journey workshops</strong></summary>

- **Hands-on review** · [EC2](https://000004.awsfcaj.com/) · [Session Manager](https://000058.awsfcaj.com/) · [Serverless chat](https://000117.awsfcaj.com/)

</details>
