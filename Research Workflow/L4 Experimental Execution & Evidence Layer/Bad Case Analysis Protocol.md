# Bad Case Analysis Protocol

---

## What This Document Covers

A reproduction that runs is not a finished step. The numbers tell you *whether* the method works; the cases it gets wrong tell you *why it is built the way it is* — and that is where a contribution comes from.

This protocol governs the step between "the host reproduces" and "I have a claim worth formalizing."

---

## The Distinction That Makes This Protocol Necessary

The [Layered Research Framework](../Layer-wise%20Research%20Workflow.md) already routes failures by layer: engineering issue → L3, conceptual issue → L1, overclaiming → L2. That is a **correction channel** — its purpose is to restore the intended state.

Bad case analysis is a different channel with the same starting point:

| | Correction channel | Generation channel |
|---|---|---|
| Question asked | What did I get wrong? | What does this failure reveal about the method's assumptions? |
| Success condition | The failure disappears | The failure is *explained* and becomes a stated limitation |
| Output | A fixed run | A candidate problem statement for L1 |
| Danger | — | Mistaking a bug for a phenomenon |

Both must be available, and the order is not negotiable: **run the correction channel first.** A bug misread as a scientific finding produces a claim with nothing under it, and the error is discovered at exactly the worst time.

### Example

Reproducing a retrieval-augmented method, accuracy collapses on long documents.

- *Correction reading*: the chunk size is misconfigured, or the tokenizer truncates. Fix it and the anomaly disappears — nothing was learned.
- *Generation reading*: with configuration verified, the collapse is a consequence of the method's fixed-budget retrieval assumption. Long documents violate a premise the method never stated. That sentence is a problem formulation, not a bug report.

The same observation supports both readings. Only elimination order tells them apart.

---

## Position in the Layer Graph

This protocol defines the one sanctioned upward edge in an otherwise downward graph:

```
L0 → L1 → L2
       ↓
       L3 → L4
            ⌐ controlled backflow ⌐
       L1 ←────────────────────────┘
```

The backflow is **controlled**, meaning:

- it carries a *candidate problem statement*, never a patch to an existing claim;
- it enters L1 through the normal front door — a new or revised formal spec version — not by editing a frozen artifact;
- every downstream artifact of the modified L1 version is invalidated and regenerated, exactly as in [Controlled Rollback](../Layer-wise%20Research%20Workflow.md).

Uncontrolled backflow is the failure this framework exists to prevent: quietly adjusting a claim so the observed bad cases stop contradicting it. That is not discovery, it is [objective redefinition](../Layer-wise%20Research%20Workflow.md) — the fourth separation principle.

---

## Entry Gate

Do not start until all three hold:

1. **The reproduction passes.** The host reproduces at least one headline number — G2 in [Host-Graft Mode](../Utils/host_graft_mode.md). Failure analysis on an unverified pipeline studies your own bugs.
2. **Outputs are stored per example.** Per-case predictions, targets, and enough input identifiers to retrieve the original — see [04_reproducibility_and_logging](../L3%20Engineering%20Contract%20Design%20%26%20Coding/04_reproducibility_and_logging.md). Aggregate metrics alone cannot be analyzed.
3. **A reference run exists.** At minimum the unmodified host. Without a comparison run, "bad case" means "hard example," which is a property of the dataset, not of the method.

---

## Procedure

### Step 1 — Define "bad" before looking

Write the selection rule first: the metric, the threshold, and the comparison set. Selecting cases after browsing them produces a set assembled to fit whatever story you already formed.

Three standard selection sets, in decreasing order of usefulness:

| Set | Rule | What it reveals |
|---|---|---|
| **Differential failures** | Baseline correct, method wrong | The cost the method pays — the most informative set, and the one reviewers ask about |
| **Shared failures** | Both wrong | Task or data ceiling, or a shared premise of the whole line |
| **Method failures** | Method wrong, baseline status unrecorded | Weakest; use only when no comparable baseline output exists |

### Step 2 — Separate defect from phenomenon

For each candidate case, exhaust the correction channel before admitting it to the generation channel:

- [ ] Data defect — mislabeled, malformed, duplicated, leaked from training
- [ ] Pipeline defect — truncation, encoding, padding, off-by-one in alignment
- [ ] Metric artifact — the metric penalizes an output a human would accept
- [ ] Variance — the case flips across seeds

