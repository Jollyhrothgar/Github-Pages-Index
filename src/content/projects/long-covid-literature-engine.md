---
title: "Long COVID Literature Engine"
description: "A local engine over 720,000 papers on long COVID, ME/CFS, POTS and related conditions. It proposes links the literature hasn’t made yet, scores every method by how far ahead it would have seen past findings, and answers questions with cited passages. Paused, and not medical advice."
section: ai
order: 2
links:
  - { label: "Source", url: "https://github.com/Jollyhrothgar/long-covid-literature-engine" }
---

This engine reads the research literature on long COVID and the conditions that resemble it
(ME/CFS, POTS, fibromyalgia, mast cell activation syndrome and other post-infectious illnesses):
721,718 papers in all, on one laptop. It does two jobs with that corpus. It proposes mechanisms
and drugs that are prominent in the older, related literatures but not yet linked to long
COVID, each with the papers behind the link. And it answers questions from the papers, citing
only passages its retriever returned.

It has not found a new treatment. What it produces is a ranked list of research hypotheses for
a person to check, not medical advice.

## Scored before it is trusted

The interesting part is the backtest harness, built before any discovery method.
It hides everything published after a cutoff date, runs a method, and asks how highly the
method ranks a finding the literature went on to make. Every method gets a number, and most of
the obvious ones turn out not to work.

![For 12 landmark long COVID findings, the largest number of months before the literature
linked them at which a method ranked them in its top 50. Borrowing from sister conditions
reached 36 months for five of them; four were never reached.](/projects/long-covid-lead-time.svg)

- **Borrowing from related conditions is what works.** Long COVID has existed only since 2020, so
  there is little of its own literature to reason from. Letting it borrow decades of ME/CFS,
  POTS and fibromyalgia research beat the popularity baseline (median rank 77 against 132, six
  months ahead) and put five landmark findings in the top 50 three years before the literature
  linked them. Four of the twelve were never found at any lead.
- **Landmark papers are rarely first mentions.** Most confirmed an idea already circulating in
  earlier long COVID papers, so the harness measures lead from each finding's first appearance
  in the data.
- **Trials follow papers.** Half of the 50 drugs tested in registered long COVID trials were
  already in the long COVID literature a year before their first trial. For the rest, the best
  method gives real but modest lead.
- **Retrieval:** keyword search alone returned 13 of 14 landmark papers in its top 20, on
  questions written by the same person who chose the papers. The hybrid keyword-plus-vector
  search was built but never scored.

The first hypothesis taken all the way through is typical: the engine proposed fenofibrate,
and its own critic found a paper from earlier in 2026 that had already proposed it. The honest
value there was spotting a drug with no trial yet, not a new idea.

## How it is built

Europe PMC, LitCovid and PubTator3 feed a SQLite corpus with entities and dated relations.
Two time-sliced graphs, curated MeSH headings and a 40-million-relation PubMed-wide gene graph,
see different things, and either can be cut at any date in seconds. Discovery uses graph and
statistical methods only. Language models come in afterwards, as Claude Code skills that write
a cited hypothesis and then attack it, because a model that has read about every landmark
finding can't be backtested. Question answering fuses a BM25 index with local
`nomic-embed-text` vectors.

## Where it stands

Paused in September 2026. Embedding stopped at 80% of 1.66 million passages, and learned link
prediction, a triage interface and a weekly refresh were never built. The
[repository](https://github.com/Jollyhrothgar/long-covid-literature-engine) has the code, every
scoreboard and its limits.
