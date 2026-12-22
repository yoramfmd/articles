---
title: The Hospital That Could Afford to Look
slug: the-hospital-that-could-afford-to-look
published: 2026-12-22
excerpt: Parkland caught a drifting AI tool because a donor paid for someone to watch. Most hospitals like it have no donor. A clinical AI product that only wealthy customers can afford to monitor is an unfinished product, and the missing part belongs to the company that built it.
url: https://data-decisions-and-clinics.com/the-hospital-that-could-afford-to-look/
tags: Healthcare AI
source: ghost-api-pull-2026-12-22
---

---

About two years ago a public hospital in Dallas started taking the pulse of its AI tools. Parkland Health tracked simple things: how many messages a tool produced, how long they were. Its chief health officer, Brett Moran, called it learning the fingerprint.

Then the fingerprint changed. After a model update, the output of one predictive tool shifted. That triggered a manual review, the review found a real problem, and Parkland switched the tool off until the developer fixed it.

It is a good story, and it has one detail that spoils it. The monitoring was paid for by philanthropy.

## What a donor bought

Moran told STAT what he asked himself afterwards: what would have happened at a hospital that could not afford to look? His answer is that most safety-net hospitals could not have done it. He warns of a two-tier ecosystem, in which the hospitals with the sickest and poorest patients either run AI nobody is watching or do not get it at all.

He also names the cause, and I think he has it right. With a drug or a device, the developer validates it and a regulator approves it for a stated use. The hospital watches for local problems. With AI the order is reversed. The developer ships, and each hospital is left to run its own study, watch for drift and check for bias.

I want to add what a product manager sees in that description.

## An unfinished product

In the lifecycle I teach, a product that acts has a phase called Observe. Somebody measures what the thing is doing in production, with instruments built for that purpose. It is as much a part of the product as the model.

Those instruments do not last. I have ruled in my own work that an observation instrument is good for about one model generation, which today means three to six months. So monitoring is never bought once. It is a running cost, and it rises every time the vendor updates the model.

Now look at who carries it. The vendor changes the model on its own schedule. The hospital finds out by noticing that the fingerprint moved. Parkland has started asking its vendors for version control, so that it can test a new version before it reaches patients. That this needs to be asked for tells you how the product was scoped.

A clinical AI tool that only a well-funded customer can afford to monitor is an unfinished product. The missing part was left for the customer to build.

## Who is in the room

The same week, STAT reported from an AI summit in Utah, where officials from the White House, the FDA and the state agreed that the confusion over health AI will not clear soon. States regulate the practice of medicine. The FDA regulates software intended to diagnose or treat. An autonomous clinical tool is both.

And in Wisconsin, STAT reported that Epic's AI policy director argued for a testing sandbox that sits outside the state's licensing bodies, including the medical board. He did not want any agency to have "veto power", because then the thing would bog down.

He may be right about agencies. But listen to what both conversations are about. They are about who may say yes and who may say no. Neither is about who watches after the yes, or who pays for the watching. Parkland's answer, a donor, is nobody's policy.

## Two kinds of watching

There is a second Parkland story that matters here. A tool validated for adults was used on a child, because Parkland is a trauma center and the clinical team did not know better. Monitoring caught it.

So there are two different things to watch. One is the tool: has its behavior changed? The vendor is the only party that sees it across every site, and the only one that knows when the model changed. The other is the use: is it being applied to the patients it was validated for? Only the hospital can see that.

That gives a division I would defend. Watching the tool belongs to the company that builds it, priced into the product, with version control and drift reports as terms of the contract. Watching the use belongs to the hospital, and it should be small enough for a hospital without a donor. The off switch stays with the hospital in both cases.

I have written that regulation in this field tracks the claims a product makes and not the risk to the patient. Parkland shows the same shape on a second axis. Monitoring now tracks the hospital's budget and not the patient's risk.

The hospital that could afford to look found the problem. The patients I worry about are in the ones that could not.

---

*This article is part of an ongoing series on healthcare AI, clinical workflow, and the systems that connect them.*
