---
title: "Week 5 Worklog"
date: 2026-10-26
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

**26 Oct – 30 Oct · Content delivery and application data**

### Week 5 objectives

Use a shop page to distinguish cacheable content from data that changes with each transaction.

### Weekly tasks

*Reading and review dates are approximate.*

| Day | Task | Start date | Completion date | Reference |
| --- | --- | --- | --- | --- |
| Mon | Trace an image request from the browser through CloudFront to S3 on a cache miss. | 26 Oct 2026 | 26 Oct 2026 | [CloudFront](https://000094.awsfcaj.com/) |
| Tue | Review web request filtering and restrictions on direct bucket access. | 27 Oct 2026 | 27 Oct 2026 | [AWS WAF](https://000026.awsfcaj.com/) |
| Wed | Compare order data in a relational table and in DynamoDB. | 28 Oct 2026 | 28 Oct 2026 | [RDS](https://000005.awsfcaj.com/) |
| Thu | Compare a lookup by key with reading multiple items. | 29 Oct 2026 | 29 Oct 2026 | [DynamoDB](https://000060.awsfcaj.com/) |
| Fri | Review when a cached copy of frequently requested data can become stale. | 30 Oct 2026 | 30 Oct 2026 | [ElastiCache](https://000061.awsfcaj.com/) |

### Week 5 results

Many visitors request the same product image. CloudFront can serve a cached copy near them, reducing repeated requests to S3.

Stock changes with every purchase. If two customers try to buy the last item, the application needs to check availability when recording the order. The count on the page may already be stale.

<details>
<summary><strong>Related Cloud Journey workshops</strong></summary>

- **Data and delivery** · [DynamoDB](https://000060.awsfcaj.com/) · [ElastiCache](https://000061.awsfcaj.com/) · [AWS Networking](https://000092.awsfcaj.com/) · [CloudFront](https://000094.awsfcaj.com/) · [CloudFront](https://000130.awsfcaj.com/)
- **Recovery and connectivity** · [AWS Backup](https://000013.awsfcaj.com/) · [VPC Peering](https://000019.awsfcaj.com/) · [Transit Gateway](https://000020.awsfcaj.com/) · [SQS & SNS](https://000077.awsfcaj.com/)

</details>
