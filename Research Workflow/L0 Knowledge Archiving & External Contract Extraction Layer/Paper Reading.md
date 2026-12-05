# Paper Reading Notes (Claim-Oriented)

---

## Note Tier — decide before filling anything

Most papers do not deserve this template. Filling it for every paper is what makes people stop taking notes altogether, and an abandoned protocol records nothing.

Default to the light tier. Escalate only on the conditions below.

| Tier | Content | Storage |
|---|---|---|
| **T1 — One-line** | Title + one sentence | Two lines in a running list |
| **T2 — Full** | Everything below this section | One file per paper |

### T1 sentence grammar

> **[Title] — [does what] to fix [limitation of what], shown by [evidence type].**

One sentence, no `and`. If the paper genuinely has two contributions, it is a T2 candidate.

### Escalation rule

Tier follows the paper's structural role, as classified in [Literature Review Organization Protocol](Literature%20Review%20Organization%20Protocol.md):

| Layer | Tier | Reason |
|---|---|---|
| **L0** — Direct baselines | T2 | Appears in the results table; you will be asked to differentiate |
| **L2.5** — Mechanism / theory overlap | T2 | Supports or threatens your mechanism; rigor is judged here |
| **L1 / L2 / L3 / L4** | T1 | Cited, not defended |

Escalate a T1 paper on contact with either trigger:

- it becomes a direct comparison, or
- you need to cite a *specific claim* from it rather than its existence.

Escalation is cheap; the one-line note already contains the delta, so the full template starts from a known claim rather than a blank page.

### Why one line is usually enough

Within a single line of work — the default entry mode in [Literature Selection Strategy](Literature%20Selection%20Strategy.md) — each paper is a response to the previous one. The delta per paper is small by construction, because that is what makes the chain publishable as separate papers. A whole section of prose to capture one delta is over-storage, and it hides the delta rather than exposing it.

### The diagnostic signal

> **If the one sentence will not come out, the paper is not complex — a prerequisite is missing.**

This is the useful half of the rule. A stuck sentence is a locatable gap, not a vague feeling of difficulty.

When it happens, do not push through the paper. Identify the concept blocking the sentence, go write or read it in `Technical Notes/`, then come back and write the line. Reading a paper on top of a missing prerequisite produces a note that records vocabulary instead of a claim — and that note will not be re-readable in three months.

Record the gap either way: the concept you had to go learn is more reusable than the paper that exposed it.

> Rare exception: a paper that genuinely introduces two independent contributions. Treat suspected exceptions as prerequisite gaps first — that is the far more common cause.

---

## Paper Information
- **Title**:
- **Authors**:
- **Venue / Year**:
- **Research Area**:
- **Paper Type**: ☐ Method ☐ Theory ☐ Empirical ☐ System ☐ Survey

---

## 🎯 Central Claim *(one falsifiable sentence — no “and / as well as”)*

> **If I cite this paper once, what exact statement am I citing?**

- **Claim**: *This paper claims that …*

- **Type**: ☐ Method superiority ☐ Conceptual reframing ☐ Theoretical guarantee ☐ Empirical finding ☐ Diagnostic / negative result

- **Scope**:
  - **Applies to**: *(task / data / setting)*
  - **Assumes**: *(key assumptions, ≤ 1 sentence)*
  - **Does NOT claim**: *(explicit non-claim, ≤ 1 sentence)*

---

## 🧠 Abstract Pre-Read *(fill before reading full paper)*

| | |
|---|---|
| **Did** | What did they do? |
| **vs.** | Better than what? |
| **Shows** | What should I believe? |
| **When** | Under what conditions? |

> **Draft Claim**: By doing ___, this paper shows ___ compared to ___ under ___.

---

## R — Research Question *(what must be true for the claim to matter?)*

- **Problem**: *(1 sentence)*
- **Gap**: existing methods fail because ___ → this blocks the claim by ___
- **Formal Objective** *(if applicable)*: 
  $$\min_\theta \mathcal{L}(f_\theta(x), y)$$

---

## 🧩 Assumption Decomposition *(what must the claim presuppose — read before the Insight)*

> Surface the premises the claim rests on **before** accepting the proposed mechanism, so an unsound premise is caught before it contaminates the Insight. Full validity judgment is deferred to the post-Experiments Evaluation section; here only list and give a preliminary realism flag.

- **Stated premises** *(extracted from claim, gap, and objective)*:
- **Candidate implicit premises** *(unstated but required by the argument)* — probe: data-generating premises (independent and identically distributed data, no distribution shift), causal-structure correctness, metric–objective alignment, fair baseline implementation, oracle access:

| Premise | Stated / Implicit | Preliminary realism | Boundary it sets on the claim |
|---|---|---|---|
| | ☐ Stated ☐ Implicit | ☐ Plausible ☐ Doubtful | |

