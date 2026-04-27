# AWS Certified Solutions Architect – Professional (SAP-C02)
---

## Resources

| Resource | Purpose |
|---|---|
| [Udemy – SAP-C02 Course](https://www.udemy.com/course/aws-certified-solutions-architect-professional-training/) | Primary video content |
| [Tutorials Dojo Practice Exams](https://tutorialsdojo.com) | Section-based + timed mock exams |
| [Ernyoke SAP-C02 Notes](https://github.com/Ernyoke/certified-aws-solutions-architect-professional) | Quick reference notes per topic |

---

## Study approach

### The daily loop

Every single day follows this sequence — no exceptions:

```
Watch Udemy video → Tutorials Dojo Section-Based questions → Read every explanation → Design scenario
```

Do not move to the next topic until you have done all four steps for the current one.

---

## What to keep in mind while watching videos

### Ask these four questions for every service

- **When would I NOT use this?** — The exam gives you two plausible options. Knowing what a service does is not enough. Knowing when to reject it is what separates a pass from a high score.
- **What does this replace or compete with?** — Every AWS service exists because something before it was insufficient. Understanding that gap is understanding the service.
- **What breaks this?** — Every architecture has a failure mode. When the video shows a solution, ask: what is the single point of failure? What happens if this AZ goes down?
- **What does this cost at scale?** — A solution that works is not the same as a solution that is cost-optimal. The exam tests both.

### How to take notes

Never pause just to copy bullet points. Let the concept land first. Then pause and write it in your own words. If you cannot write it in your own words, you do not own it yet.

Draw it, even badly. A VPC with subnets and route tables drawn on paper sticks better than reading about it three times.

---

## The four-axis mental model

Run this on every architecture decision — in videos, in practice questions, in real life:

| Axis | Question to ask |
|---|---|
| **Cost** | What does this choice cost at scale? |
| **Resilience** | What is the RTO/RPO? What survives an AZ failure? A region failure? |
| **Operational burden** | Who manages this? Is it serverless or do you patch it? |
| **Latency / Performance** | Where does the data live relative to the compute? |

When a video presents a solution, score it on all four. When they present an alternative, score that too. The delta between the two scores is the tradeoff — and tradeoffs are what the exam and real architecture are made of.

---

## Domain-specific things to watch for

### Networking
Always answer three questions:
1. Who initiates the connection?
2. Which direction does traffic flow?
3. Where does DNS resolve?

These three questions expose 80% of networking design errors.

### Security
Always ask: where is the policy attached?  
IAM policy, resource policy, SCP, permission boundary — they interact. Knowing which one wins in which situation is everything.  
Key rule: **SCPs + permission boundaries must both allow an action for it to succeed.**

### Databases
Always map the access pattern first — read-heavy, write-heavy, key-value lookups, complex queries. The access pattern determines the database, not the other way around.

### Migrations
Always identify:
- What is legacy and what is the constraint (bandwidth, downtime window, data volume)?
- What does the end state need to look like?

The 7Rs only make sense in the context of those constraints.

---

## How to use Tutorials Dojo correctly

### The 3-bucket system for every question

| Bucket | What it means | What to do |
|---|---|---|
| Confident and correct | You knew it | Move on |
| Correct but unsure why | Dangerous — you will guess wrong next time | Read the full explanation |
| Wrong | Reasoning gap | Read why each wrong option is wrong, not just the right answer |

**The explanation is the product, not the score.** Every wrong answer has a reasoning gap. Find the gap, write it in one sentence. That sentence is what you review during revision week.

### Which mode to use when

| Mode | When to use |
|---|---|
| Section-Based | During the 9-day content phase — one domain per day's topics |
| Review Mode | Revision week — for domains you scored lowest in |
| Timed Mode (6 sets) | Revision week only — strict 180-minute timer |
| Randomized Test | After revision week if you want extra reps |
| Flashcards | 5 minutes every morning before studying |

---

## The mindset that separates good architects from great ones

After every major topic ask yourself:

> "If a startup asked me to build this from scratch with a $0 managed-service budget, how would I do it? And what does AWS give me that removes that burden?"

That delta — the problem AWS solved — is the service's reason for existing. Once you know the reason, you never forget the service.

---

## Revision week (separate from the 9-day content phase)

Before revision week starts, write one line per domain on the specific *decision* you kept getting confused on. Not topics, not services — the exact decision point.

That list is your revision week's starting point.

Revision week structure:
- Timed Mode sets 1–6 (one per day, strict timer)
- Review Mode on weakest domain after each mock
- Flashcards daily
- Scenario design sessions to stress-test any rebuilt understanding

---

## Progress tracker

| Day | Date | Udemy Sections | TD Section | Scenario Done |
|---|---|---|---|---|
| 1 | May 2 | S2, S3 | Org Complexity | [ ] |
| 2 | May 3 | S4, S5 | Org Complexity | [ ] |
| 3 | May 4 | S6, S7 | New Solutions | [ ] |
| 4 | May 5 | S8, S9 | New Solutions | [ ] |
| 5 | May 6 | S10, S11 | New Solutions | [ ] |
| 6 | May 7 | S12, S13 | New Solutions | [ ] |
| 7 | May 8 | S14, S15, S16 | Migration | [ ] |
| 8 | May 9 | S17, S18 | Continuous Improvement | [ ] |
| 9 | May 10 | S19, S20 | Weakest domain | [ ] |

---

> "Passing the exam is a byproduct. The real target is becoming someone who can look at any business problem and immediately start decomposing it into the right architecture decisions."
