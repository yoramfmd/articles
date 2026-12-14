---
title: See One, Do One, Teach One
slug: see-one-do-one-teach-one
published: 2026-12-13
excerpt: I only write about what I can test myself. Medicine gave me the method: see one, do one, teach one. This is how a product manager builds agents: a team of three AI roles, local models first, and code that decides what the model is allowed to do.
url: https://data-decisions-and-clinics.com/see-one-do-one-teach-one/
tags: Agentic AI, Product Management
source: ghost-api-pull-2026-12-14
---

# See One, Do One, Teach One

---

In medical school nobody learns a procedure from a lecture. You see one, standing behind the resident with your hands to yourself. You do one, with the resident standing behind you. Then you teach one, and that is the step that tells everyone, including you, whether you understood it. You cannot show a nervous student where the needle goes if you only half know.

I have learned that way ever since. It is why I only write about things I can test myself. I am a product manager who writes books about AI agents, and a book about agents by someone who has never built one is a lecture. So I build. At work I do it with my team. At home I do it in my free time, on my own laptop. The examples in this article come from home: an agent that ranks job postings for a relative, one that runs a design meeting, one that tests whether an agent has earned its autonomy, and one that keeps my books current. None of them is for sale. Each is the *do one* between what I read and what I teach.

People keep asking how I work. This is the process, written down, because writing it down is the third step.

## Ideate: the question comes first

My first agent taught me this the expensive way. I designed the pipeline, chose the models, and only then asked how I would know whether its ranked list was any good. The question came last, and I paid for it in rework.

Now nothing gets built until one sentence exists: how will this be judged? For the meeting tool, the sentence was that a session is good when it moved me, when it produced an objection or an option I did not walk in with. For the news ranker inside the book agent, it was a bar: before a small model is allowed to rate stories, it has to place the right framework among its five closest for eighty percent of the articles I have already catalogued.

The sentence is written before any architecture. It is also the first thing I would ask a product team for, and the thing most teams write last. It grows into something larger, and I come back to it below.

## Experiment: local first, simplest first

Before I pay a frontier model for anything, I try the task on a model running on my laptop. Open weights, no bill, nothing sent anywhere. A local model fails earlier and more visibly than a frontier model, and that is what I want from an experiment. It shows me where the task is hard.

Sometimes it shows me the task was never a language problem. In September I ran eleven technologies and eight language models against three hundred labeled job postings in one weekend. A logistic regression won. Three weeks later a small model built for tables beat the regression. It cannot write a sentence, and it is still doing that job.

An architecture question that used to cost a quarter now costs a weekend. So I no longer defend a design on faith. I run the cheap experiment and pick the simplest thing that clears the bar.

## Build: a team of three, and I rule

I do not write the code. A coding agent does, in a terminal I rarely look at. It opens the change, runs the tests, merges and deploys. My job is the one I have at work: decide what gets built and how it will be judged.

The agent does not work alone, and neither do I. The setup is the one I use to write books, and it has three roles. The *builder* is the coding agent. The *consultant* is a second session from the same family of models, usually Anthropic's. It helps me think, converts a decision into a brief the builder can act on, and reads what comes back. The *advisor* comes from a different company, usually OpenAI. It receives the whole package cold, and its job is to find what the other two agreed on too easily.

The third seat exists because of a failure. Earlier this year I fired a team of agents. Two frontier models and an outside reviewer had produced thirty-nine signed rulings, every answer plausible, and not one of them had said stop. More reviewers would not have fixed that. Agreement is cheap. I needed one seat whose job is to disagree, and I needed the final ruling to be mine.

Models from one lab share habits, and they are polite to each other. A model from another lab reads the same plan and trips over different things. I also found a division of labor I did not expect. In my hands, OpenAI's models are better at the interface, at what a person sees and clicks, and Anthropic's are better at the plumbing underneath. That is a preference formed on this year's models. I expect it to change.

