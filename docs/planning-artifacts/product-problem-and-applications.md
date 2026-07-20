---
title: "Process Integration — Problem Statement, Pain Points & Applications"
status: draft
created: 2026-07-20
author: Sunny
prepared_by: Mary (Business Analyst)
---

# Process Integration
## Problem Statement, Pain Points & Applications

> **Status.** No customer engaged yet. This document describes the problem the product
> addresses and where it applies. It is written to be pitched from and argued with, not
> treated as settled fact. Everything marked `[ASSUMPTION]` is reasoned inference awaiting
> validation with a real buyer.

---

## 1. What the Product Does

The user supplies a small specification:

- **Process name**
- **Department**
- **Division within the department**
- **Process description**

From that, the system generates an interview — a structured question set for that specific
process — and assigns it to **multiple contributors**: the people who actually perform the
work.

Each contributor answers independently. From their combined responses the product produces:

| Output | What it is |
|---|---|
| **Process flow diagram** | A Mermaid chart of the process as described |
| **SOP** | A structured standard operating procedure |
| **SOP analysis** | Assessment of the generated procedure |
| **Variance map** | Where contributors' answers diverged from one another |

### The core idea in one line

**Ask several people the same questions about one process, then show where their answers
don't match.**

Everything else is packaging around that. The variance map is the product; the SOP and the
diagram are the artifacts it produces along the way.

### Why the design works

Because every contributor answers the **same generated question set**, their responses are
comparable by construction. Alignment is not computed after the fact by matching free-form
documents — it is guaranteed by the structure of the interview itself.

This matters. The standard failure of process-comparison approaches is that two independent
accounts of "the same" process cannot be aligned: different vocabulary, different granularity,
different ordering. A shared question set removes that problem at the root.

**The accepted trade-off:** the product surfaces variance only in what the questions thought to
ask. A practice every contributor shares but nobody was asked about stays invisible. An
open-ended closing question ("what have we missed?") is the cheap mitigation and the best
source of question-set improvement over time.

---

## 2. Problem Statement

**Organisations do not know how their own processes actually run — and they do not know that
they don't know.**

Three facts compound:

1. **The real process is unwritten.** What exists on paper, if anything, is out of date. The
   working version lives in the heads of the people doing the job.
2. **Nobody has ever compared accounts.** Because the process was never captured from more
   than one person, the organisation has no way to discover that its people describe the work
   differently.
3. **Everyone assumes alignment.** Managers believe their team works one way. The team does
   not. The gap surfaces only when something breaks — an audit, a resignation, a failed
   handoff, a stalled automation project.

The cost is not the missing document. The cost is **decisions made on the assumption of a
consistency that does not exist**: training built on one person's version, automation scoped
against a process nobody actually follows, and improvements that fail because they were
designed for a process only half the team was running.

---

## 3. Pain Points

### 3.1 Nothing is written down

