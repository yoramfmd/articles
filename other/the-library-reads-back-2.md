---
title: The Library Reads Back
slug: the-library-reads-back-2
published: 2026-12-13
excerpt: Two of my books disagreed with each other and I had not noticed. A graph did. In May I described a catalog that remembers what I wrote. BookAgent goes further: it reads the news, finds the sentences of mine a new finding touches, and waits for my rulin
url: https://data-decisions-and-clinics.com/the-library-reads-back-2/
tags: Writing, Product Management
source: ghost-api-pull-2026-12-14
---

---

Two of my books disagree with each other.

In *The Agentic AI Practitioner* I tell product teams to grow their evaluation suite as new cases come in from the field. In *The Book of Evals*, which I am still working on, I tell them to hold the test cases steady when they compare two models. Both sentences are mine. Each is defensible in its own chapter. Side by side they contradict each other, and a reader who met both would be right to ask which one I mean.

I did not find this. A graph did.

## Where the catalog stopped

In May I wrote about [the catalog](https://data-decisions-and-clinics.com/what-i-did-with-two-llms-and-a-catalog-an-active-learning-pattern/): an index of every article, with its argument, its evidence and the frameworks it introduced. I hand it to a model before I write, so the next piece builds on the last hundred. I search it before a meeting. It remembers things on my behalf.

The catalog is a list. A list knows what I wrote. It does not know which sentences depend on each other. By the time it covered more than a hundred and thirty articles and several books, the useful question had changed. It was no longer "have I written about this?" It was "if this is no longer true, what else falls?"

A list cannot answer that. A graph can.

## From a list to a graph

![](https://storage.ghost.io/c/e6/05/e605b234-3cc8-4fe4-97bb-2bb55b18b8fb/content/images/2026/12/image-2.png)

*BookAgent's knowledge map: concepts in the center, connected to the books, articles and posts that define them or rely on them. **BookAgent, December 2026. The map covers part of my published work.***

[BookAgent](https://aiproductexpert.com/) holds seventy-four concepts and 495 connections across my books and skills, fifty-seven articles and thirty-one posts. That is a subset of what I have published, and it grows as more is read in.

A connection is more than a link. It records which concept a passage introduces, relies on or contradicts, and it carries the exact words that prove it. A model does the reading. Then code checks every quote against the exact version of the file it came from, and a quote that is not there is thrown out. A second reader then tries to overturn each mapping, including old ones that have stood for a while. A reading that gets replaced is retired, never deleted.

The books are compared with each other concept by concept. Where two of them disagree, the disagreement becomes a finding with the quotes from both sides. That is how the eval-set contradiction surfaced. Articles are treated differently. Most of them came before the books, so an article that differs from a book is expected. It shows that I changed my mind in public, which is allowed.

## The library gets senses

The loop I described in May starts when I choose a topic. It had memory. What it lacked was senses. Nothing told me that a paper published this morning touched a sentence I wrote six months ago.

![](https://storage.ghost.io/c/e6/05/e605b234-3cc8-4fe4-97bb-2bb55b18b8fb/content/images/2026/12/image-3.png)

*BookAgent's newsroom: six desks of grouped stories, with one flagged as worth a post. **The newsroom. Several outlets covering the same study become one story, so I read the original once.***

The newsroom is that sense. Twenty-nine sources that I approved, from product newsletters to medical journals and standards bodies, are read once a day. Collecting them calls no model. The stories are grouped and filed under six desks: product management, health, technology, evals and measurement, standards, vendors. Each story is rated for how close it is to my own work. The rating sets the order on the page. It never hides a story.

I had built this before, for a different purpose. The agent that reads job postings for a relative collects from many sources every day, ranks them with a small model, shows a short list with reasons and leaves the decision to a person. Replace postings with news stories, and one person's taste with my seventy-four concepts, and it is the same pipeline. It has the same hosting, the same split between a page and a worker, and the same rule that a stage which did not run must show up as a problem and not as a quiet day.

It also has the same lesson about models. In October [a small model built for tables](https://data-decisions-and-clinics.com/the-model-that-cannot-write-a-sentence/) outranked frontier language models on those postings, at no cost per run. So the newsroom's ranker is a small embedding model that runs on the worker's own processor. It has to earn the job first. Of the articles in my catalog that name their frameworks, it must place one of those frameworks among its five closest for at least eighty percent. Until it clears that bar, a language model does the rating, and every run says which of the two did the work and why.

## I rule by concept

A tool that hands me a long list of findings has given me homework. So BookAgent brings me concepts. Each one arrives with its findings and the conflicting quotes, and I have three answers.

*Accept* means I write the position I now hold. It becomes my ruling on that concept, and BookAgent prepares one list of every place that has to change. *Decline* closes the findings and remembers that I declined, so the same question does not return every week. *Later* brings them back after the number of weeks I choose. Silence decides nothing. A concept I did not rule on is still there next week.

For the eval set, the suggested clarification was to keep adding cases to the development set and freeze a separate benchmark for comparisons. I can accept that wording, decline it or defer it. The system suggests. The sentence that goes into the book is mine.

One more question follows every edit. A corrected chapter in the manuscript is not a corrected book. BookAgent tracks whether the change has reached the web edition, the print file and the Kindle file, and tells me which copies are behind.

## One layer of the setup, now a service

In August I described where my output comes from as a stack of layers, and called it [the Layered Setup](https://data-decisions-and-clinics.com/where-the-time-came-from/). The assistant anyone can buy is layer zero. A capability that universal is a floor. Nobody gets an edge from it. Above it sit identity and voice, then the brain, then connections, skills, and a loop of AI roles with me as the supervisor. The decisive layer is the brain: my own body of work, organized so that a machine can use it.

For a year that layer was a file I maintained by hand. BookAgent is the same layer as a running service, and the paper I wrote on the setup explains what that changes.

The first point is owned against referenced. Everyone can read the same journals and newsletters, so the shelf differentiates nobody. What compounds is the marginalia, the notes of mine that are connected to the library. The graph is marginalia with the proof attached, and the newsroom exists to connect a story anyone can read to a sentence only I wrote.

The second is memory against senses. I wrote that a brain with memory but no senses reasons brilliantly about last quarter. That was the catalog. The newsroom is the senses.

The third is decay. I wrote that a catalog goes stale the month it stops being fed, and that maintenance belongs in the definition of the job. That maintenance was mine. BookAgent now does most of it. It notices when a quote no longer matches its file and queues the passage to be read again. It tracks which editions have fallen behind the manuscript.

The paper also made a prediction: a modest model with a good brain beats a frontier model without one, on any question about my own work. That is why I expect a small model to be enough for ranking the news. It has seventy-four concepts in my own words to match a story against.

So this is where the efficiency is. BookAgent does not make me write faster. It does a job I would never do by hand, which is to re-read my own books every time a study is published. It converts a morning of news into a short list of my own sentences that deserve a second look.

It also extends the top layer, the supervised loop, backwards in time. In May, the scrutiny applied to the draft in front of me: three research traces, a second model checking the claims, my own ruling on what I could defend. The rule was that the model that drafted never validates. Now the same scrutiny applies to what I have already published. The validator's job used to end on publication day. It no longer does.

## Where it stands

BookAgent is days old. The graph covers part of my work. Whether the small ranker holds its bar on live news is something I will know in a few weeks, and I have not shown that any of this makes the books better. What I can say is narrower. It found a contradiction I had walked past, in my own words, and it waited for me to decide what to do about it.

The May piece ended on a line about the library. The library is still the right model. Now it reads back.

---

*BookAgent is a personal project and is not for sale. A short tour is at* [*aiproductexpert.com*](https://aiproductexpert.com/)*.*

*This article is part of an ongoing series on AI product design, healthcare data, and the human side of technology adoption.*

---
