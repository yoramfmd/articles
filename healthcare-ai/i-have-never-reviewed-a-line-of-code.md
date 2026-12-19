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

## The job that is left

That takes care of the first job. The second one is harder, and I do not think anyone has solved it.

OpenAI's head of alignment wrote this month that human understanding should be an explicit goal, even at the price of slower progress, and admitted that the company is already struggling with models that produce verbose work which is harder to evaluate. I read that as the same confession from the other end of the industry. Output is outrunning comprehension, and the people producing the most of it have noticed.

Cases tell me the software does what I asked. They do not tell me that anyone still understands how. For that, somebody has to keep reading something: the sample, the failures, the parts where a mistake would be expensive.

So I would stop asking how to review everything, and ask a question a hospital would recognize. What must be true every time, what do we sample, and what do we read to the end when it goes wrong?

I have never reviewed a line of code. I have had to know, every time, what I would accept as proof.

---

*This article is part of an ongoing series on AI product design, healthcare data, and the human side of technology adoption.*

---