- **Premise the Insight must respect**: *(the one the mechanism cannot contradict)*

---

## I — Insight *(why should the claim be true — and is it consistent with the premises above?)*

- **Mechanism**: *(1 sentence — core causal intuition)*
- **Non-obvious because**: *(what prior work missed, ≤ 1 sentence)*
- **Links to claim**: *(direct causal chain, ≤ 2 sentences)*

---

## C — Contributions *(which part of the paper supports which part of the claim?)*

| Contribution | Claim Relation |
|---|---|
| **Primary**: | ☐ Claim-critical |
| **Secondary**: | ☐ Claim-supporting |
| **Auxiliary**: | ☐ Claim-irrelevant |

---

## H — How It Works *(how is the claim operationalized?)*

**Objective**: 
$$\min_\theta \mathcal{L}(f_\theta(x), y)$$
**Key assumptions for claim to hold**:

**Algorithm** *(only steps that matter for the claim)*:
1.
2.
3.

- **Claim hinge**: *(which step, if removed, breaks the claim?)*

**Complexity**: Time: · Space: · Deployment constraint:

---

## 🔬 Experiments *(one sentence per experiment — compress, don't transcribe)*

> Fill from figures/tables first, prose second. Guide: [Experiment Reading Protocol](Techniques/Experiment%20Reading%20Protocol.md).
> Sentence grammar:
> **[Exp] varies [IV] and measures [DV]; result [direction/magnitude]; supports [sub-claim] as [Verified / Indirect / Untested / Needs-extra]; alternative not ruled out: [X].**

| # | Exp (Fig/Table) | Compressed sentence |
|---|---|---|
| 1 | | |
| 2 | | |
| 3 | | |

*(Add rows as needed. Experiments unrelated to my question: fill IV/DV only, mark evidence as "not read closely".)*

- **Evidence tally**: Central claim decomposes into ___ sub-claims → ___ Verified · ___ Indirect · ___ Untested · ___ Needs-extra
- **Claim weakens when**:
- **Strongest untested sub-claim** *(the gap worth remembering)*:

---

## 🔍 Claim–Evidence Check

- Central claim directly tested? ☐ Yes ☐ No ☐ Only sub-claims
- Support type: ☐ Empirical ☐ Theoretical ☐ Mixed
- Fairness flag *(pick any that apply)*: ☐ Baseline weak ☐ Metric ≠ claim ☐ Ablation changes >1 factor ☐ Single seed / no CI ☐ Best-of-N reported
- **Weakest link if challenged**: *(1 sentence)*

---

## 🧩 Assumption Evaluation & Verdict *(does the claim's logical foundation hold?)*

> Completes the decomposition recorded before the Insight section. With method and experiments now read, finalize each assumption's validity. This evaluates whether assumptions are sound, not only whether they were tested.

### Stated Assumptions *(written explicitly by the authors)*

| Assumption | Realistic in target setting? | Consistent with other claims? | Violated when? | Claim degradation if violated |
|---|---|---|---|---|
| | ☐ Yes ☐ Partly ☐ No | ☐ Yes ☐ No | | |

### Implicit Assumptions *(unstated premises the claim silently depends on)*

> Carry over candidates flagged before Insight, then add premises that surfaced while reading the method. Common locations: data-generating premises (independent and identically distributed data, no distribution shift), causal-structure correctness, metric–objective alignment, fair baseline implementation, oracle access (ground-truth labels, perfect tuning), and scale or compute conditions.

| Implicit Assumption | How I surfaced it | Realistic in target setting? | Claim degradation if violated |
|---|---|---|---|
| | | ☐ Yes ☐ Partly ☐ No | |

### Logical Verdict

- **Most load-bearing assumption** *(claim collapses without it)*:
- **Least defensible assumption** *(weakest on realism or consistency)*:
- **Support status of the load-bearing assumption**: ☐ Proven ☐ Empirically supported ☐ Asserted only ☐ Contradicted by evidence
- **Net judgment**: ☐ Logically sound ☐ Conditionally sound *(state condition)* ☐ Unsound — *(1 sentence reason)*

---

## 🔑 Final Claim *(post-reading, one sentence)*

> *This paper shows that …*

*(If differs from draft claim, note why in ≤ 1 sentence.)*

---

## 🧾 Citation-Ready

> “Author et al. (Year) show that …”

---

## ✍️ Takeaways *(optional)*

- **Claim framing**: How is confidence calibrated?
- **Experiment storytelling**: Which experiment answers which doubt?
- **My work**: Which section of mine is currently claim-weak?

---

## 🏷️ Tags
- #core-claim:
- #method:
- #theory:
- #empirical:
