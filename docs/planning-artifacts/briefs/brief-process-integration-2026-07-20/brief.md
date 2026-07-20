---
title: "Product Brief — Process Integration"
status: draft
created: 2026-07-20
updated: 2026-07-20
version: 2
---

# Product Brief: Process Integration

> **Read this first.** This is a *hypothesis*, not a specification. No customer has been
> interviewed and no buyer segment chosen. Items marked `[ASSUMPTION]` are inferred from desk
> research. They exist to be argued with.

## Executive Summary

Most large multi-site organisations cannot describe how they actually operate. The same nominal
process — handle a complaint, release a batch, close the month — runs differently at every site,
and the authoritative version lives in the heads of a few long-tenured people rather than in any
document. The divergence stays invisible until something forces it into the open: an audit, an
ERP migration, a consolidation programme, a retirement.

Process Integration is designed to capture that knowledge through AI-guided interviews, generate
structured SOPs (standard operating procedures) from those conversations, and compare the
results across sites to show where and why the same process diverges.

The opening is a specific gap in what existing tools can see. Process mining requires system
event logs and therefore cannot recover *why* a person chose a path — only what a system
recorded. We aim to cover that layer, not to compete with it.

## The Problem

The costly combination is variance plus blindness: organisations invest in process mining and
still cannot explain regional divergence, because the divergence lives in decisions no system
recorded.

1. **Knowledge lives in people, not systems.** Manufacturing faces ~2.8 million retirements by
   2033 (Manufacturing Institute / Deloitte); replacing one skilled worker costs $20–40k before
   any knowledge transfer.
2. **The same process runs differently everywhere.** Improvements cannot propagate, benchmarking
   is noise, and consolidation stalls on unmapped variance.
3. **Process mining cannot see the human layer.** Event-log dependence is definitional; logs
   routinely miss events and "do not match the real execution of cases" ([ACM JDIQ](https://dl.acm.org/doi/10.1145/3613247)).

Documentation decay, manual-discovery cost, and audit exposure compound these — see the
[pain-points draft](../../problem-and-pain-points-draft.md).

## The Solution

**Capture.** An AI-guided interview talks to the person who does the work, probing for steps
experts omit as "obvious." The system writes the document, not the busy expert who was never
going to.

**Generate.** A structured SOP is produced immediately. This targets what we believe is the
bottleneck: discovery produces insight quickly, and converting insight into usable artifacts is
what consumes weeks.

**Compare.** Sites interviewed against a consistent structure produce comparable SOPs. The
output is an explicit gap analysis — where sites agree, where they diverge, and what rationale
each gives. The goal is visibility into variance, not elimination; some regional divergence is
legitimate, and leadership needs to choose deliberately which to keep.

## Positioning & Moat

**The honest version: none of the three capabilities is individually novel.** Interview tools
exist. SOP generators exist. Process comparison exists in consulting practice.

The differentiator is the combination applied *across sites*. Scribe and Tango make one document
well; none of them answer "how do our twelve sites differ?" Process mining answers cross-site
questions but only for logged activity.

**Nothing here is technically hard to copy today.** `[ASSUMPTION]` The defensible position, if
one exists, is depth in the comparison layer — cross-site process ontology and accumulated
elicitation patterns. This must be validated, not assumed.

**Scope the mining claim honestly.** Task mining (Celonis, UiPath, Skan, Soroco) already captures
desktop activity and produces cross-site variant analysis without consuming expert time or
incurring self-report bias. It takes most of the office and back-office manual layer. The
residual gap is plant-floor physical work, phone calls, paper, and **decision rationale** — and
there the incumbents are connected-worker platforms (Tulip, Parsable, Dozuki), not Celonis.

Peer-reviewed work supports the thesis independently: detecting workarounds and informal
practice requires combining mining with qualitative methods
([Beerepoot et al., 2023](https://www.sciencedirect.com/science/article/pii/S2667096823000101)).

## Who This Serves

No segment selected. `[ASSUMPTION]` throughout.

| Segment | Case for | Case against |
|---|---|---|
| Shared Services / GBS, GCCs | Variance directly blocks work migration | Desktop work — task mining already sells here |
| Multi-site manufacturing (shop floor) | The residual gap mining cannot reach | Connected-worker platforms hold the ground |

**Regulated pharma/medtech was initially ranked highest and has been demoted.** SOPs being
legally required means budget exists, but it also means the product becomes a GxP computerized
system (CSV/CSA, 21 CFR Part 11, Annex 11, ALCOA+) — and, more seriously, an expert describing
how they *actually* work is on record describing a deviation from approved procedure. Our core
value proposition becomes a generator of discoverable non-compliance. Likely the hardest
segment, not the easiest.

**The buyer and the user differ, and this shapes the product.** The buyer needs cross-site
visibility. The user is a site expert with no incentive to be interviewed — possibly a
disincentive. The product must be worth the expert's time, and how much time they will give is
itself `[ASSUMPTION]`.

## Scope

**In for v1** — narrow, aimed at proving comparability, the riskiest claim:

- Guided interview capture for a single process type — *which type is undecided and is the most
  consequential open item in this brief*
- Automated SOP generation in one structure
- Side-by-side comparison across two or more sites, with divergences highlighted and rationale
  recorded

**Out for now:** integrations with mining/ERP/eQMS; approval workflow, versioning, e-signature,
regulatory lifecycle; multi-language interviews `[ASSUMPTION]` — essential later, and probably
sooner than comfortable given the cross-region premise.

## Immediate Next Steps

Two experiments, not one, because demand and feasibility are separate risks:

**1. Demand — five conversations** with people running multi-site operations. Ask the
disconfirming question, not the flattering one: *"What did you spend money on in the last twelve
months to find out how your sites differ, and who owned that budget?"* — not "do you know how
your sites differ?", which everyone answers thoughtfully and nobody funds.

**2. Feasibility — one comparability test.** Interview two people about the same process and
attempt to align the outputs by hand. This can be run this week, without a customer, and it
attacks the risk that decides whether the product exists.

## Key Risks

| Risk | Why it matters |
|---|---|
| **Comparability** | The hardest technical problem and the only candidate moat are the same object. Capture and Compare pull against each other: constrain enough to align outputs and you surface only what you knew to ask; stay open enough to surprise and outputs stop aligning. Architectural, not a tuning parameter. |
| **Artifact rate** | If 180 of 200 reported divergences are naming and granularity artifacts, the buyer must do the manual analysis we sold them out of — and pay a subscription for it |
| **Intra-site variance** | Two experts at one site also diverge. Until "this site does X" is separable from "this person does X," cross-site findings are uninterpretable. No sampling design exists |
| **Self-report** | Process mining exists *because* asking people produced answers that didn't match reality. We must sell rationale, not fact |
| **Accountability gap** | What buyers purchase from consultants is a named human who faces the auditor. "Cheaper and faster" loses to "someone signs it" |
| **No n=1 value** | Value requires multiple sites and a leadership mandate before a single unit exists. No land-and-expand, no bottom-up motion |
| **Absorption** | The likeliest failure is not that this fails — it is that it works moderately and becomes a feature of an eQMS or mining suite |

## Deferred but Live

Not risks to monitor — questions with no current answer: works-council and GDPR consent for
recording employees (Poland is in our own example); hallucination liability in documents that
instruct physical work; trade-secret and data-residency posture for the customer's most
sensitive operational IP; ontology cold start, where customer one pays most and receives least;
consultants as *channel* rather than only as competitor; and what the product does after the
insight — "here is how you differ" opens a political fight it has no role in, and insight
products that don't reach a decision don't renew.
