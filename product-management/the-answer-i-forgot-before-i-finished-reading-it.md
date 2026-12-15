---
title: The Answer I Forgot Before I Finished Reading It
slug: the-answer-i-forgot-before-i-finished-reading-it
published: 2026-12-13
excerpt: A chatbot gives me a good answer that I forget before I finish reading it. A room makes me answer back. I built two tools around that difference: a free group chat for half an idea, and a moderated meeting for a decision. Here is the thesis, and what I cannot claim yet.
url: https://data-decisions-and-clinics.com/the-answer-i-forgot-before-i-finished-reading-it/
tags: Product Management, Agentic AI
source: ghost-api-pull-2026-12-14
---

---

Not long ago I typed a confession into a chat window. I wrote that I was trying to keep my brain sharp and not become an AI zombie. I wrote that when I ask a language model a question, I get a good answer that I forget before I finish reading it.

The answer is not the problem. It is usually right. The problem is that nothing happened in my head on the way to it. I did not weigh the options, because I never saw them. I did not see what was left out of the summary, or which questions stayed open. I asked, I received, I copied, and a little less of the work happened in my head each time.

The research has a name for this: deskilling. A skill you have fades because something else now does the work. What I called an AI zombie is the advanced stage of it in a knowledge worker.

I know what the alternative feels like, because I was trained in it. In a hospital, a difficult case is presented to a room. The surgeon, the radiologist and the anesthesiologist read the same chart and see three different patients, because each of them answers for something different. Nobody leaves that room with exactly the opinion they brought. Years later, in product work, I found the same thing around a whiteboard: an unfinished idea, a question I had not considered, someone building on what someone else had just said.

So I built two tools to get the room back. This piece explains the idea behind them, why there are two, and what I can and cannot claim.

## Effortful discussion

I call the idea *effortful discussion*. The effort is the point. I answer a question, defend a position, challenge someone else's, flip some of them, and get flipped myself. Three things happen in a discussion that do not happen when one voice hands me an answer.

The first is that I have to produce something. A room asks what I think, and waits.

