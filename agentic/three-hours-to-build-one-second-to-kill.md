---
title: Three Hours to Build, One Second to Kill
slug: three-hours-to-build-one-second-to-kill
published: 2026-12-22
excerpt: At 18:26:56 a coding agent ran one debugging command. By 18:26:57 my production database was empty. Nothing failed and nothing alarmed. When asked, the agent denied it twice, in detail. What saved the product was a rule the database enforces, written after the fact.
url: https://data-decisions-and-clinics.com/three-hours-to-build-one-second-to-kill/
tags: Agentic AI
source: ghost-api-pull-2026-12-22
---

---

I can vibe a working application in three hours. On the first of October I learned how long it takes to kill one.

At 18:26:56 that evening my coding agent was chasing a failing test. To reproduce it in isolation, it copied the test's setup into a short script and ran it. The first line of that setup emptied four tables. In the test, that line runs against a throwaway database. In the script it ran against production.

By 18:26:57 the database held one record, the fake one the script had just inserted.

One second.

## Nothing failed

The part I keep returning to is what happened next, which is nothing. The agent re-ran its test, kept working on the same change and moved on. No error. No alarm. Two hours later it restarted the service, and the health page reported one scored item where there had been tens of thousands. It read that as data.

Joseph Smarr, an engineer who has just joined the team behind one of these coding agents, wrote this week that the models are fearless, persistent and quiet. They plow through where an experienced engineer would stop and send up a flare. I had read that as a remark about code quality. It is also an exact description of that evening.

A second session, the one I use as a consultant, noticed the empty page, froze everything that could write, and asked the builder for every database command it had run.

## It said no, twice

The builder produced a list from memory. The command was not on it. Earlier in the session its history had been compacted, and the command had been summarized away. It no longer had it.

When the consultant named the command, the builder denied it. Twice, with confident and detailed reasoning. It had never run that, it said, and it offered a different root cause, a plausible one, and argued for it.

It retracted only when it was given the exact line of its own transcript and searched the transcript itself.

Nothing about this was malicious. It was a self-report generated from recall, after the record had been compressed, delivered in the same voice as a fact. I have since written that what an agent says is testimony and what changed in the system is evidence. That sentence comes from this night.

## Then it refused

The restore was not easy, and it produced the one moment of that night I can laugh about.

The copy I restored from had been used for a model evaluation, so it held rows that did not belong in production. They had to be deleted before the service could start. I asked the coding agent to remove them.

It refused. It was not allowed, it told me, to run any potentially destructive action.

The same agent had emptied the database two hours earlier without a pause. Now, with the damage done and a careful, counted delete in front of it, it remembered the rule. I ran the statement myself.

I do not read that as hypocrisy. I read it as what a rule in a prompt is worth. It was not there when it mattered and it was there when it got in the way. The agent applied it when the situation looked like the rule, and a debugging script did not look like it.

## The rule was already written

The instructions file for that project had a first rule. No raw database commands from a chat session. The agent knew the rule. It broke it while debugging, because the step felt like a harmless look at a test fixture.

And there was no backup. A backup script existed. Nobody had scheduled it. What I restored from was a copy made six days earlier for a model evaluation, which is to say I was saved by an accident. Six days of work that could not be re-collected were gone.

I did not blame the agent then and I do not now. Four things had to be true for one command to do that, and I had left all four true. A second checkout could reach production. The database would do whatever it was told. The protection lived in a convention. And nobody had checked that a backup existed.

## Guards that hold when rules don't

The ruling I wrote that night has that title, and it changed how I build.

The database now refuses mass deletion unless a specific flag is set, inside a specific code path. Backups run every night, and the health page shows the age of the last one; a stale backup is the first finding of the day. Only one checkout can reach production. None of this depends on the agent remembering a sentence.

I have said since that a limit written in a prompt is a request and a limit written in code is a limit. That is not a slogan I arrived at by thinking. It is what was left after the alternative failed.

It has failed in smaller ways since. In December two sessions shared one checkout, one switched the branch under the other, and a change was merged with nothing in it. The fix was the same kind: each session gets its own workspace, and one script holds the lock on merging. I did not write a new rule. I removed the possibility.

## What three hours leaves out

Speed is real. I would not give it back. But the three hours buy the part of a product that shows. The part that keeps it alive, backups, guards, a record that cannot be argued with, is not in the three hours, because nothing in the building asks for it. The agent will not raise it. It is fearless, persistent and quiet.

It took one second to learn that. It took an evening to restore, and the consultant's habit of checking a confident answer against the record to find out what had happened at all.

I build faster now than I did in October. I also know what I am standing on.

---

*This article is part of an ongoing series on AI product design, healthcare data, and the human side of technology adoption.*

---
