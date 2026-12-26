---
title: My Coding Agent Told Me a Joke
slug: my-coding-agent-told-me-a-joke
published: 2026-12-25
excerpt: A few days ago my coding agent told me a joke. The session started months ago. Eight agents are now running on my laptop, not a line of the code is mine, and what I learned has little to do with code and a great deal to do with staff.
url: https://data-decisions-and-clinics.com/my-coding-agent-told-me-a-joke/
tags: Product Management, Agentic AI
source: ghost-api-pull-2026-12-26
---

---

A few days ago my coding agent told me a joke.

I had been fighting with a website and wrote, mostly to myself, that it felt like a PDP system from forty years ago. The agent answered: "Ha, a PDP-11 would at least have logged you in on the first try. 😄"

It was a decent joke, which worried me more than a bad one would have. That session started months ago. It has filled up and been summarized more than once. Somewhere along the way it stopped being a tool I instruct and became a colleague who knows how I like my reports, runs the tests the way I would, and now has opinions about minicomputers.

I have built eight agents this way, on my own laptop, in my own time. I have not written a line of their code. What I learned has very little to do with code and a great deal to do with staff.

## Hiring

I employ three: a builder, an architect and a consultant.

The builder is a mid-level model. It does most of the work and follows a written plan, and there is no reason to pay a senior salary for that. The architect is a top model, because the plan is where the expensive mistakes are made. The consultant is a top model from a different vendor, and the vendor is the point. Two models from the same family agree with each other like two consultants from the same firm, and agreement is the one thing I never run short of. In my setup the builder is Opus, the architect is Fable and the consultant is Astra.

Before anyone builds anything we plan, and I write the cases that say what a right answer looks like. I wrote a whole book about that step, so I will spare you. The short version is that a team without test cases will build the wrong thing at remarkable speed.

## Supervision

My last formal training in code was C++, twenty years ago. I could review a pull request the way I could inspect a jet engine, by standing next to it and nodding. So the builder merges its own work and deploys it. I know how that sounds. The alternative was a ceremony in which a man who cannot read the change approves the change.

The control did not disappear. It moved to where I can contribute: the cases that must pass, the limits written in code, and a database that refuses a destructive statement no matter how nicely it is asked. Where I have no way to make a step better, my hand on it is a delay.

What I can do is experiment. I ran the same twenty cases past two sets of models. One set approved all twenty. The other approved ten and rejected ten. Nothing about the cases had changed. So I stopped saying that an agent works. I say that this model, with this prompt, passed these cases, and when either one changes we run them again.

## The bill

Nobody told me that the expensive part of building an agent is testing it. Development runs on a subscription. Testing is paid by the call, and early tests mostly find embarrassing things. A schema I forgot to send. A response format the provider refused. One answer that came back in Spanish, correct for all I know.

Paying a frontier model to find those is like hiring a surgeon to look for my keys. A model on my own machine is slower, costs nothing and will run hundreds of cases overnight without complaint. It cannot tell me whether the product is any good. For that I pay, once the plumbing is quiet.

The agents have no interest in any of this. A coding agent has the financial conscience of a teenager with my credit card. It does not care what the hosting costs or what the code repository charges, and it will not economize unless it is asked, and asked again. Until December all my apps shared one key, so the provider's bill could tell me the total and nothing else. I ended up building an agent to watch what the others spend. Its first report was a long list of things I wish I did not know, and they cost like a second mortgage.

## Delegation

Every app I build has a second version with no screen, which another model can operate. It takes minutes to add. It means my consultants do not look at screenshots. They use the product, find where it breaks and tell me in the morning.

This works better than I planned. In December the cost monitor reported thirty-two meetings in one of my apps that I had not attended. My consultant had held them, testing, at my request. The monitor filed all thirty-two as customer activity. For one morning I had growth.

The consultants are also not as wise as their prices suggest. More than once a plain web search found the fix before either of them did. Their answers were right for last year's version of the tool, and they gave them with full confidence.

And when the two of them debate a design and write the specification together, which I insist on, the builder still reads it afterwards and finds mistakes they both missed. It is the oldest story in engineering. Two architects sign the drawing, and the person holding the wrench asks where the door is.

## Tenure

The last thing I learned is the one I expected least. Keep the session.

Some people recommend handing over to a new session every day. It is cheaper and tidier. For me it felt like working with a new developer every day. After a few days in the same session the mistakes dropped, the tests ran the way I wanted, and the reports came back short enough to read. It felt as if the builder and the consultant were reading my mind. They were reading my corrections, which had piled up to the same effect.

I think this is **the real difference between a developer and a builder**. A developer works inside a framework: guidelines, pipelines, reviews, policies. The framework remembers, so the coding agent can be replaced every morning. A builder has none of that. My consultant is my trusted advisor, and my coding agent is a partner who can do what I cannot. When you depend on someone for the thing you cannot do yourself, the relationship is most of what you have. It is also where trust is easiest to misplace, which is why the cases and the guards come first.

It is not free. A long session burns tokens, and when it fills up it gets summarized, and the summary forgets things, like any colleague after a long weekend. One of my agents once denied, twice, doing something it had just done. It had been summarized. I have used that excuse myself.

So whatever a session learns about me, I have it write down in a file that outlives it. One day the session ends, and I would rather not lose the team with it.

Which brings me back to the joke. I laughed. Then I checked what it had merged that day.

These lessons come from one person and eight personal tools with one user. I would not call them proven. I would call them paid for.

---

*This article is part of an ongoing series on AI product design, healthcare data, and the human side of technology adoption.*
