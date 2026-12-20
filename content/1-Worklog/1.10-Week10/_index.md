---
title: "Week 10 Worklog"
date: 2026-11-30
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 Objectives

- Learn how to connect to Amazon EC2 over SSH from PowerShell and troubleshoot rejected keys.
- Get familiar with how agents receive and manage conversations in OmniInbox.

### Tasks for the Week

| Day | Task | Planned start | Planned finish | Reference |
| --- | --- | --- | --- | --- |
| Mon | - Review AWS Budgets<br> + Monthly cost budget<br> + Alert thresholds and notification recipients | 30 Nov 2026 | 30 Nov 2026 | [AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html) |
| Tue | - Organise troubleshooting references<br> + Service troubleshooting guides<br> + AWS Support channels | 1 Dec 2026 | 1 Dec 2026 | [AWS Support](https://docs.aws.amazon.com/awssupport/latest/user/getting-started.html) |
| Wed | - Review IAM permissions<br> + Actions and resources in a policy<br>- Review possible causes of an access denial | 2 Dec 2026 | 2 Dec 2026 | [IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/troubleshoot_access-denied.html) |
| Thu | - Prepare to connect to EC2 from Windows<br> + Host address and username<br> + Private key file (.pem)<br> + SSH port in the security group | 3 Dec 2026 | 3 Dec 2026 | [Amazon EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/connect-linux-inst-ssh.html) |
| Fri | - Attempt to sign in to EC2 from PowerShell<br> + Permission denied (publickey) error<br> + Warning about other users having read access to the key<br>- Check permissions on the .pem file | 4 Dec 2026 | 4 Dec 2026 | [EC2](https://000004.awsfcaj.com/) |

### Week 10 Results

- Organised my **AWS Budgets, AWS Support and IAM** notes for use during the labs.
- Identified why OpenSSH ignored the `.pem` key file on Windows.
  - PowerShell reported `Permission denied (publickey)`. An earlier warning showed that another Windows group could read the private key.
  - OpenSSH still rejected the key after the first permissions change. The successful session is recorded in [week 11](../1.11-week11/).
- Started exploring **OmniInbox** around 5 December and identified two cases to check in the agent interface.
  - Two agents viewing the same conversation need to see who is responsible for the reply.
  - When a customer sends a message, the live update and the saved conversation history both need checking.
