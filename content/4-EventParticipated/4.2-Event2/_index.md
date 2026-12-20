---
title: "Event 2"
date: 2026-12-12
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

## Event report “Cloud Mastery x FCAJ – CloudOps”

### Purpose of the event

FPT University and First Cloud AI Journey held this workshop on 12 December 2026 on the 26th floor of Bitexco Financial Tower. Four sessions covered the work of cloud operations engineers, from preparing a release to responding to incidents that affect users.

### Speakers

| Speaker | Organization | Topic |
| --- | --- | --- |
| Duy Khánh | NAB | From Secure Code to Safe Release |
| Phuc Khang | FCAJ | Build, Heal, Break |
| Lê Lực and Duy Khiêm | LPC Co., Ltd and STYL Solutions | VPC Peering & Transit Gateway |
| Đỗ Hoàng Hiếu | LPC Co., Ltd | Collapse or Survive |

### Session highlights

#### From writing code to releasing a feature

Duy Khánh showed how developers use Snyk to spot security issues early. He then compared rolling deployments, which replace running instances in stages, with blue/green deployments, which switch between two environments, and canary releases, which initially expose a new version to a small share of users.

What stood out to me was the distinction between deploying code and making a feature available. A feature flag lets a team enable a feature for a small group, monitor feedback, and decide whether to expand access.

#### Testing recovery

The *Build, Heal, Break* session introduced temporary environments for individual pull requests. In one example, AWS Fault Injection Service (AWS FIS) stopped a running Amazon ECS task. The remaining tasks continued serving requests while ECS started a replacement.

To evaluate this experiment, I would first record how the service normally behaves, predict what should happen when a task stops, and select metrics that would let me check my prediction.

#### Connecting VPCs in a banking system

Lê Lực and Duy Khiêm used a mobile banking application that calls a payments service in a separate VPC. Even with an active VPC peering connection, a request can fail if only one side has a route to the other.

With two VPCs, I could trace the request and response through their respective route tables. For larger networks spanning multiple AWS accounts, the speakers showed how Transit Gateway can centralize connectivity.

#### When an Availability Zone fails

Đỗ Hoàng Hiếu described how users can experience errors even when an application spans multiple Availability Zones (AZs). In a *gray failure*, some requests may slow down or fail while health checks continue to pass.

The session also covered keeping enough capacity available in the remaining AZs and using ARC Zonal Shift to direct traffic away from an affected zone.

### What I learned

- Decide in advance which signals should trigger a pause or rollback during a release.
- When troubleshooting VPC connectivity, check the routes on both sides and the destination service’s security group.
- Review error rates and response times alongside server health to understand the impact on users.

### Applying what I learned

When deploying a new version, I will compare response times and error rates before and after the update. If I notice unusual changes, I will check the system logs to investigate the cause and assess the impact on users.

### My experience

The VPC peering example was especially relevant to my AWS labs. Seeing the two route tables side by side made it clear why I need to check the return path even when the request reaches the right service.

My favorite part of the workshop was **“Đồng lòng diệt Boss”**, a quiz at the end of the workshop. The other students and I worked together to defeat the boss by answering questions about the four sessions. I was delighted to learn that I had **finished in the top five** and won a prize from the organizers.

{{< event-photo src="cloudops-trung-nam.jpg" width="800" caption="Receiving our prizes after “Đồng lòng diệt Boss” at Cloud Mastery x FCAJ on 12 December 2026." >}}
