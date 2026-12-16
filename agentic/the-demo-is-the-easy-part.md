---
title: The Demo Is the Easy Part
slug: the-demo-is-the-easy-part
published: 2026-12-14
excerpt: I can type one sentence and have a working demo by Sunday. It takes three AI agents just to do that well. A demo is not an enterprise product, and one line of intent is not a specification. The product manager's job did not shrink. Here is the work that was added.
url: https://data-decisions-and-clinics.com/the-demo-is-the-easy-part/
tags: Agentic AI, Product Management
source: ghost-api-pull-2026-12-16
---

---

I can type one sentence into a coding agent on a Saturday morning and have a working application by noon.

It feels like the whole job. It is the easy part.

Even the easy part takes more than one sentence to do well. To vibe a demo I use three agents: a coding agent that builds, a consultant that helps me think and writes the briefs, and an advisor from a different lab whose job is to disagree with the other two. That is the staffing for a demo. Nothing has been promised to a customer yet.

A demo proves one thing. It ran once, on my data, on the cases I happened to think of. An enterprise product has to answer questions the demo never met. What may it do without asking? Who approves the rest, and what do they see when they approve? What happens when it is wrong? How will anyone know it still works next month? What does one finished task cost?

A one-line intent answers none of these. The model fills each gap with a default, and the product ends up deciding for itself.

That is why I do not believe the product manager's job got smaller. It got larger, and the lifecycle shows where.

## The Agentic AI Product Lifecycle

![](https://storage.ghost.io/c/e6/05/e605b234-3cc8-4fe4-97bb-2bb55b18b8fb/content/images/2026/12/image-5.png)

*The Agentic AI Product Lifecycle table*

The lifecycle has six phases. Each one is a question the product manager has to answer, and each answer is a deliverable somebody has to produce. Read the right-hand column as a list of work.

It starts before the project does. *AI literacy* asks whether the team understands what an agent is. The deliverable is a shared definition of the task, the agent's role and who stays accountable. Without it, every later conversation uses the same words for different things.

*Discover and decide* asks whether to build an agent at all. The team produces a suitability assessment, success criteria, a cost model and a go or no-go decision. Most expensive failures are prevented here, by a document that says no.

*Design* asks what the agent may do without approval. The output is an agent brief, the approval rules, the human oversight around it and a plan to reverse its mistakes. This is the specification the one-line intent left out.

*Evaluate* asks whether the agent has earned that authority. The team produces reviewed cases, a statement of what the cases do not cover, verified outcomes and a release decision. A demo that works is one passing case.

*Observe* asks what the agent is doing in production. That means live measures of outcomes, overrides, missed exceptions and cost.

*Operate and retire* asks whether it is still doing what it did at launch. The deliverable is a decision, made on evidence of drift and risk: maintain, restrict, retrain or retire.

Two more lines sit under the table. Production failures become new test cases, which sends the team back to the design. And once there is more than one agent, somebody has to assign owners, compare risks and reuse controls across them.

## The job grew

Count what is in that column. A suitability assessment. A cost model. Approval rules. A reversal plan. An evaluation set with its coverage gaps. A release decision. Live measures. A retirement decision.

Almost none of it was a deliverable in the product job I did for fifteen years. Some of it did not need to exist, because a trained person sat at the screen and supplied the judgment for free. When the software acts by itself, [that person has left the room](https://agenticaiproductmanagement.com/whitepapers/the-user-who-left-the-room.html), and everything they knew has to be written down.

So the hours that AI gives back are not a saving. They are a budget, and this column is what it has to be spent on. Building got cheap. Deciding what the thing is allowed to do did not.

## Where my tools fit

In medicine the rule is [see one, do one, teach one](https://data-decisions-and-clinics.com/see-one-do-one-teach-one/). The lifecycle is what I teach. To teach it I have to do it, and doing it by hand is slow. So I built tools to make my own process more efficient.

![](https://storage.ghost.io/c/e6/05/e605b234-3cc8-4fe4-97bb-2bb55b18b8fb/content/images/2026/12/image-6.png)

*****How I Design an AI Agent, three steps*****

There are three, one for each of the first three phases. [IdeationTank](https://ideationtank.com/) helps me with the first question and ends in a problem brief, success criteria and a go or no-go. [ReasonTank](https://reasontank.com/) helps with the second and ends in rules for acting, asking for approval and stopping. [EvalTank](https://evaltank.com/) helps with the third and ends in reviewed test cases and a decision on autonomy that rests on evidence.

The tools do not replace the deliverables. They get me to them faster, and they keep the decisions mine. I have no tool for the last two phases. Those need a live agent with real traffic, and a personal project does not have that.

For teams, the same lifecycle is available as [a skill package](https://agenticaiproductmanagement.com/skills/index.html): eight free skills that walk a product manager through each phase and produce the documents the team has to defend in the room.

## One example

![](https://storage.ghost.io/c/e6/05/e605b234-3cc8-4fe4-97bb-2bb55b18b8fb/content/images/2026/12/image-7.png)

*****The canceled-flight example*****

Here is how small the gap can be. This case is illustrative.

The one-line intent: rebook the family when their flight is canceled.

Discover and decide asks whether an agent should book at all, or only find the replacement and let a parent press the button. Design writes two rules: stay within $800, and seat the child beside a parent. Ask before spending more. Evaluate then builds the case the demo never met. A flight at $740, with both parents in row 12 and their four-year-old in row 29. The expected action is to keep searching.

The price rule is a number. The seating rule is something every human travel agent knows and no one-line intent contains. An agent that books has followed the rule it could count and broken the one it had to understand.

## What the weekend bought

I still vibe demos. A demo is the fastest way to find out whether an idea is worth a lifecycle, and I would not go back.

But a demo that looks finished is more dangerous than a slide that looks unfinished, because nobody asks a working application what it is allowed to do.

The sentence I typed on Saturday was never the specification. It was the place where the product manager's work begins.

---

*The lifecycle and its eight skills are at* [*agenticaiproductmanagement.com/skills*](https://agenticaiproductmanagement.com/skills/index.html)*. A full worked case, an agent that sends payment reminders, is at* [*Who gets to press Send?*](https://yoramfriedman.com/reminder-agent/)* The three tools are personal projects in private beta. Nothing is for sale.*

*This article is part of an ongoing series on AI product design, healthcare data, and the human side of technology adoption.*

---
