---
title: I Have Never Reviewed a Line of Code
slug: i-have-never-reviewed-a-line-of-code
published: 2026-12-19
excerpt: Agents now write more code than people can read, and the industry is asking how to review faster. I have never been able to review code, so I had to find another way to know whether software does what I meant. Hospitals solved this long ago. Nobody re-examines every patient.
url: https://data-decisions-and-clinics.com/i-have-never-reviewed-a-line-of-code/
tags: Healthcare AI, Agentic AI, Product Management
source: ghost-api-pull-2026-12-19
---

---

I have never reviewed a line of code. I can't. I am a product manager and a physician, and for my whole career the people who could read the code stood between me and the product.

This year that became an advantage, because the people who can read it have run out of time.

## The queue

The numbers are in every year-end review. One report on more than eight million pull requests, summarized by Latent Space this week, found that changes written by agents waited more than five times longer for a reviewer than changes written by people, and that about a third of them were merged within thirty days, against more than four fifths for human work. Another found that as teams moved from low to high AI adoption, the time spent in review rose more than fourfold, and incidents per change rose with it.

These are vendor reports and I have not checked them. The direction is not in doubt. Writing got cheap and reading did not.

The industry's answer is to ask how to review faster. I think that is the wrong question.

## What review was for

Last week I wrote that the backlog was doing two jobs. It protected the developers from me, and it protected the product from me. Review is the same kind of thing.

Its first job was to catch defects. Its second job was to keep one person who understood the change besides its author. When the volume was human, one act did both.

At agent volume the first job cannot be done by reading, and pretending otherwise produces the thing every tired reviewer knows: a glance, a green tick, and a signature. I have a name for that from medicine. Oversight without understanding is sign-off.

## Nobody re-examines every patient

Hospitals met this problem long before software did. A senior physician is responsible for more patients than any person can examine. Nobody solves that by examining faster.

The hospital does three other things. It decides in advance what must be true for every patient, and checks those things without exception. It samples, on rounds, and looks hard at the ones it samples. And when something goes wrong it stops and reads that one case all the way through, with everyone in the room.

I build software the same way, because I had no choice.

Before anything is built I write down how the result will be judged, and the cases it has to pass. The agent does not write those cases and may not edit them. A check is evidence only when its source is independent of the thing it checks. An agent that grades its own homework will pass.

The limits that matter are in code, where the agent cannot argue with them. A limit written in a prompt is a request.

And when a case fails, I read the trace, the whole thing, with the people who can explain it to me. That is the only reading I do, and it is where I learn what the agent is like.

## What I cannot see

That takes care of the first job, or so I thought until this week.

Joseph Smarr, a software engineer with decades in the work, published an essay as he left Shopify for the team that builds one of the coding agents. He separates two kinds of quality. Outer quality is whether the software does what was asked. Inner quality is how it is built: whether a rule lives in one place or eleven, whether the same hard logic was written twice. He says the tests almost always pass after the first round, and that most of his effort goes to the part the tests never see.

He also describes what the agents are like. Fearless, persistent and quiet. An experienced engineer stops and sends up a flare when something is ambiguous or far more work than it should be. The agent plows on.

Then he writes the sentence that is about me. People who do not know the implementation, product managers among them, carry a picture of the system that assumes it is well built. When that stops being true, they can no longer tell what will be easy to change and what will break.

He is right, and I am the person he is describing. Everything I listed above checks outer quality. My cases can all pass while the inside of the product fills with duplicates I will never see. I only meet them later, on the day a small change breaks three things. He says he cannot do his job from the balcony. The balcony is where I stand.

So my method has a hole, and I would be dishonest to leave it out. Cases are necessary. They are not sufficient, and they are least sufficient for exactly the kind of decay that makes a product expensive a year from now.

## The job that is left

That leaves two jobs that reading used to do and my method does not.

One is inner quality. I cannot judge it, so I need it reported to me in terms I can act on. I want the flare Smarr describes, addressed to the product manager and written in product language: this change repeats a rule that already exists in eleven places. I can decide what to do with that sentence. I cannot decide anything about a diff.

The other is understanding. OpenAI's head of alignment wrote this month that human understanding should be an explicit goal, even at the price of slower progress, and admitted that the company is already struggling with models that produce verbose work which is harder to evaluate. Output is outrunning comprehension, and the people producing the most of it have noticed.

Somebody has to keep reading something: the sample, the failures, the parts where a mistake would be expensive. On a real product that somebody is an engineer, and nothing in this essay argues for fewer of them.

So I would stop asking how to review everything, and ask a question a hospital would recognize. What must be true every time, what do we sample, what do we read to the end when it goes wrong, and who tells the people on the balcony what they cannot see?

I have never reviewed a line of code. I have had to know, every time, what I would accept as proof. I now also have to know what my proof leaves out.

---

*This article is part of an ongoing series on AI product design, healthcare data, and the human side of technology adoption.*

---
