---
title: The Keyboard Was Doing Two Jobs
slug: the-keyboard-was-doing-two-jobs
published: 2026-12-15
excerpt: Doctors should review, not type." Nobody will miss the typing. But writing the note was where the physician worked out the reasoning, and where a resident learned to. Remove it and review turns into sign-off, then into deskilling. The fix is a design rule: commit, then compare.
url: https://data-decisions-and-clinics.com/the-keyboard-was-doing-two-jobs/
tags: Healthcare AI
source: ghost-api-pull-2026-12-15
---

---

Last week Becker's collected eight principles that Larry Ellison has repeated since Oracle bought Cerner. Two of them are the ones clinicians quote back. Clinicians should ask, not navigate. Doctors should review, not type.

As a physician I agree with the diagnosis behind both. The record made clerks out of doctors. I have never met one who would miss the typing.

This is not a piece about one vendor. Epic has offered a voice assistant since 2018 and now ships its own ambient scribe, and everyone is building toward the same ideas. I use this list because it states them more plainly than anyone else has.

My argument is about the friction itself. The typing and the navigating were each doing two jobs. The principles remove the first job and say nothing about the second.

## Read the third principle twice

The headline is "Doctors should review, not type." Now read the words underneath it. On an earnings call in March 2025, Ellison described the product this way: the system listens to the consultation, records the prescriptions, the orders and the notes, and when the visit ends, "we automatically update the electronic health records." Doctors do not have to type any of it. "We just listen."

The word *review* is in the headline. It is not in the quote.

I assume the product has a review step. My point is that the whole clinical weight of the principle sits on a word the description leaves out. And notice what is being written. A note is a record of what happened. A prescription and an order are things that happen next. A system that writes those is no longer a scribe. It is acting.

Years ago I wrote about the scribes who worked in religious hospitals on the Sabbath, writing what the physician was not permitted to write. The question that role raised was who owns the act when someone else performs it. The ambient scribe raises it again, at a different scale. Clinicians at one large health system had used an ambient scribe in more than a million encounters by the time its chief data officer described it, and the industry was approaching a billion.

## What the typing was for

The first job of writing the note was to produce the record. That job was tedious and it deserves to go. The evidence that ambient scribes cut documentation time and reduce burnout is real, and it includes randomized trials.

The second job was thinking. The assessment and the plan are the two lines of a note where the physician has to commit. Writing them made me go through the patient one more time: what I thought was going on, what I was going to do about it, what I had not yet ruled out. The note was where the reasoning was composed. It also recorded it.

Review is a different task. I am handed fluent, complete, confident text and asked whether it is right. Finding an error in a sentence I wrote is easy, because I know what I meant. Finding an omission in a sentence written for me means noticing something that is not on the page. On a quiet day I would do it. On a busy shift I would check that nothing looked wrong, and sign.

## From sign-off to deskilling

Sign-off is the first stage. The second is slower, and medicine now has two names for it.

*Deskilling* is the loss of a skill you had. The clearest signal so far comes from endoscopy. After months of working with an AI that flags polyps, experienced endoscopists found fewer of them when they worked without it: 22.4 percent, against 28.4 before. It was an observational study, and it says nothing directly about writing notes. It shows the direction.

*Never-skilling* is the skill that does not form at all. A resident learns clinical reasoning largely by writing the assessment and the plan, getting them wrong, and being corrected. A resident who has only ever reviewed a draft has never done the thing that review depends on. The researchers who named this are careful to say that direct clinical evidence is still missing. The logic is uncomfortable anyway. "Review, not type" assumes a reviewer who learned by typing. That describes the physicians practicing today. It will not describe the ones who train on these systems.

This is the supervision paradox. The more reliable the automation, the less the human practices the skill needed to catch it when it is wrong. Oversight without understanding is sign-off.

## What the navigating was for

The second principle comes with a story. It once took an orthopedic surgeon, a radiologist and a systems specialist to pull up an X-ray of Ellison's son. His answer is that a clinician should say "show me the latest X-rays" and see them, and that any other interface is nonsense.

He is right that retrieval should take one sentence. But in radiology, the latest film is rarely the first thing you want. You want the previous one, because the finding is in the difference. A system that answers exactly what was asked returns the latest film.

Navigation had a second job too. Paging through a chart was slow, and it was also how a clinician came across what they had not asked for: the old ECG, the note from another service, the medication nobody mentioned. Asking works when you know what to ask. Much of clinical judgment is learning what you did not know to look for.

## The same problem at my own desk

I work in product management now, and I met the same mechanism there. When I ask a language model a question, I get a good answer that I forget before I finish reading. Nothing happened in my head on the way to it. I was reviewing. I had stopped composing.

My response was to build a tool for my own practice, [ReasonTank](https://reasontank.com/), around what I call *effortful thinking*. It runs a structured discussion among AI personas, and its most important rule is about order. Every participant, including me, writes a first position alone, before seeing anyone else's. Only then does the room open.

I commit, then I compare. It is hard to sign off on an answer I have already disagreed with.

ReasonTank is not a clinical tool and I am not proposing it as one. The rule carries over.

## What the second job needs

None of this is an argument for the keyboard. It is an argument that the second job needs an owner, and that the owner has to be the design.

*Commit, then compare.* Before the draft appears, ask the physician for the assessment in one spoken line. Then show the draft, and show where the two differ. Radiology has long known that reading a film first and then seeing the computer's marks is a different act from reading a film with the marks already on it. The same is true of a note.

*Separate actions from descriptions.* Orders and prescriptions are approved one by one, apart from the note. Show what the system heard and what it inferred, and show what it was unsure of or left out, since omissions are what a reviewer cannot see.

*Measure the review.* If a physician changes nothing across a thousand notes, either the system is perfect or nobody is reading.

*Protect the practice.* Residents write some notes with no draft, on a schedule, the way pilots are required to fly by hand. A skill nobody exercises will not be there on the day the system is wrong.

*Bring the context with the answer.* The prior study, the result that contradicts the request, the thing a careful colleague would have mentioned.

Nobody will miss the typing. The question each of these principles leaves open is who now does what the typing was for.

---

*This article is part of an ongoing series on healthcare AI, clinical workflow, and the systems that connect them.*

---
