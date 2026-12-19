---
title: "Week 5 Worklog"
date: 2026-10-26
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Week 5 Objectives

- Trace how CloudFront delivers static content from Amazon S3.
- Compare data organisation in DynamoDB with in-memory caching in ElastiCache.

### Tasks for the Week

| Day | Task | Start date | Completion date | Reference |
| --- | --- | --- | --- | --- |
| Mon | Trace a browser request through CloudFront to S3. | 26 Oct 2026 | 26 Oct 2026 | [CloudFront & S3](https://000094.awsfcaj.com/) |
| Tue | Review how rules filter incoming web requests. | 27 Oct 2026 | 27 Oct 2026 | [AWS WAF](https://000026.awsfcaj.com/) |
| Wed | Review bucket and object access controls. | 28 Oct 2026 | 28 Oct 2026 | [S3 Security](https://000069.awsfcaj.com/) |
| Thu | Review DynamoDB tables, primary keys and secondary indexes. | 29 Oct 2026 | 29 Oct 2026 | [DynamoDB](https://000060.awsfcaj.com/) |
| Fri | Compare reading from a cache with reading from the original data source. | 30 Oct 2026 | 30 Oct 2026 | [ElastiCache](https://000061.awsfcaj.com/) |

*The daily dates are estimates based on the weekly study schedule.*

### Week 5 Results

- Traced a static file request through **Amazon CloudFront**.
  - The browser sends a request to CloudFront. A valid cached copy can be served immediately.
  - On a cache miss, CloudFront retrieves the file from S3 and returns it to the user.
- Distinguished **AWS WAF** rules for web requests from **S3** policies for data access.
- Explained how **DynamoDB** organises and retrieves data.
  - A table contains items, each made up of attributes.
  - The primary key uniquely identifies an item. A secondary index supports queries using another key.
- Identified how **ElastiCache** reduces repeated reads and why cached values need refreshing when the source changes.