**A case that flips across seeds is variance, not a phenomenon.** Check this explicitly; it is the single most common false positive, and it is cheap to test.

Cases surviving all four checks are admitted. Record the count that was eliminated at each step — that ratio is itself diagnostic of pipeline health.

### Step 3 — Cluster by hypothesized cause

Group the surviving cases by *why they fail*, not by surface similarity. Surface clustering ("all long inputs") describes the sample; causal clustering ("the fixed retrieval budget cannot cover the evidence span") states a mechanism and can be tested.

The test of a good cluster: **it predicts which unseen cases will also fail.** Write that prediction down before checking it.

For each cluster record:

| Field | Content |
|---|---|
| Cluster name | Mechanism, not surface feature |
| Size | Count, and share of total error |
| Hypothesized violated premise | Which assumption of the method does not hold here |
| Prediction | An unseen slice that should also fail |
| Prediction outcome | Confirmed / refuted — fill in after checking |

A cluster whose prediction is refuted is not a finding. Discard it and say so; a discarded cluster is a cheap loss, a published one is not.

### Step 4 — Connect to a premise

Take the surviving clusters to the assumption tables already built for the relevant papers in [Paper Reading](../L0%20Knowledge%20Archiving%20%26%20External%20Contract%20Extraction%20Layer/Paper%20Reading.md), and to the sentence written under *name one premise the line does not question* in [Literature Selection Strategy](../L0%20Knowledge%20Archiving%20%26%20External%20Contract%20Extraction%20Layer/Literature%20Selection%20Strategy.md).

Three outcomes, and the third is the valuable one:

1. **The cluster violates a stated assumption.** Expected behavior, correctly scoped by the original authors. Record as a known limitation; no contribution.
2. **The cluster violates an implicit assumption you had already flagged.** A contribution of scope: the method's applicability is narrower than claimed, and you can now show where the boundary is.
3. **The cluster violates a premise nobody on the line stated.** The strongest case. The line's shared blind spot has become visible because the failure forced it into view.

### Step 5 — Convert to a candidate problem statement

Only clusters with a confirmed prediction and an identified premise proceed. Write the handoff in this shape:

> Under condition **C**, method **M** fails on **D** because premise **P**, which **M** requires and does not state, does not hold. **P**'s failure is measurable by **S**.

Where:

- **C** — the condition delimiting the cluster (input regime, distribution, task variant)
- **M** — the method as run, at a pinned commit
- **D** — the observed failure mode, in terms of the recorded metric
- **P** — the premise the method silently requires
- **S** — an independent signal that **P** is violated, computed *without* using **M**'s own error

**S** is what separates a finding from a restatement. Without an independent measure of **P**, "the method fails because its assumption is violated" is circular — the only evidence for the violation is the failure it is supposed to explain. This is the same requirement as the highest-priority evidence row in [Host-Graft Mode](../Utils/host_graft_mode.md)'s transfer argument: *establish that the bottleneck exists*, before claiming to have closed it.

The statement then enters L1 as a new formal spec version, and the standard versioning and rollback rules apply.

---

## Deliverable

`bad_case_report_vX.md`, stored with the experiment log it derives from:

1. Selection rule, fixed before inspection
2. Candidate count, and eliminations per defect check
3. Cluster table (Step 3), predictions filled in
4. Premise mapping (Step 4) with outcome class per cluster
5. Candidate problem statements (Step 5), or an explicit statement that none survived
6. Host commit, run identifiers, seed set

"None survived" is a legitimate and common result. Recording it prevents the same cluster from being rediscovered and over-read three months later.

---

## Common Failure Modes

- Running the analysis on a pipeline that has not passed the reproduction gate, so the findings are bug reports
- Selecting cases after browsing them, producing a set curated to fit a story already in mind
- Clustering by surface feature, yielding a description of the sample rather than a mechanism
- Skipping the seed check and promoting run-to-run variance to a phenomenon
- Stating a premise violation with no independent signal **S**, leaving the argument circular
- Editing a frozen L1 or L2 artifact directly instead of opening a new version — silent objective redefinition
- Reading only differential failures and never shared failures, which hides limitations of the entire line
- Reporting only the clusters that survived, without the elimination counts that show the analysis was honest