The process exists as "ask Priya, she knows how it works." Tribal knowledge is unwritten
information, process logic, or know-how not documented or stored in any central system
([Collaboris](https://www.collaboris.com/tribal-knowledge/)). Critical knowledge sits scattered
across emails, tickets, spreadsheets, and chat rather than anywhere authoritative
([EMA](https://www.ema.ai/additional-blogs/addition-blogs/document-business-processes-ai-tools)).

**Why it persists:** starting from zero is daunting enough that nobody starts.

### 3.2 Writing it down is too expensive

The people who hold the knowledge are the busiest in the operation, documentation is not their
job, and — critically — **they cannot see which parts of what they do are non-obvious.**
Expertise is invisible to the expert. Asking someone to "write up the process" reliably
produces nothing, or produces a sanitised version of the official process rather than the real
one.

**Why it persists:** it is a cost problem, not a discipline problem. Wikis provide somewhere to
put knowledge, not a way to extract it.

### 3.3 Documentation is obsolete on arrival

Processes evolve faster than manuals. By the time a long SOP is approved and published, the
system or the workflow has changed
([EMA](https://www.ema.ai/additional-blogs/addition-blogs/document-business-processes-ai-tools)).
Once staff learn the library is unreliable, they stop consulting it — and a document library
nobody trusts is worse than none, because it creates false confidence.

### 3.4 The team is not as consistent as it believes

This is the pain nobody currently sees, because no tool makes it visible. Four people in one
department will describe the same process differently — different steps, different order,
different approval thresholds, different exception handling. Some of that is harmless. Some of
it is a defect waiting to happen.

**Why it persists:** the comparison has never been made, so the divergence has never surfaced.

### 3.5 One person is a single point of failure

Only one individual knows how something really works. They go on leave, resign, or retire, and
work stops or degrades. Manufacturing alone faces roughly **2.8 million worker retirements by
2033** (Manufacturing Institute / Deloitte); replacing a skilled worker costs **$20,000–$40,000**
before any knowledge transfer occurs — and the knowledge itself is not in that figure.

**Why it persists:** organisations cannot see their dependency until it materialises.

### 3.6 You cannot automate what you cannot describe

Every automation and AI-agent initiative stalls in the same place: mapping how the work
actually happens today. Process discovery still depends heavily on spreadsheets, stakeholder
interviews, and individual consultant knowledge — an approach that is difficult to scale
cost-effectively
([Evoke](https://www.evoketechnologies.com/blog/business-process-management-companies/)).
Practitioners commonly scope discovery at four to six weeks with a small specialist team,
typically 5–15% of total project cost
([SolveIt](https://solveit.dev/blog/why-you-need-discovery-phase),
[NIX United](https://nix-united.com/blog/discovery-phase-stages-values-and-challenges/)).

Note where the time goes: discovery produces insight quickly, and what consumes weeks is
**converting insight into usable artifacts**
([Brooks](https://medium.com/@avery.brooks_59610/from-discovery-to-deliverables-2026-how-consulting-teams-turn-process-insights-into-ed472aa9ea19)).
That conversion is precisely what this product automates.

### 3.7 Training is inconsistent by default

New joiners learn by shadowing whoever is available, inheriting that person's version of the
process — including their errors and shortcuts. The organisation propagates variance one hire
at a time and never notices.

### 3.8 Handoffs fail in the gap between teams

Finance believes Procurement performs a step. Procurement believes Finance does. The work falls
between them. These disputes run on opinion and seniority because no one has evidence of what
each side believes.

### 3.9 Audit and compliance exposure

When an auditor asks how a process runs and three people give three answers, the inconsistency
is itself the finding. Current, consistent documentation is a legal artifact in regulated
environments, not an internal convenience
([PQE Group](https://blog.pqegroup.com/gxp-compliance/foundations-and-drivers-of-qms-harmonization-the-why)).

### 3.10 The system-log blind spot

For organisations that have invested in process mining: it requires system event logs by
definition, so activity no system records is invisible to it. Event logs routinely miss events,
cases, and timestamps and "do not match the real execution of cases"
([ACM JDIQ](https://dl.acm.org/doi/10.1145/3613247)). Peer-reviewed work establishes that
detecting workarounds and informal practice requires combining mining with qualitative methods
— interviews and observation
([Beerepoot et al., 2023](https://www.sciencedirect.com/science/article/pii/S2667096823000101)).

**Positioning consequence:** complementary to process mining, not competitive with it. Logs
record what a system saw. They cannot record why a person chose a path.

---

## 4. Applications — Where the Product Is Used

Ranked by strength of fit. `[ASSUMPTION]` — ranking is reasoned, not validated.

### 4.1 Pre-automation process discovery — strongest commercial fit

**Situation:** the organisation wants AI agents, RPA, or workflow automation and must first
establish how the process actually runs.

**Why it fits:** automation budgets are large and active. The as-is mapping phase is a known
bottleneck. This is the step immediately before work the customer has already committed to
funding — the easiest kind of spend to attach to.

**What the product delivers:** current-state flow, the SOP, and — uniquely — an explicit list
of where contributors disagree, which is exactly where automation will break if built on one
person's account.

### 4.2 ERP or system implementation

**Situation:** an SAP, Oracle, or similar rollout requires as-is documentation across many
departments before to-be design.

**Why it fits:** documentation is mandatory, the volume is high, and the current method is
consultant workshops measured in weeks.

**Caveat:** episodic. Project budget, not recurring spend.

### 4.3 First-time process documentation

**Situation:** a department has no usable documentation and needs a baseline.

**Why it fits:** the broadest scenario. Directly answers "starting from zero is too daunting."

**Caveat:** also the most crowded — SOP generation tools compete here. Lead with the variance
map, not the document.

### 4.4 Knowledge retention before a departure

**Situation:** a key person is retiring, resigning, or transferring.

**Why it fits:** urgent, dated, and emotionally legible to a manager. Interviewing the leaver
*plus colleagues* reveals what only they know — which is the actual risk, and something no
single-person interview can establish.

**Strong secondary output:** the variance map here is a **dependency map**.

### 4.5 Training and onboarding

**Situation:** new joiners learn by shadowing, inconsistently.

**Why it fits:** produces the canonical document *and* identifies which steps are taught
differently — so training effort concentrates where understanding actually diverges.

### 4.6 Handoff and role clarity disputes

**Situation:** two teams disagree about who owns a step, and work falls through the gap.

**Why it fits:** replaces an argument conducted on opinion with documented evidence of what
each side believes. Narrow, but unusually persuasive when it lands.

### 4.7 Post-incident investigation

**Situation:** a quality escape, compliance miss, or customer complaint has occurred.

**Why it fits:** answers "did everyone understand this process the same way?" directly. Root
cause is frequently divergent understanding rather than a broken step.

### 4.8 Multi-site and cross-region comparison

**Situation:** the same process runs at several sites, divisions, or regions.

**Why it fits:** the largest version of the problem. An industrial group does not have one
version of a metric, it has many — each site having developed its own interpretation, producing
what one source calls **"an industrial Tower of Babel where everyone speaks their own
language"**
([TeepTrak](https://teeptrak.com/en/oee-multi-site-harmonisation-performance-industrielle/)).

**Important framing:** the goal is **visibility into variance, not elimination of it.** Some
divergence is legitimate local adaptation — regulation differs, and what works at headquarters
does not always translate to the site floor
([Kahuna](https://kahunaworkforce.com/multi-site-quality-standardization/)). A product that
says "standardise everything" will be argued with by every site manager. A product that says
"here is exactly how you differ, and why — now decide deliberately" is one leadership can act
on.

### 4.9 M&A integration and shared-services migration

**Situation:** two merged organisations run the same function differently, or work is moving to
a shared-services hub.

**Why it fits:** variance is the direct blocker to consolidation. Nobody can move work they
cannot describe.

### 4.10 Audit and compliance readiness

**Situation:** current, consistent documentation is required and does not exist.

**Why it fits:** budget exists because the requirement is legal rather than discretionary.

**⚠️ Handle deliberately.** In strictly regulated environments (GxP pharma, medtech, food) a
contributor describing what they *actually* do — where that diverges from the approved SOP —
is on record describing a deviation. In those settings the product's core output can become
discoverable evidence of non-compliance, and Quality and Legal will raise it immediately.
Regulated industries are plausibly the **hardest** entry point, not the easiest, despite having
the clearest budget.

---

## 5. The Message to Lead With

> **You think your team does this one way. They don't.**

Every other pain in this document is a *documentation* pain, and documentation tools are
crowded — Scribe, Whale, ClearWork, Tango and others generate SOPs today. **None of them tell a
manager that their own people disagree.**

A manager can comfortably dismiss "you should document your processes." They cannot dismiss
four of their own team contradicting each other in writing.

**Supporting position:** process mining tells you what your systems recorded. This tells you
*why* your people do what they do — and where their reasons disagree.

---

## 6. Where the Product Does Not Fit

Recorded honestly, because a pitch that overclaims gets caught.

| Situation | Why it is a poor fit |
|---|---|
| **Purely screen-based work** | Screen-recording tools (Scribe, Tango) produce an accurate document faster and without expert time. The edge disappears where all work is clicks |
| **Single-person processes** | No contributors, no variance, no differentiated product |
| **Strictly regulated SOPs** | The deviation-disclosure problem above |
| **Organisations already satisfied** | If a department believes its documentation is fine, the product must first prove a problem they do not know they have |

**The sweet spot:** processes involving **several people, judgement calls, and handoffs** —
which describes most of operations, finance, HR, procurement, quality, and customer service.

---

## 7. The Product Question That Decides Quality

The variance map shows a divergence between two contributors. **What kind is it?**

| Type | Example | Value |
|---|---|---|
| **Real practice difference** | One genuinely performs an extra check | High — the finding the customer wants |
| **Understanding gap** | One contributor is simply wrong about the process | High — a training and risk finding |
| **Granularity difference** | One said "approve it"; another split it into three steps | Noise |
| **Vocabulary difference** | Same action, different words | Noise |

If all four appear undifferentiated in the output, users drown in false positives and stop
trusting the map — and they will then have to do manually the analysis the product was bought
to eliminate.

**Separating signal from artifact is probably where most of the product's real value sits.**
Even a rough split between "wording" and "substance" would materially change how usable the
output is.

---

## 8. Open Items

- [ ] **No customer engaged.** Everything here is reasoned inference. One real conversation
      outranks the whole document.
- [ ] **Which department and process type to build against first.** The most consequential
      undecided item — it determines how tractable the question generation is.
- [ ] **Variance classification** (Section 7) — unsolved, and likely the core of the product.
- [ ] **Interview format** — live conversational AI or async structured form. Affects follow-up
      depth and completion rates.
- [ ] **Contributor willingness.** Experts may resist documenting themselves, or may describe
      the official process rather than the real one — the same self-report weakness that caused
      process mining to exist.
- [ ] **Minimum contributors** for a meaningful variance map. Two produces disagreement without
      indicating which is typical.
- [ ] **Multi-language**, if divisions span regions. Strictly harder than same-language
      comparison.

---

## 9. Evidence Note

Citations above have been verified against their sources. Figures drawn from vendors and
consulting agencies are **directional, not audit-grade** — they come from parties with a
commercial interest and should be softened or replaced with primary research before appearing
in a customer-facing pitch.

The process-mining limitation claims (§3.10) are the strongest material here: they rest on
peer-reviewed and definitional sources rather than competitor marketing, and they are safe to
lean on.

**A better discovery question than "do you know how your sites differ?"** — which invites a
thoughtful "we don't" from people who will never spend money — is:

> **"What did you spend money on in the last twelve months to find out how your people actually
> work, and who owned that budget?"**
