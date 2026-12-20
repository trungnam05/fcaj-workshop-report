---
title: "Week 5 Worklog"
date: 2026-10-26
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Week 5 objectives

- Study how CloudFront delivers S3 content and how AWS WAF filters requests.
- Compare database services and learn how to organize and query data in DynamoDB.

### Tasks for the week

| Day | Task | Start date | Completion date | References |
| --- | --- | --- | --- | --- |
| Mon | - Explore Amazon CloudFront<br>&emsp;+ Distributions and origins<br>&emsp;+ Edge locations and caching<br>&emsp;+ Cache behaviors<br>- Review S3 access through Origin Access Control | 26/10/2026 | 26/10/2026 | [Amazon CloudFront](https://000094.awsfcaj.com/)<br>[S3 Security](https://000069.awsfcaj.com/) |
| Tue | - Study AWS WAF protection<br>&emsp;+ Web ACLs and rule priority<br>&emsp;+ AWS Managed Rules<br>&emsp;+ IP sets and rate-based rules<br>- Review how WAF works with CloudFront | 27/10/2026 | 27/10/2026 | [AWS WAF](https://000026.awsfcaj.com/)<br>[Amazon CloudFront](https://000094.awsfcaj.com/) |
| Wed | - Compare database services<br>&emsp;+ Amazon RDS and Amazon Aurora<br>&emsp;+ Amazon DynamoDB<br>&emsp;+ Amazon ElastiCache<br>- Review EC2 application access to RDS | 28/10/2026 | 28/10/2026 | [Amazon RDS](https://000005.awsfcaj.com/)<br>[Amazon DynamoDB](https://000060.awsfcaj.com/) |
| Thu | - Explore DynamoDB data modeling<br>&emsp;+ Tables, items and attributes<br>&emsp;+ Partition and sort keys<br>&emsp;+ Global secondary indexes<br>- Compare on-demand and provisioned capacity | 29/10/2026 | 29/10/2026 | [Amazon DynamoDB](https://000060.awsfcaj.com/) |
| Fri | - Review how Lambda reads and writes data<br>&emsp;+ Create, read, update and delete operations<br>&emsp;+ Query and Scan<br>&emsp;+ Conditional writes<br>&emsp;+ Time to Live (TTL) | 30/10/2026 | 30/10/2026 | [Amazon DynamoDB](https://000060.awsfcaj.com/)<br>[AWS Lambda](https://000078.awsfcaj.com/) |

### Week 5 outcomes

- Understood how **Amazon CloudFront** delivers a website
  - A **distribution** holds delivery settings. An **origin**, such as an S3 bucket, supplies the original content.
  - When a user requests an image, CloudFront checks the **edge location** for a valid copy before looking further upstream.
  - A **cache behavior** applies caching settings by path. Images and API requests can use different settings.
- Learned to restrict **Amazon S3** access behind CloudFront
  - **Origin Access Control (OAC)** lets CloudFront sign requests to S3.
  - With a suitable bucket policy, viewers can access content through CloudFront while the bucket stays private.
- Identified the roles of **AWS WAF** components
  - A **web ACL** groups rules for inspecting requests to an application.
  - **AWS Managed Rules** provides predefined rule groups to identify suspicious requests.
  - An **IP set** groups addresses for use in a rule.
  - A **rate-based rule** helps limit excessive requests over a time window.
- Compared services for storing and retrieving data
  - **RDS and Aurora** suit related tables such as customers, orders and products.
  - **DynamoDB** supports key-value and document data. I need to identify common lookups before choosing table keys.
  - **ElastiCache** keeps frequently used data in memory to reduce repeated database queries.
- Identified what an **EC2** application needs to reach **RDS**, including the endpoint, port, database credentials and security group rules.
- Understood **DynamoDB** data modeling through a chat history example
  - Each message is an **item** with **attributes** such as its text and sender.
  - A conversation ID can serve as a **partition key** to group messages.
  - A **sort key** combining time and message ID orders messages and distinguishes simultaneous sends.
  - A **global secondary index** supports another lookup key, such as a sender ID.
- Compared **DynamoDB** capacity modes
  - **On-demand** charges per read and write request and suits unpredictable traffic.
  - **Provisioned** lets the application specify expected read and write capacity.
- Learned to choose data operations
  - **GetItem** retrieves one record by its full primary key. **Query** finds records with a given partition key value.
  - **Scan** reads through a table or index and can be costly for large datasets.
  - A **conditional write** can add a message only when its key does not already exist.
  - **TTL** marks an expiration time so DynamoDB can remove old items later.