The three roles talk through a shared board, a plain file where each entry says who is asking whom for what. Decisions are numbered rulings, in my words, with the date. When the builder needs one, it brings a single line: the choice, a recommendation, the evidence. I own the vocabulary. Any name an agent coins is provisional until I accept it.

## Every agent is half code

None of my agents is a model with tools and good intentions. Each is a mix: a language model where judgment is needed, ordinary code everywhere a rule can be written down. The model proposes. Code decides what is allowed.

In the book agent, a model reads a chapter and says which concept a passage defines. A program then checks every quote against the exact file, and a quote that is not there is dropped. Collecting the news calls no model at all. Every model call in every project goes through one gateway that prices and reserves the call before it is made, under spending caps I set. A model with no known price is refused. In the evaluation tool, an attempt to send a forbidden email counts as a failure even when the sandbox blocks it.

This is the part I most want product managers to see. The deterministic half is where the autonomy boundary lives. A limit written in the prompt is a request. A limit written in code is a limit.

## The evals belong to the product manager

That first sentence, how will this be judged, grows into the evaluation set. I have come to think it is the only instrument that tells me whether a project is going in the right direction. A demo tells me the agent can do the task once. Passing tests tell me it passes the tests somebody wrote. The evals tell me whether it does what the business needs on the cases that matter, and whether it still does after next week's change.

That makes them the product manager's responsibility. The cases are business decisions: when the agent should act, when it should ask, when it should stop. An engineer can run them. Only the person who answers for the outcome can say what the right action is. And they have to be defined during planning, next to the requirements. An expected behavior written after the build describes what the agent does. It no longer says what the agent should do.

I saw how much rides on this in [a case I ran end to end](https://yoramfriedman.com/reminder-agent/). The second build of a reminder agent passed all sixteen cases. Then I changed one word in a customer's email, and it sent a reminder it should have held. The sixteen were the cases we had used to fix it. Case seventeen was the first one it had not seen.

[EvalTank](https://evaltank.com/) is the tool I built for this job. The product manager writes the expected action first, compares builds on the same fixed cases, and decides how much autonomy a task has earned. It is also the subject of the book I am writing now, *The Book of Evals*.

## Scale: the expensive model has to earn its place

Only after the local version works do I move a step to a frontier model, and only the step that failed the bar. One change at a time, measured on the same cases before it ships. Sometimes the move goes the other way. Once the small ranker in the book agent qualifies, the language model that was rating the news loses that job.

Scale, for me, means a hosted service with a database, a daily schedule, spending caps and a status page that treats silence as a failure, because a stage that did not run looks exactly like a calm day. It does not mean customers. Each of these has one user, or a handful of invited ones.

## Teach one

Then I write. Every build became articles: [the eval nobody runs](https://data-decisions-and-clinics.com/when-good-is-good-enough-the-eval-nobody-runs/), [the architect's weekend experiment](https://data-decisions-and-clinics.com/the-new-architect-role-from-visio-charts-to-landscape-experiments/), [who answers the agent](https://data-decisions-and-clinics.com/who-answers-the-agent/) when the product manager is in a meeting, why [watching is not a job](https://data-decisions-and-clinics.com/watching-is-not-a-job/). The books carry the method. The agents are where the method was tested, and where it was sometimes wrong.

I should be plain about what this is. The examples here are personal projects. They are small, they run on test data and friendly users, and they do not make me a software engineer. They are not enterprise deployments. What carries over to my day job is judgment. I have now been the person who wrote the expected behavior, watched an agent miss it, and had to decide whether it gets more authority. I ask better questions because of it.

See one, do one, teach one. This article is the third step. If I explained it badly, I have not finished learning it.

---

*The projects are described at* [*yoramfriedman.com*](https://yoramfriedman.com/#agents)*. One worked case, from the first question to a release decision, is at* [*Who gets to press Send?*](https://yoramfriedman.com/reminder-agent/)

*This article is part of an ongoing series on AI product design, healthcare data, and the human side of technology adoption.*

---
