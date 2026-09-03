# Baseline and Risk Control

---

## Core Principle

Baselines are **implicit reviewer expectations**, not just experimental comparisons.
A baseline is mandatory if a reasonable reviewer would ask: *"Why didn't you compare against X?"*
Missing or unjustified baselines is one of the most common rejection causes, even when the method is sound.

---

## Baseline Types

| Type | Definition | Key Risk |
|------|-----------|----------|
| **Historical** | Established, older methods | Omitting weakens credibility even if modern baselines are stronger |
| **State-of-the-Art** | Strongest known methods in comparable settings | Absence invites immediate rejection |
| **Conceptually Adjacent** | Different formulation, same core objective | Most dangerous to miss — may not share keywords, but reviewers notice |
| **Strong Non-Specialized** | Simple methods (ERM, classical augmentation, heuristic weighting) | If competitive, the claim must be reconsidered |

---

## Baseline Families, Not Flat Lists

Reason at the **family level** (e.g., "domain generalization methods"), not as individual papers.
Within each family: include at least one representative, or document exclusion with justification.
This prevents endless expansion while maintaining coverage.

---

## Coverage Checklist

For each major claim, ask:
- Does a baseline directly target this claim?
- Would a baseline trivially refute the claim if it performed well?
- Would excluding it appear selective or biased?

Any "yes" → baseline is likely mandatory.

---

## Risk Levels

| Level | Situation | Response |
|-------|-----------|----------|
| Low | Baseline included, expected to underperform | Proceed |
| Medium | Baseline included and competitive | Results may require scoping the claim |
| High | Baseline omitted or infeasible | Restrict claim, justify exclusion explicitly, or redesign |

---

## When to Exclude

Exclusion is acceptable only if the baseline:
- violates core assumptions of the problem setting,
- requires unavailable supervision or data, or
- is fundamentally incompatible with the task definition.

Exclusion must be documented and reflected in claim wording. Silence reads as oversight.

---

## Implementation Provenance

**Which** baselines are mandatory and **where their implementation comes from** are orthogonal decisions. Everything above governs the first. This section governs the second, and it applies in every project mode.

A baseline number is only as trustworthy as its source. Rank sources, and record the rank used for every reported number:

| Rank | Source | Risk |
|------|--------|------|
| 1 | Author-released code, at a pinned commit, run in your setting | Low |
| 2 | Numbers as reported in the original paper — **only** when the setting matches exactly | Low, but frequently misapplied |
| 3 | A widely used third-party implementation or standard evaluation harness | Medium; cite which one |
| 4 | Your own reimplementation from the paper text | **High — not usable by default** |

### Why rank 4 is presumed invalid

A reimplementation built from prose loses whatever the authors did not write down, and the omissions are invisible to you: every individual decision looked reasonable at the time. Meanwhile your own method receives sustained attention. Both errors bias the comparison in the same direction, producing a gain that does not exist. Effort asymmetry, not malice, is the mechanism.

### Reimplementation Validation Gate

A rank-4 baseline becomes usable only after this gate:

1. Run your reimplementation **in the original paper's own setting**, not yours.
2. Compare against the number that paper reports.
3. Record the absolute and relative gap.
4. Only a gap that is small **and explained** licenses transferring the implementation into your setting.

If the gate cannot be passed, the options are, in order of preference: find a rank-1/2/3 source instead; report the baseline with its provenance and gap stated explicitly; or restrict the claim's scope. Reporting a silently weak baseline is not among them.

### Practical rule

Prefer reading source code over reading method descriptions when the two are both available. The paper tells you what the authors meant; the repository tells you what produced their numbers. Where they disagree, the numbers came from the code.

Under Host-Graft mode this ranking also becomes a **host selection criterion** — see [../Utils/host_graft_mode.md](../Utils/host_graft_mode.md). Note the ordering constraint there: the mandatory baseline list is frozen *before* a host is chosen, so that implementation availability shapes the choice of host rather than the scope of the claim.

---

## Interaction with Claims

Strong claims demand stronger baselines. If a baseline weakens a claim, the correct response is to **refine the claim**, not remove the baseline.

Baseline planning must happen **before** large-scale experimentation. Late discovery of missing baselines is one of the most expensive failures in research.

---

## Common Failure Modes

- Selecting baselines based on ease of implementation
- Ignoring conceptually adjacent work
- Overfitting baseline choice to expected outcomes
- Treating reviewer feedback as the first baseline audit
- Reimplementing a baseline from paper text without validating it against that paper's own reported numbers
- Reporting a baseline number without recording which provenance rank it came from
- Letting the availability of implementations decide *which* baselines are mandatory, rather than *how* they are obtained
