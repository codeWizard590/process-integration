# Problem & Pain Points — Working Draft

**Project:** Process Integration — interview-driven SOP generation and cross-region gap analysis
**Author:** Sunny
**Prepared by:** Mary (Business Analyst)
**Date:** 2026-07-20
**Revised:** 2026-07-20 (v2 — after adversarial review and citation audit)
**Status:** Draft — reference document for pitching. Not yet validated with real customers.

---

> **Citation audit note (v2).** The first draft of this document carried four broken claims: a
> misattributed $180k figure, a Gartner attribution that traces to vendor-sponsored content, a
> discovery cost figure that contradicted its own source, and — worst — a **fabricated
> quotation** presented as a real quote from a named source. All four have been removed or
> replaced. Nothing below is now cited to a source that does not verifiably say it.

---

## Purpose of This Document

A generic, segment-neutral articulation of the problems this product addresses, written so any
enterprise with multi-site operations can recognise itself in it, and so every claim traces to
evidence rather than assertion.

Each pain point follows the same shape:

> **What it looks like** → **What it costs** → **Why existing approaches don't solve it** →
> **How we address it**

---

## The One-Paragraph Problem

Large organisations do not know how their own processes run. The same nominal process — onboard
a supplier, close the month, release a batch, handle a claim — executes differently in every
region, and the authoritative version lives in the heads of a few experienced people rather
than in any document or system. When those people leave, the knowledge leaves. When an auditor,
an ERP migration, or a consolidation programme arrives, the organisation discovers it cannot
describe itself. Existing remedies are either expensive and non-recurring (consultants) or
blind to the part that matters most (log-based process mining).

---

## Pain Point 1 — Process Knowledge Lives in People, Not Systems

**What it looks like**