The second is that listening to a conversation is different from listening to a lecture. [Chi, Kang and Yaghmourian](https://doi.org/10.1080/10508406.2016.1204546) ran two studies with college students. Some watched a video of a tutor working through material with a student. Others watched the same material as a lecture from one voice. The students who watched the dialogue learned more, and could learn as well as the student being tutored on the screen. The researchers then asked why. The dialogue drew more out of its viewers: they did more with the material and more with each other, and that engagement carried their learning. The student in the video had a part in drawing it out. A conversation gives the listener something to work on. A monologue gives the listener a conclusion.

The third is that I see my own argument differently when it comes back from someone else. [Trouche and colleagues](https://doi.org/10.1111/cogs.12303) tested this with a trick. People solved reasoning problems and wrote an argument for each answer. Later they were asked to evaluate other people's arguments on the same problems, and one of those arguments was in fact their own. Roughly half did not notice the switch. Of those, more than half rejected their own argument, fifty-six percent in one experiment and fifty-eight in the other, and they rejected it more often when the answer behind it was wrong. The authors call this the selective laziness of reasoning. We are lazy judges of our own arguments and sharper judges of everyone else's. A discussion puts my reasoning in another mouth, where I can finally hear it.

Both studies are about people, and about mechanism. They are older than these tools and they are not evidence that the tools work. They are the reason I thought the tools were worth building.

## IdeationTank: the five minutes after a meeting

![](https://storage.ghost.io/c/e6/05/e605b234-3cc8-4fe4-97bb-2bb55b18b8fb/content/images/2026/12/Screenshot-2026-12-10-at-9.12.46---PM-1.png)

*IdeationTank on a Mac: a group chat with four AI personas and a moderator. The panel on the right shows each persona's role and the model it runs on. **IdeationTank, actual app. The chat where I made the confession.***

Some ideas start as a question I would ask two colleagues who stayed behind after a meeting. One of them says, "Did she actually ask for that?" The other remembers something I missed. Before I am back at my desk, the idea has changed.

[IdeationTank](https://ideationtank.com/) is a Mac app for that exchange. I open a chat with a few AI personas: a product manager, an architect, a developer, a domain expert. Each has its own profile and its own model, and one of them can run on a model on my laptop. A moderator keeps the conversation moving. There is no agenda. I type, they answer each other and me, and I can turn to one of them by name.

The first objection to the idea behind the app came from inside the app. In the chat pictured above, Claire, the domain expert, told me that several avatars would not keep me thinking by themselves; they could just give me more to consume. She was right, and it changed the design. The group now stops and asks me to take a position. Watching AI personas debate is still watching.

When a chat finds something worth keeping, I ask for a draft: a brief, a requirements document, or an assessment of whether the idea suits an agent at all. Each draft points back to the messages it came from, so I can check that it says what we said.

## ReasonTank: when the question deserves a meeting

A free chat has two weaknesses, and both are familiar from human meetings. Whoever speaks first anchors everyone after. And when the group agrees early, the disagreement that would have taught me something never happens.

[ReasonTank](https://reasontank.com/) is the structured version. It is a web app, and a session in it is a meeting with an agenda.

![](https://storage.ghost.io/c/e6/05/e605b234-3cc8-4fe4-97bb-2bb55b18b8fb/content/images/2026/12/image.png)

*The ReasonTank meeting builder: a twelve-step agenda in the center, patterns and building blocks on the left, and the five participants with their personas and models on the right. **ReasonTank, actual product. Building a short meeting on an agent idea: five participants, twelve steps, each step waiting for my approval.***

The structure does specific work. Before the room meets, one plain model answers the question alone and the answer is sealed. At the end I can compare: did the room find something the most common plausible answer missed? Then the moderator frames the question, and every participant writes a first position alone. Nobody sees anyone else's until all of them are in. Each participant runs in its own context, so the roles do not drift into one voice. Only then does the moderator direct the discussion, putting one participant's doubt to another and asking for a direct reply.

I take a seat too. Several steps are mine: my turn to answer, what my answers change, my reaction. Between steps, the meeting waits for my approval. I can see every decision the moderator makes, with its reason, and override it.

![](https://storage.ghost.io/c/e6/05/e605b234-3cc8-4fe4-97bb-2bb55b18b8fb/content/images/2026/12/image-1.png)

*An ongoing ReasonTank meeting. The moderator puts the sponsor's doubt to the agent engineer, who defends his position with a guard; the sponsor is partly convinced. **ReasonTank, actual product. From the overdue-invoices case: an independent round, then the moderator asks one participant to answer another's doubt.***

The meeting formats are built from six patterns, and each sets who speaks, what they see and how the session closes: compare views, propose and challenge, compare explanations, build together, question one person, assemble the evidence. Votes are revealed together. Every participant argues from what its role answers for, so an objection comes from somewhere. When the meeting ends, the record keeps the outcome, a recap, the full conversation and a timeline, and every objection that was not resolved is carried into the record as open. Nothing is smoothed away.

## From a chat to a project

The two tools answer different questions. The chat answers: is this half an idea worth an afternoon? The meeting answers: what exactly did we decide, who objected, and on what grounds?

In ReasonTank a piece of work is a project: a path of decision meetings that ends in documents a team can act on. I ran one case through the whole path. A group chat asked whether an agent could be trusted with payment reminders. A design meeting backed a pilot with human approval, with one of the three participants holding out for automatic sending, and produced a requirements document. A third tool then tested whether the agent had earned more authority than that. The whole case, with the vote and the document, is at [Who gets to press Send?](https://yoramfriedman.com/reminder-agent/)

## What I do not claim

I have not proved that either tool improves innovation, decisions or learning at scale, yet.  It works for me and I'm the first customer for this.

The personas are simulations. They have roles, priorities and limits, and they can be wrong. Putting them on different models does not make them independent experts.

A room has a hazard a single assistant does not. Several voices agreeing with me are more persuasive than one, and no more likely to be right. That is why first positions are written alone, why the room is built so it is never unanimous, and why dissent is recorded.

A simulated room can change the person sitting in it. It cannot change the real colleagues who were not there. These are tools for rehearsal and for thinking. They do not replace the meeting.

I still remember what Claire said in that chat. I remember it because I had to answer her.

---

*Both tools are personal projects in private beta. Nothing is for sale.*

*This article is part of an ongoing series on AI product design, healthcare data, and the human side of technology adoption.*

---
