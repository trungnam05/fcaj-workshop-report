---
title: "Event 3"
date: 2026-12-19
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

## Event report “The Software Factory”

### Purpose of the event

On 19 December 2026, I attended *The Software Factory*, a workshop organized by AWS FCAJ and DurrowJones at the AWS office in Ho Chi Minh City. The session, *From Coding Agents towards the Software Factory*, explored a central question. When AI can write most of the code, what work remains for software engineers?

### Speakers

| Speaker | Role | Organization |
| --- | --- | --- |
| Anurag (Anu) | CEO | DurrowJones |
| Nguyễn Hoài Nhân | AI Engineering Lead | DurrowJones |

### Session highlights

#### Giving a coding agent a task

One slide compared two ways to ask an agent to fix a checkout feature. A request to “improve checkout” leaves the agent without a clear stopping point. With an existing test suite, a developer can ask the agent to fix a bug, run the tests, inspect the results, and stop when all tests in scope pass.

I learned to define the stopping condition and provide the context the agent needs for that specific task.

#### Five trade-offs in AI-assisted development

The speakers discussed five questions that can help teams decide how much work to delegate to an agent.

| Trade-off | Question to consider |
| --- | --- |
| Speed and quality | How much time will the next change take if the generated code is hard to maintain? |
| Autonomy and control | Which actions require human approval? |
| Generation and verification | Who will independently check the result? |
| Capability and safety | What access does the agent need to complete the task? |
| Productivity and learning | How will junior engineers learn to recognize mistakes if AI handles all the practice? |

#### The DurrowJones development process

In the Software Factory model presented at the workshop, people define requirements and test scenarios. Each agent works in an isolated environment. Automated checks catch changes that fail to meet requirements before a person reviews them. Business representatives also approve the result before release.

#### A partial refund

A customer returns an item with a list price of **USD 20**. With a 10% discount, the customer paid **USD 18**. In the speakers’ example, all 12 tests passed, yet they covered only two of the four acceptance criteria. The application still calculated the refund using the list price, returning USD 2 too much.

### What I learned

- **Systems thinking.** A single refund can affect payments, inventory, the transaction ledger, and customer notifications.
- **Engineering judgment.** I need to match each acceptance criterion to test data. A count of passing tests cannot tell me which scenarios are missing.
- **System ownership.** When handing over a feature, I should document what shipped, the reasons behind key decisions, and how to respond to incidents.

### Applying what I learned

Before asking AI to help implement a feature, I plan to write a few examples with specific inputs and expected results. For the refund feature, I would also check what happens when a customer clicks the refund button twice. Even if the system receives two requests, it should record only one refund for that transaction.

### My experience

The question that stayed with me was how to keep learning to program while using AI. If I only look at the final result, I can miss why a program behaves incorrectly. In the refund example, calculating the amount the customer actually paid made the error easy to spot even though all the tests passed. I want to keep doing this kind of independent check in future assignments.

{{< event-photo src="software-factory-trung-nam.jpg" width="480" caption="At The Software Factory workshop on 19 December 2026." >}}
