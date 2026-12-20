---
title: "Week 5 Worklog"
date: 2026-10-26
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Week 5 Objectives

- Explore how CloudFront delivers static content from Amazon S3.
- Understand how to choose DynamoDB keys based on query patterns.

### Tasks for the Week

| Day | Task | Planned start | Planned finish | Reference |
| --- | --- | --- | --- | --- |
| Mon | - Explore Amazon CloudFront<br> + Content Delivery Network (CDN)<br> + Distribution and origin<br> + Cache Behavior<br> + Origin Access Control (OAC)<br>- Study how CloudFront works with Amazon S3 | 26 Oct 2026 | 26 Oct 2026 | [CloudFront & S3](https://000094.awsfcaj.com/) |
| Tue | - Explore AWS WAF<br> + Web ACLs and rules<br> + HTTP request matching criteria<br> + Allow, Block and Count actions | 27 Oct 2026 | 27 Oct 2026 | [AWS WAF](https://000026.awsfcaj.com/) |
| Wed | - Review access controls for S3 content<br> + Block Public Access<br> + Bucket Policy<br>- Compare direct S3 access with access through CloudFront | 28 Oct 2026 | 28 Oct 2026 | [S3 Security](https://000069.awsfcaj.com/) |
| Thu | - Explore Amazon DynamoDB<br> + Tables, items and attributes<br> + Partition and sort keys | 29 Oct 2026 | 29 Oct 2026 | [DynamoDB](https://000060.awsfcaj.com/) |
| Fri | - Study DynamoDB queries<br> + Retrieve an item by primary key<br> + Query an alternate key through a secondary index | 30 Oct 2026 | 30 Oct 2026 | [DynamoDB](https://000060.awsfcaj.com/) |

### Week 5 Results

- Traced a static file request through **Amazon CloudFront**.
  - The browser sends a request to CloudFront. A valid cached copy can be served immediately.
  - On a cache miss, CloudFront retrieves the file from S3 and returns it to the user.
- Distinguished **AWS WAF** rules for web requests from **S3** policies for data access.
- Explained how **DynamoDB** organises and retrieves data.
  - A table contains items, each made up of attributes.
  - The primary key uniquely identifies an item. A secondary index supports queries using another key.
