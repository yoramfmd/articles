---
title: The Only Machine Nobody Checks
slug: the-only-machine-nobody-checks
published: 2026-12-23
excerpt: Every blood gas machine is calibrated. Every anesthesia machine is checked before the first case. Every scanner is tested on a schedule. The one piece of hospital equipment that ran for six years without anyone checking it was an AI. Evals are its calibrators and its controls.
url: https://data-decisions-and-clinics.com/the-only-machine-nobody-checks/
tags: Healthcare AI
source: ghost-api-pull-2026-12-23
---

---

Before the first patient of the day, the anesthesia machine gets checked. Circuit, leaks, gas supply, alarms. It takes a few minutes and nobody skips it, because a machine that was fine yesterday is not evidence about today.

Down the corridor, the blood gas analyzer, the machine we called the Astrup, calibrates itself against solutions of known value many times a day. If a calibration fails, it refuses to report a result.

I spent years in operating rooms and intensive care acting on numbers from machines like these. I never had to ask whether someone had checked them. That was the point of the system.

## A hospital checks everything

This is ordinary hospital practice, and it is everywhere you look.

In the laboratory, a new analyzer arrives with a starter set of calibrators and the manufacturer's instructions for use, which state how often to calibrate. The lab is required to follow that schedule as a minimum. Calibration is assay-specific: troponin has its own calibrator, thyroid hormone has another, and every test on the menu has one. Calibrators expire, often within days or weeks of opening, so the lab buys them for as long as it owns the instrument. A new lot of reagent means calibrating again.

Calibration is half of it. The other half is quality control: samples of known value, run every day, to confirm the instrument has not wandered since it was last calibrated. When a control reads outside its range, patient results stop until someone finds out why.

In radiology, scanners are tested on a schedule against phantoms, objects whose properties are known in advance, and surveyed by a physicist.

The pattern never changes. A known input, an expected answer, a schedule, and a rule about what happens when the answer is wrong. The manufacturer supplies the materials. The hospital runs them.

## Evals are the calibrators and the controls

Software that decides needs the same thing, and in my work on agents it has a name: evals. An eval set is a collection of real cases, each with the right action written down by someone with the authority to say so. The cases are held still while everything else moves.

That one set does both laboratory jobs.

Before release it works as the calibrator. Developers run the cases, see where the tool misses, and adjust it until it reads true. This is also how a person who cannot read code controls what the code does. The expected answers are theirs.

After release it works as the quality control sample. The same cases, run on a schedule in production, show whether the tool still gives the answers it gave at launch. A case that passed in March and fails in June, when nobody touched the case, means the tool moved.

The details carry over too. The set is specific to the task, one per job the tool performs, the way calibration is specific to the assay. It expires, because patients and processes change, so it has to be renewed with current cases. And a model update is a new lot: the cases run again before the tool goes back on patients.

## The machine that ran for six years

Now look at clinical software that arrived without any of this.

The most widely deployed sepsis prediction model in American hospitals was marketed with an accuracy that would be respectable for a screening tool. In 2021 a team at the University of Michigan measured it on their own patients, across more than thirty-eight thousand hospitalizations. It performed far below the marketed figure. It missed two cases of sepsis in three, and it raised an alert on nearly one in five of all hospitalized patients. By then it had been running in hundreds of hospitals for six years or more.

A laboratory validates a new analyzer with known samples before the first patient result goes out. A starter set of cases, run at each hospital on arrival, would have shown that gap in the first week.

A second story shows what happens to a tool that starts out sound. In 2022, reporters at STAT and researchers at MIT ran an experiment. They took a sepsis model built on intensive care data from 2008 to 2010 and followed its accuracy through the years after. It began at a level that would pass. Within about five years it had fallen below the point where it was much use. Nothing broke. The hospital merged and its patients changed. Ordering habits shifted, tests came back later, and the recorded moment of sepsis onset moved by hours. The model kept producing confident scores the whole time.

That is why the set has to be renewed. Cases from this year's patients, graded by this year's clinicians, are what would have shown the slide while it was happening.

The third story is from last week. Parkland Health noticed that one of its AI tools had changed after a model update, and noticed only because a donor had paid for people to watch. A model update is a new lot, and in a laboratory a new lot is never used on patients before the known samples have been run.

Three stories, and three habits every hospital already has: validate on arrival, check on a schedule, check again when the lot changes.

Nothing else in the building that reports a number about a patient is allowed to go six days without one of them. The only piece of equipment that can run for six years and drift without anyone noticing is the AI.

## What should be in the crate

So a finished clinical AI product contains more than the tool.

It contains a starter set of cases with known right answers for each task. Instructions for use that say how often to run them, and that they run after every model change. A way to add the hospital's own cases, graded by its own clinicians, since only they know what is right for their patients. A record of which version produced which result. A rule for what happens when a case fails.

None of this is new to a hospital. It is what the building already demands from the machine that counts blood cells, the machine that measures blood gases and the machine that delivers anesthesia.

We settled long ago that an instrument which reports a number about a patient must be checkable by the people who use it, on a schedule, with materials its maker provides.

Software that recommends what to do about a patient is the one exception. It should not be.

---

*This article is part of an ongoing series on healthcare AI, clinical workflow, and the systems that connect them.*

---
