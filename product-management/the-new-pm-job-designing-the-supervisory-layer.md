---
title: "The New PM Job: Designing the Supervisory Layer"
slug: the-new-pm-job-designing-the-supervisory-layer
published_at: 2026-05-19
tags: [pm, agentic]
feature_image: https://media.licdn.com/mediaD4E12AQHKql59LGEy-A
linkedin_url: https://www.linkedin.com/pulse/new-pm-job-designing-supervisory-layer-yoram-friedman-md-urh5e
source: linkedin
---

# The New PM Job: Designing the Supervisory Layer

*The launch of SAP's AI-Native North Star Architecture this week changed where value sits at the platform layer. The same shift has to happen at the product layer, and the PM is the one who has to make it. The agentic and LLM layers are converging toward commodity in many contexts. The differentiation will not come from shipping the agent faster. It will come from the PM who designs the supervisory layer that turns probabilistic agents into reliable products.*

---

This week at Sapphire 2026, [PVN PavanKumar](https://www.linkedin.com/in/pavankumarpvn/) published SAP's AI-Native North Star Architecture. The load-bearing sentence is one most readers will scan past:

> *"The more probabilistic agents you deploy, the more valuable the deterministic systems that constrain and supervise them become."*

That is a structural claim. It rearranges where value sits in enterprise software.

PVN frames it through Daniel Kahneman's two systems. System 1 is fast, intuitive, occasionaly wrong. System 2 is slower, deliberate, grounded. Agents on their own are System 1. The deterministic enterprise consisting of applications, platform, data, governance, and business rules becomes the System 2 that turns raw capability into reliable action.

The frame is useful because people can carry it. Anyone who has read *Thinking, Fast and Slow* can hold it in their head.

The post makes the claim at the platform level. The same claim has to be made at the product level. Every agentic product is two products. The agent that acts, and the supervisory layer that governs it.

Most teams build the first. Almost none build the second deliberately.

That is the new PM job.

---

### The agentic layer is becoming a commodity. The supervisory layer is not.

Model, framework, orchestration, tools. The stack is converging.

When the stack converges, the product is no longer the model.

Agrawal, Gans, and Goldfarb made this argument in economic terms before agentic AI arrived: when prediction becomes cheap, value moves to judgment and system design. The principle holds here. The agentic layer is commoditizing prediction-plus-action. The value migrates to the system that supervises it.

PVN argues, correctly, that the migration lands in the deterministic enterprise that surrounds the agent. SAP has been building that enterprise for forty years. That is the platform-side moat.

At the product layer, the same logic applies. If two teams ship agents on the same foundation model, with the same retrieval setup, with the same tool integrations, the difference between the two products will not be the agent. The agent is the part that has commoditized.

The difference will sit in three places: the data the agent reasons over, the business context that gives that data meaning, and the supervisory layer that governs what the agent does with both.

SAP is unusually strong in all three. Forty years of structured enterprise data. Decades of business semantics encoded in applications, processes, and rules. And the longest-running operator audience in enterprise software, the people who have been reasoning over SAP-grounded data their entire careers.

The first two are the foundation PVN's North Star architecture commits to. The third is Channel 2.

Channel 1 is the agent itself: its capabilities, its autonomy boundary, its tool access, its runtime behavior. Channel 2 is the supervisory experience that surrounds the agent: how a human monitors what the agent is doing, intervenes before something irreversible happens, investigates when something goes wrong, and maintains accountability for actions the agent took on the organization's behalf. It is a product. It requires the same deliberate design as Channel 1. Most teams skip it because they assume ops will absorb it.

The North Star architecture argues the same thing at the enterprise level. The supervisory layer is the asset. The agent is the surface. The PM is the person who has to ship both.

---

### What the System 1 / System 2 frame names, and what it does not

The Kahneman split works better as architecture than as a description of human work. Before the agentic layer, System 1 and System 2 were both inside the human. A controller working in S/4 today does not run pure System 2. Some of the work is deliberate variance investigation. Some of it is clicking through the same exception report on autopilot.

The agentic enterprise does something the deterministic enterprise never did. It externalizes System 1. It takes the fast, intuitive, often-wrong part of reasoning out of the human and puts it in the machine. What remains in the human is closer to pure System 2: deliberate oversight, judgment under uncertainty, the questioning of outputs that look fluent but might be wrong.

This is the shift that matters. The agentic enterprise does not make the human less essential. It makes the parts of the human that are most essential more exposed. Sloppy oversight could hide behind the slow pace of deterministic work. Sloppy oversight cannot hide behind agentic speed. The supervisory work the controller was already supposed to be doing, the deliberate System 2 work, becomes the only work they are doing.

Channel 2 is what makes that work possible. Without it, the human is left to apply System 2 reasoning to outputs they cannot see clearly, on a timescale that does not allow them to think slowly. The architecture has produced agents that act in milliseconds. The supervisory experience has to make those actions visible, contestable, and reversible at human speed. That is a product design problem, not an org chart problem.

---

### Beneath the post

The paper answers this at the platform level. It does it in two steps.

The first is the pairing of two complementary paths: a deterministic path that safeguards reliability and governance, and an AI-native path that evolves learning systems with data and compute. The paper is explicit that this is not a replacement for what already works. It is a pairing.

The second is the set of mechanisms the paper names as the way the two paths come together: context engineering, guardrails, and observability. These are the architectural primitives the platform provides. Channel 1 and Channel 2 are the product-layer decisions a PM makes within those primitives. They are not the same objects. They work at different altitudes on the same problem.

Context engineering shapes what the agent can reason over. Channel 1 executes that reasoning.

Guardrails define what the agent is allowed to do. Channel 2 makes those boundaries visible before action.

Observability records what happened. Channel 2 is what the human sees and acts on.

The architecture builds the substrate. The framework builds the experience on top.

---

The architecture answers what the platform must be. This is about what the PM must do.

---

### How this maps to the autonomous enterprise

The North Star architecture makes a specific bet. The deterministic enterprise SAP has built over four decades is the foundation that grounds the probabilistic agentic layer. Applications, platform, data, governance, and business rules are not legacy. They are the precondition for trustworthy agents.

That same logic holds at the product layer. The team that ships an agentic feature inside an SAP application does not build Channel 2 from scratch. They inherit a deterministic enterprise underneath them.

- 

The audit surface can hook into existing audit infrastructure.
- 

The autonomy boundary can be enforced by existing role-based access control.
- 

The approval moment can be wired into existing workflow and notification systems.
- 

Recovery can lean on existing transaction reversal, compensation, and exception handling.

Most companies trying to ship agentic products do not have this. They are building Channel 1 on a Channel 2 foundation they do not have. The result is the news cycle of agentic failures we have been reading for two years. Deleted databases. Hallucinated orders. Unauthorized actions. None of them are model failures. All of them are supervisory layer failures, in companies that did not have the supervisory infrastructure to begin with.

This is where SAP has an advantage. The supervisory infrastructure is the product. And the people who have been operating that infrastructure are still in the seats. Decades of business reasoning sits in the heads of the controllers, the procurement leads, the planners, the auditors. They are not gone. Their job changed. They no longer run the reasoning loop. They supervise it.

That is what Channel 2 is for. It is the surface that connects the new fast loop to the people who used to be the slow loop. It gives them a glimpse into the black box the agent is now running. It lets them monitor what the agent is doing, override it when the judgment is wrong, stop it when the situation calls for stopping. It is not a new audience. It is the existing operator audience, repositioned. The PM job is to design that surface deliberately.

SAP already owns the best System 2 in the world, and the people who know how to operate it. The North Star architecture commits to the platform-layer work that makes operation possible at agentic speed. The PM framework I am proposing is the product-layer work that makes the supervisory experience deliberate on top of that platform. Different work, same direction.

---

### What it asks of us, in practice

For PMs shipping agentic features this quarter, three things change.

Measure your design work against both channels. A PRD that describes only the agent is half a spec. Acceptance criteria that describe only what the agent does are half a contract. Approving Channel 1 without Channel 2 is approving a known liability.

Stop calling supervision "adoption" or "change management." Those words push the supervisory work downstream, after the product ships, into someone else's budget. Channel 2 is upstream. It belongs on the same roadmap, with the same owner, on the same release schedule. The paper's three mechanisms (context engineering, guardrails, observability) are the architectural substrate Channel 2 sits on. The framework is what determines whether the substrate gets used deliberately.

Insist on the runtime artifacts before launch. Not as a governance committee. As a design checklist. Autonomy boundary, approval moment, audit surface, recovery workflow. If any one of the four is missing or undefined, the feature is not ready, regardless of how good the model is or how clean the demo went.

This is the job now.

---

The PM job moved from translating needs into features to designing the supervisory layer that makes agents reliable.

The teams that build only Channel 1 will keep shipping demos that work in the lab and fail in production.

The difference is the supervisory layer. Designing it is the new job.

---

[*PVN PavanKumar*](https://www.linkedin.com/in/pavankumarpvn/)*'s SAP AI-Native North Star Architecture is on the SAP Architecture Center. The Channel 1 / Channel 2 framing is from* Agentic AI for Busy Product Managers, *available on Amazon.*