The real process is unwritten. It exists as "ask Priya, she knows how the Chennai plant actually
does it." Tribal knowledge is unwritten information, process logic, or know-how that isn't
documented or stored in any central system
([Collaboris](https://www.collaboris.com/tribal-knowledge/)). Critical process knowledge sits
scattered across emails, contracts, CRM records, tickets, spreadsheets, and internal tools
rather than anywhere authoritative
([EMA](https://www.ema.ai/additional-blogs/addition-blogs/document-business-processes-ai-tools)).

**What it costs**

Manufacturing faces roughly **2.8 million worker retirements by 2033** (Manufacturing Institute
/ Deloitte), and replacing a single skilled worker costs **$20,000–$40,000** before any
knowledge transfer occurs. The knowledge itself is not in that number — it leaves unpriced.

> ⚠️ Earlier drafts cited "$180,000 per retiring 30-year technician." **That figure has been
> removed.** It was misattributed, traces to a CMMS vendor's illustrative example rather than
> research, and its own published components sum to $273,000 rather than $180,000. Do not use it.

**Why existing approaches don't solve it**

Asking experts to "write it down" fails reliably. The people holding the knowledge are the
busiest in the operation, documentation is not their job, and — critically — they cannot see
which parts of what they do are non-obvious. Expertise is invisible to the expert. Wikis give
you somewhere to put knowledge, not a way to extract it.

**How we address it**

Structured interviews as the capture mechanism. We meet the expert where they already are —
talking about their work — and the system writes the document, not the expert who was never
going to.

**Counter-argument we must answer:** process mining exists *because* asking people how a
process runs produced answers that didn't match reality. Self-report is the weakest evidence
class available. Our answer has to be that we capture *rationale*, which observation cannot
recover — not that we capture *fact* better than logs do. We do not.

---

## Pain Point 2 — The Same Process Runs Differently Everywhere

**What it looks like**

Process harmonization means standardizing process variants executed by different business units
across countries or regions ([IGI Global](https://www.igi-global.com/gateway/chapter/36577)).
In practice, different facilities develop different ways of working, producing varying outcomes
and an inability to scale improvements across the enterprise
([Capgemini](https://www.capgemini.com/news/client-stories/the-human-side-of-process-standardization/)).

The vivid version: an industrial group does not have one OEE, it has many. Each site developed
its own interpretation of the same indicator, producing **"an industrial Tower of Babel where
everyone speaks their own language"**
([TeepTrak](https://teeptrak.com/en/oee-multi-site-harmonisation-performance-industrielle/)).

**What it costs**

1. **Improvements don't propagate.** A fix that works in one plant cannot be rolled out because
   nobody can express the delta between that plant and the others.
2. **Benchmarking is meaningless.** Sites measuring differently produce noise, and decisions get
   made on it anyway.
3. **Consolidation stalls.** Shared-services migration and post-merger integration both require
   knowing what varies before work can move.

**Why existing approaches don't solve it**

Not all variance is waste. Divergent regulation makes a single global model impossible — GDPR
in Europe versus fragmented Asian data law is the standing example
([Europe HR Solutions](https://europe-hr-solutions.com/resources/global-harmonization-vs-local-adaptations/))
— and what works at headquarters doesn't translate to the site floor
([Kahuna](https://kahunaworkforce.com/multi-site-quality-standardization/)). The goal is not
elimination of variance but **visibility into it**, so an organisation decides deliberately
which differences to keep.

**How we address it**

Because we capture the same process from multiple sites through a consistent structure, the
variants become comparable. We produce explicit gap analysis: where regions agree, where they
diverge, and why each site says it works its way.

**⚠️ This is also our hardest unsolved problem.** See Pain Point 5 and the Comparability
section below — the capability that differentiates us is the one we cannot yet deliver.

---

## Pain Point 3 — Documentation Is Born Obsolete

**What it looks like**

Processes evolve faster than manuals. By the time a 50-page SOP is approved and uploaded, the
software has changed
([EMA](https://www.ema.ai/additional-blogs/addition-blogs/document-business-processes-ai-tools)).
Once staff learn the library is unreliable, they stop consulting it.

**What it costs**

A dead SOP library is worse than none. It absorbs budget, satisfies auditors superficially, and
gives leadership false confidence while the real work proceeds by workaround.

**Why existing approaches don't solve it**

The economics forbid maintenance. If producing the document costs weeks of expert and analyst
time, refreshing it annually is unaffordable. The update cycle is a cost problem, not a
discipline problem.

**How we address it — and the honest limit**

Collapsing generation cost makes re-documentation viable. **But refresh cost is not generation
cost.** It is expert time plus review plus change control plus retraining records — and in
regulated environments those dominate, and we touch none of them. We solve perhaps half of this
pain, and it is the cheaper half. Claiming otherwise will not survive a quality manager.

---

## Pain Point 4 — Discovery Today Is Slow, Manual and Expensive

**What it looks like**

Process discovery still relies heavily on spreadsheets, stakeholder interviews, and individual
consultant knowledge — an approach difficult to scale cost-effectively
([Evoke Technologies](https://www.evoketechnologies.com/blog/business-process-management-companies/)).

> ⚠️ Earlier drafts attributed "80% of companies still use manual process discovery" to
> **Gartner**. **Attribution removed** — it traces to a vendor-sponsored CIO BrandPost with no
> locatable report ID, recirculated vendor-to-vendor. Do not put Gartner's name on it.

**What it costs**

Practitioners commonly scope discovery at **four to six weeks** with a small specialist team,
typically **5–15% of total project cost**
([SolveIt](https://solveit.dev/blog/why-you-need-discovery-phase),
[NIX United](https://nix-united.com/blog/discovery-phase-stages-values-and-challenges/)).

> ⚠️ Earlier drafts said engagements "start around $30,000." **Removed** — the cited source
> actually says $8,000. Note also that all these figures come from agencies selling discovery
> engagements. They are price lists, not benchmarks, and describe *software project* discovery
> rather than operational process documentation. Treat as weak.

Where the time goes matters more than the price: discovery produces insight quickly, and what
consumes weeks is **converting insight into the artifacts implementation teams need**
([Brooks](https://medium.com/@avery.brooks_59610/from-discovery-to-deliverables-2026-how-consulting-teams-turn-process-insights-into-ed472aa9ea19)).

**How we address it**

We automate the expensive half. The interview still happens; generation of the structured SOP
is instant rather than a multi-week analyst task.

**Counter-argument we must answer:** what the buyer purchases from a consultant is
**accountability** — a named human who sits across the table from the auditor. Software cannot
supply that. "Cheaper and faster" loses to "someone signs it."

---

## Pain Point 5 — Process Mining Cannot See the Human Layer

**What it looks like**

Process mining requires event logs — this is definitional, not criticism. Van der Aalst, the
field's founder, defines it as extracting knowledge from event data recorded by information
systems. The corollary: activity no system records is invisible.

Where a process runs on verbal agreements, paper forms, and informal decisions, **"there is no
data to analyze"** ([SI Labs](https://www.si-labs.com/en/articles/process-mining/) — verbatim).
Event logs routinely miss events, cases, and timestamps, so they "do not match the real
execution of cases" ([ACM JDIQ, *Process-Data Quality*](https://dl.acm.org/doi/10.1145/3613247)).
Peer-reviewed work on workarounds establishes both that workarounds cause mismatch between
execution and event data, and that **mixed methods — interviews plus observation plus mining —
are needed to find them** ([Beerepoot et al., 2023](https://www.sciencedirect.com/science/article/pii/S2667096823000101)).

That last citation is the one to lead with. It is peer-reviewed, neutral, and reaches our
thesis independently.

> ⚠️ Earlier drafts quoted a source concluding process mining "is most effective when combined
> with qualitative approaches that capture human perspectives and informal workarounds," and
> called it our product description written by the market. **That quotation was fabricated.**
> No source says it. The Beerepoot citation above makes the same point and is real. Use it.

**What it costs**

Organisations invest in mining and still cannot explain regional divergence, because divergence
lives in judgement calls no system recorded.

**Why the gap is narrower than it looks — read this before pitching**

Task mining (Celonis, UiPath, Skan, Soroco, Microsoft) already captures desktop activity and
produces cross-site variant analysis — continuously, without consuming expert time, and without
self-report bias. For office and back-office work that covers most of the "invisible manual
layer." For variance mapping specifically, buyers want *what*, not *why*, and observed beats
recalled.

**This matters most for shared services**, which is desktop work and is exactly where task
mining already sells.

The residual gap that neither mining nor task mining reaches: **plant-floor physical work,
phone calls, paper, and decision rationale.** That is largely manufacturing shop floor — where
the incumbent is not process mining at all, but connected-worker platforms: Tulip, Parsable,
Dozuki, GembaDocs, Vsight. We must know these competitors. Choosing process mining as our foil
because it is rhetorically easy to beat, while ignoring who actually sells into our top-ranked
buyer, is self-deception.

**How we address it**

Complementary to process mining, never competitive. Mining covers the logged layer; we cover
rationale it structurally cannot recover. But scope the claim honestly to the residual gap —
not to the whole manual layer.

---

## Pain Point 6 — Compliance and Audit Exposure

**What it looks like**

In regulated environments the SOP is a legal artifact. QMS harmonization across sites is a
recognised discipline
([PQE Group](https://blog.pqegroup.com/gxp-compliance/foundations-and-drivers-of-qms-harmonization-the-why)),
and validation practice explicitly balances global standards against local needs
([ISPE](https://ispe.org/pharmaceutical-engineering/ispeak/harmonization-validation-balancing-global-standards-local-needs)).

**⚠️ This pain point may be a blocker, not a driver — and the reversal is severe**

In a GxP environment, an expert describing how they *actually* work — where that diverges from
the approved SOP — is **on the record describing a deviation**. Our central value proposition
(what really happens versus what's documented) becomes, in the most regulated segment, a
generator of discoverable evidence of non-compliance. Quality and Legal will see this within
ninety seconds of a demo.

Three further constraints in the same segment:

- **The product becomes a GxP computerized system**: CSV/CSA, 21 CFR Part 11, EU Annex 11,
  ALCOA+ data integrity, audit trail, supplier qualification. That is not something an
  unvalidated LLM pipeline satisfies.
- **Hallucination carries physical liability.** A generated SOP with a fabricated or silently
  omitted step, in pharma or food manufacturing, has product-quality and safety consequences.
- **Works councils and GDPR.** Our own example is Chennai and Poland. Poland is the EU.
  Recording employees describing their work engages GDPR lawful basis and, in Germany and much
  of the EU, works-council co-determination over systems capable of monitoring performance
  (BetrVG §87). This is a gating precondition for deployment, not a risk line.

**Conclusion:** regulated manufacturing is plausibly the **hardest** segment to enter, not the
easiest. The presence of budget is not the same as the presence of an open door.

---

## The Comparability Problem — Named Separately Because It Is the Product

Cross-site gap analysis only works if two interviews about "the same" process produce
structurally comparable output. This is not a risk row. It is the product, and it is unsolved.

**Capture and Compare pull against each other.** Comparable output requires constraining the
interview to a fixed reference model — you can only align what the schema anticipated. But the
stated value is capturing what nobody wrote down: the unanticipated, the local workaround, the
"obvious" step the expert omits. Constrain enough to compare and you surface only what you
already knew to ask; stay open enough to surprise and outputs stop aligning. This is
architectural, not a tuning parameter.

**Semantic, not structural, is the hard part.** A consistent interview structure produces
consistent *headings*. Sites use different names for the same step, the same name for different
steps, and decompose at different granularity — one site's single step is another's five.

**The predictable failure mode:** the tool reports 200 divergences; 180 are naming and
granularity artifacts. The buyer cannot separate real from artifact without doing the manual
analysis the product was sold to eliminate.

**Intra-site variance contaminates the signal.** We have silently assumed one expert per site.
Interview two people at the same site and you get divergence. Until we can distinguish "this
site does X" from "this person does X," every cross-site finding is uninterpretable. We have no
sampling design and no ground truth.

**Cross-lingual makes it strictly harder.** Deferring multi-language defers the actual product,
given the premise is cross-region.

**The tractable path shrinks the business.** Anchor to an existing reference model for one
narrow process family in one industry — APQC PCF, ISA-95, a specific GxP procedure class. That
works. It also caps addressable market per ontology and makes each new process type a services
engagement. That may be the right business; it is not the business described so far.

---

## Summary Table

| # | Pain Point | Our Answer | Honest Status |
|---|---|---|---|
| 1 | Knowledge lives in people | Interviews extract tacit knowledge at source | Self-report is weak evidence; we sell rationale, not fact |
| 2 | Same process differs everywhere | Explicit cross-site gap analysis | Blocked on comparability |
| 3 | Documentation born obsolete | Cheap enough to refresh | Solves the cheaper half only |
| 4 | Discovery slow and expensive | Automate synthesis, keep the human half | Loses to "someone signs it" |
| 5 | Mining can't see human steps | Cover rationale logs can't recover | Gap is narrower than pitched; task mining takes most of it |
| 6 | Compliance exposure | Current, comparable docs with rationale | May invert into a blocker |

---

## The Positioning Sentence

> Process mining tells you what your systems recorded. We tell you *why* your people do what
> they do — across every region — and show you where those reasons disagree.

Note the revision: **why**, not **what**. Claiming to tell buyers what people do puts us in a
fight with task mining that we lose. Rationale is the defensible claim.

---

## The Strongest Argument Against Building This

Recorded because a pitch that cannot answer it is not ready.

**The product has no value at n=1, and every path to n>1 is gated.** Output requires multiple
sites, multiple experts' time, and a leadership mandate — before a single unit of value exists.
A single-site pilot yields an SOP, which Scribe already produces. So there is no land-and-expand
motion, no bottom-up adoption, no cheap proof of value. Every deal is top-down, multi-region,
and gated by IT, Legal, and works councils.

The recurring-revenue story then fails on its own terms: re-documentation happens annually at
best, so this is a one-shot purchase unless it becomes the system of record for SOPs — but
approval workflow, versioning, e-signature, and regulatory lifecycle are what an eQMS owns and
are precisely why customers keep paying Veeva or MasterControl.

**Net: this may be a feature of an eQMS, a connected-worker platform, or a process mining
suite, drawn as a company.** The risk is not that it fails; it is that it works moderately and
gets absorbed.

---

## Open Questions

- [ ] **Comparability.** The hardest technical problem and the only candidate moat are the same
      object. Can it be solved without collapsing into per-industry services?
- [ ] **Which single process type** for v1? This determines whether comparability is tractable
      and is the most consequential undecided item.
- [ ] **Quality ceiling.** Generated SOP versus skilled analyst — untested.
- [ ] **Expert willingness**, including the deviation-disclosure problem.
- [ ] **Consultants as channel, not just competitor.** The Big 4 have the buyer relationship and
      the accountability customers actually purchase — and the same LLM tooling. Selling *to*
      them is an unexplored GTM.
- [ ] **Ontology cold start.** Customer one pays most and receives least.
- [ ] **Trade secret and data residency.** Undocumented process knowledge is the customer's most
      sensitive operational IP, routed through a third-party model. No posture defined.
- [ ] **What happens after the insight?** The product ends at "here is how you differ" — the
      opening move in a political fight it has no role in. Insight products that don't reach a
      decision don't renew.

---

## Evidence Quality Note (v2)

Every claim above has been checked against its source. Removed: the $180k figure
(misattributed, arithmetic fails), the Gartner attribution (vendor-sponsored origin), the
$30,000 discovery figure (source says $8,000), and a fabricated quotation.

Surviving quantitative claims come from agencies and vendors with commercial interest —
directional, not audit-grade. The process-mining limitation claims are now cited to
peer-reviewed and definitional sources and are the safest material in this document.

**Better disconfirming discovery question.** Rather than "how do you know your Chennai and
Poland teams work the same way?" — which invites a thoughtful "we don't" from everyone,
including people who will never spend a dollar — ask: **"What did you spend money on in the
last twelve months to find out, and who owned that budget?"**
