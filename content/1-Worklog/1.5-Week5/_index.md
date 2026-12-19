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

<table class="study-week">
<thead><tr><th scope="col">Day</th><th scope="col">Task</th><th scope="col">From</th><th scope="col">To</th><th scope="col">Reference</th></tr></thead>
<tbody>
<tr><td rowspan="5">Mon–Fri</td><td>Trace a browser request through CloudFront to S3.</td><td rowspan="5">26 Oct 2026</td><td rowspan="5">30 Oct 2026</td><td><a href="https://000094.awsfcaj.com/">CloudFront &amp; S3</a></td></tr>
<tr><td>Review how rules filter incoming web requests.</td><td><a href="https://000026.awsfcaj.com/">AWS WAF</a></td></tr>
<tr><td>Review bucket and object access controls.</td><td><a href="https://000069.awsfcaj.com/">S3 Security</a></td></tr>
<tr><td>Review DynamoDB tables, primary keys and secondary indexes.</td><td><a href="https://000060.awsfcaj.com/">DynamoDB</a></td></tr>
<tr><td>Compare reading from a cache with reading from the original data source.</td><td><a href="https://000061.awsfcaj.com/">ElastiCache</a></td></tr>
</tbody>
</table>

### Week 5 Results

- Traced a static file request through **Amazon CloudFront**.
  - The browser sends a request to CloudFront. A valid cached copy can be served immediately.
  - On a cache miss, CloudFront retrieves the file from S3 and returns it to the user.
- Distinguished **AWS WAF** rules for web requests from **S3** policies for data access.
- Explained how **DynamoDB** organises and retrieves data.
  - A table contains items, each made up of attributes.
  - The primary key uniquely identifies an item. A secondary index supports queries using another key.
- Identified how **ElastiCache** reduces repeated reads and why cached values need refreshing when the source changes.
