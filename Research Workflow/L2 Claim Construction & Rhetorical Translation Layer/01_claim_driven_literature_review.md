# Claim-Driven Literature Review

---

## Core Idea

Literature review is not summarization — it is **risk control for claims**.

The output is not prose, but a structured understanding of what can and cannot be safely claimed:
- which claims are well-supported,
- which baselines are unavoidable,
- where novelty is at risk.

---

## Claim-Driven vs. Topic-Driven

**Topic-driven (avoid):** collect papers by topic → summarize → write related work afterward.
Problem: baseline expectations stay implicit; counter-evidence gets missed; problems surface at rebuttal.

**Claim-driven (this workflow):**
1. Formulate candidate claims
2. Search literature to test those claims
3. Record support, counter-evidence, and gaps
4. Update claims accordingly

Literature is evaluated by **what it implies for your claim**, not by topic membership.

---

## What Counts as a Claim

Any statement that will appear (explicitly or implicitly) in the paper, can be questioned by reviewers, and requires justification.

Types: background, methodological, empirical, limitation. All require scrutiny.

---

## Claim Lifecycle

1. **Working claim** — initial hypothesis or intuition
2. **Literature probing** — search for direct support, partial support, counter-examples
3. **Risk assessment** — scope of validity, likelihood of reviewer challenge
4. **Refinement** — restrict scope, soften language, reframe as motivation, or discard

A claim should never reach the paper unchanged without passing this process.

---

## How to Search

**Step 1: Write the claim as a single explicit sentence.**

Bad: "There are limitations in existing methods."
Good: "Existing tabular generators fail to improve downstream performance under distribution shift."

Search quality depends on claim precision.

---

**Step 2: Search by implication, not by keyword.**

Avoid: "tabular data generation", "synthetic data GAN"
Search instead for what would *contradict or validate* the claim:
- "synthetic data downstream task performance"
- "data augmentation under distribution shift"
- "importance weighting generalization failure"

This surfaces uncomfortable but necessary evidence.

---

**Step 3: Actively look for counter-evidence.**

A review is incomplete without answering: under what conditions does this claim *not* hold?
Finding counter-evidence early is a success, not a failure.

---

**Step 4: Search by artifact, not only by claim.**

Papers are not the only place prior work lives. An idea can be fully implemented and public without ever being written up — in which case a claim-level search will not find it, and you discover the collision at submission.

Search the code ecosystem for the same implication:

- issues, pull requests, and public forks of the repository you intend to build on
- the citing list of the paper whose insight you intend to use, filtered to your task
- recent arXiv listings in the target area, including unreviewed preprints
- the repository's own release notes and its authors' follow-up work

This matters most in Host-Graft mode, where it is a formal gate — see [../Utils/host_graft_mode.md](../Utils/host_graft_mode.md) — but the habit applies to any project with an open-source neighbourhood.

---

## What to Record

For each claim, document via the claim template:
- claim statement (current version)
- supporting literature (with a note on *how* each supports)
- counter-evidence and edge cases
- risk level: low / medium / high
- design implications for the project

---

## Bridge to Experimentation

The logical judgment built here is the entry condition for experiments, not a parallel track. The premises a claim draws from the literature become the **literature-grounded rationale** required before any experiment runs (see the pre-execution gate in [../L3 Engineering Contract Design & Coding/03_experiment_engineering.md](../L3%20Engineering%20Contract%20Design%20%26%20Coding/03_experiment_engineering.md)). An experimental hypothesis that cannot be traced back to a premise recorded here is not yet justified.
