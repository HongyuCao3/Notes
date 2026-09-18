# Host-Graft Mode

---

## Definition

A project archetype: adopt an existing open-source work **B** as the *host* — reusing its data loading, metric implementations, baseline implementations, training loop, and evaluation protocol — and graft in an insight from a newer work **A** to improve one specific feature of B.

The scientific object you own is the **diff**, not the codebase. Everything the diff does not touch is inherited infrastructure, and must be treated as such: pinned, unmodified, and attributed.

This is the **default mode** of this workflow. The alternative, From-Scratch mode, is available but carries the burden of justification — see [Exit Conditions](#exit-conditions).

---

## Why This Is the Default

Four arguments, in order of weight. The last one is the weakest and must never be used alone.

### 1. Epistemic anchoring

Living inside someone else's repository keeps your setting, metric semantics, hyperparameter defaults, and data splits aligned with what the community actually runs. A from-scratch project silently grows a private evaluation that nobody recognizes, and the divergence is discovered at review time, when it is too late to fix.

### 2. Prior-art collision is detected for free

The signal that someone has already done your idea is sitting in places you look at daily anyway: B's issues, pull requests, and forks; A's citing papers; B's own release notes. In from-scratch mode this signal does not arrive until submission.

### 3. Symmetric care — the correctness argument

Hand-reimplementing a baseline from paper text and carefully tuning your own method are not symmetric activities:

- The reimplemented baseline **loses** the tricks the original authors did not write down.
- Your own method **gains** every incidental improvement you made while iterating — a better initialization, an extra cleaning step, a longer schedule.

Both errors point the same direction. They compound into a win that does not exist, and each individual step looks reasonable, so you cannot detect it by introspection.

> The real value of reusing source code is not saved time. It is that **both sides receive the same amount of care by construction.**

### 4. Return on investment

Reuse removes weeks of re-implementation. This is real but secondary: it is the argument most easily overridden by "I have time this cycle", and a mode chosen only for speed will be abandoned the first time speed is not the binding constraint.

---

## What This Mode Is *Not*

It is **not** a license to skip baselines. Which baselines are mandatory is decided by the claim and by reviewer expectation, exactly as in [../L3 Engineering Contract Design & Coding/02_baseline_risk_control.md](../L3%20Engineering%20Contract%20Design%20%26%20Coding/02_baseline_risk_control.md). This mode governs **where a baseline's implementation comes from**, never **whether it appears**. Those are orthogonal decisions and conflating them is the single most damaging misreading of this document.

---

## Ordering Rule (read before anything else)

> The mandatory baseline list is written and **frozen before** a host is selected. The frozen list is then used to *evaluate* candidate hosts.

Order matters more than it looks. With the list frozen first, "B does not contain baseline X" is a fact about the host's fitness — a design decision. With the list written after B is chosen, the same sentence is post-hoc rationalization of a gap. The rubric below is only legitimate under the first ordering.

---

## Exit Conditions

Enter Host-Graft mode by default. Switch to From-Scratch mode only when at least one of the following holds, and record which one in the project log:

1. **No instantiation.** No open-source repository instantiates the problem formulation at all.
2. **No trustworthy host.** Every candidate host fails the Host Reproduction Gate (G2) — the host cannot reproduce its own reported numbers, so nothing built on it is anchored.
3. **No leverage.** The delta's blast radius has grown until evaluation, data, and baselines all have to be replaced. B is then providing nothing but a directory layout.
4. **Collision.** The Prior-Art Collision Check (G1) shows the graft has already been done with no remaining headroom.

Both modes are legitimate. The asymmetry is in the burden of proof, not in the status of the result.

---

## Host Selection Rubric

Score each candidate B against the **frozen** baseline list and the target feature.

| Dimension | Question | Disqualifying answer |
|---|---|---|
| Reproducibility | Does it reproduce the numbers reported in its own paper? | No, and no explanation |
| Baseline coverage | How many families from the frozen mandatory list have a working implementation here? | Missing a family with no other trustworthy source |
| Feature modularity | Is the feature you intend to change an isolated module, or diffused through the training loop? | Diffused — see G3 |
| Eval separability | Can metrics be computed from stored outputs, independently of training code? | No — analysis runs become reruns |
| Data pipeline | Is the loader reusable as-is, and is preprocessing explicit rather than baked into checkpoints? | Preprocessing is implicit |
| Maintenance | Recency of commits, responsiveness on issues, list of known open bugs | Abandoned with unresolved correctness issues |
| License | Does it permit derivative work and release? | No |

A host that wins on the target feature but loses on baseline coverage is usually the wrong choice: the feature is the easy part to move, the baselines are not.

---

## The Four Gates

Gates are sequential. Each is cheap relative to what it prevents.

### G1 — Prior-Art Collision Check

*Before committing.* Search specifically for whether the A→B graft already exists:

- B's issues, pull requests, and public forks
- Papers citing A, filtered to B's task
- arXiv listings from the last 3 months in B's area
- B's own subsequent releases and its authors' follow-up work

This extends the literature discipline in [../L2 Claim Construction & Rhetorical Translation Layer/01_claim_driven_literature_review.md](../L2%20Claim%20Construction%20%26%20Rhetorical%20Translation%20Layer/01_claim_driven_literature_review.md) from **search by implication** (which papers bear on my claim) to **search by artifact** (which code already embodies my idea). A claim-level search will not find an unpublished but public fork.

Outcome: proceed, narrow the delta, or exit to a different host / mode.

### G2 — Host Reproduction Gate

*Before any modification.* Check out B at its released commit and reproduce at least one headline number from its own paper.

Rationale: reusing B's metric means inheriting B's *definition* of that metric. If B's implementation is non-standard, every number you produce is incomparable to A's paper — and that discrepancy stays hidden until rebuttal. This is the same logic as the cheap-signal probe in [../L3 Engineering Contract Design & Coding/01_pre_experiment_signal_screening.md](../L3%20Engineering%20Contract%20Design%20%26%20Coding/01_pre_experiment_signal_screening.md), applied to the *host* rather than to the *signal*: verify cheaply before engineering expensively.

Failure to reproduce is not automatically fatal, but the gap must be explained and recorded before proceeding. An unexplained gap disqualifies the host.

Record: host commit hash, config used, reproduced value, reported value, absolute and relative gap.

### G3 — Cheap Patch Probe

*Before full engineering.* Can a crude version of A's insight be expressed as a patch under roughly 100 lines, confined to a small number of files?

If not, B's target feature is diffuse rather than modular, and the delta will entangle with the host's internals — which destroys the reuse guarantee that motivated the mode. **Change host, do not push through.** This is recorded as Heuristic 4 in [../L3 Engineering Contract Design & Coding/01_pre_experiment_signal_screening.md](../L3%20Engineering%20Contract%20Design%20%26%20Coding/01_pre_experiment_signal_screening.md); like H1 it is a go/no-go filter, not a quality measurement.

### G4 — Delta Discipline

*Throughout.* The diff is the method, so it is held to method-level standards:

- **Pin.** Record B's upstream commit hash. Never track a moving branch.
- **Isolate.** Keep the delta as a reviewable patch series or a branch with a clean diff against the pinned commit.
- **Match the budget.** Compare at equal epochs, equal data, equal seed protocol, equal tuning effort. A gain measured under an unmatched budget is not attributable to the delta.
- **Symmetry ledger.** Any change applied to your method but not to the baselines is either (a) reverted, (b) applied to the baselines too, or (c) logged explicitly as *unmatched* with a stated reason. Silence is not an option.
- **Attribute.** Honor B's license; state in the paper that the implementation builds on B, at which commit.

---

## Claim Shape: the Transfer Argument

A+B papers are rejected far more often for **failing to explain why A's insight should transfer** than for weak numbers. The contribution is therefore not "we propose X"; it is a falsifiable transfer statement:

> B's feature *F* exhibits property *P*, which limits it in the intended sense.
> A's insight is a mechanism that specifically addresses *P*.
> *P* is present in B's setting (evidence required).
> Therefore grafting A into B should improve metric *M* under condition *C*.

Where:

- **F** — the specific host feature being modified (a module, a loss term, a sampling rule)
- **P** — the property of F that constitutes the bottleneck; the load-bearing element of the argument
- **M** — the metric expected to move, computed by B's own implementation
- **C** — the condition under which the improvement is predicted, and outside of which it is not claimed

This maps directly onto the existing pre-execution gate in [../L3 Engineering Contract Design & Coding/03_experiment_engineering.md](../L3%20Engineering%20Contract%20Design%20%26%20Coding/03_experiment_engineering.md): the chain above is the *literature-grounded rationale*, the last line is the *hypothesis*, and its negation under condition *C* is the *falsification condition*. No new mechanism is needed.

### Required evidence

| Evidence | Purpose | Priority |
|---|---|---|
| *P* is actually present in B's setting | Establishes the bottleneck exists | **Highest** — more important than the gain itself |
| Delta ablation: the graft removed, host otherwise identical | Attributes the gain to the delta | High |
| Gain under matched budget vs. pinned host | The headline result | High |
| Condition sweep across *C* and its boundary | Scopes the claim, pre-empts "does it generalize?" | Medium |

A paper reporting only the gain is a tuning report. A paper establishing *P* and then closing it is a mechanism result — and only the second survives the question "why should this work?"

---

## Interaction With Other Layers

| Layer | What Host-Graft mode changes |
|---|---|
| **L0** | External contract extraction covers **repositories** as well as papers — see [../L0 Knowledge Archiving & External Contract Extraction Layer/Repo Contract Extraction.md](../L0%20Knowledge%20Archiving%20%26%20External%20Contract%20Extraction%20Layer/Repo%20Contract%20Extraction.md) |
| **L1** | The formal spec is largely *inherited* from B and made explicit; your own spec covers the delta and its interface with F |
| **L2** | The central claim takes the Transfer Argument shape; literature review adds search-by-artifact |
| **L3** | The engineering contract is inherited plus a **delta contract**; baseline provenance discipline applies |
| **L4** | Comparisons are anchored on B's reported numbers at the pinned commit; every result records host commit + patch |

Once G2 passes and the delta runs, the host's *remaining* failures are the cheapest available source of a next contribution — the reproduction has already paid for the per-case outputs needed to analyze them. Process them through [../L4 Experimental Execution & Evidence Layer/Bad Case Analysis Protocol.md](../L4%20Experimental%20Execution%20%26%20Evidence%20Layer/Bad%20Case%20Analysis%20Protocol.md). Note the ordering: that protocol's entry gate *is* G2, so bad case analysis is never a substitute for reproducing the host.

---

## Common Failure Modes

- Reading "reuse implementations" as "omit baselines that have no implementation"
- Choosing the host before freezing the mandatory baseline list
- Skipping G2 because the host is well known — reputation is not reproduction
- Pushing through G3 by refactoring the host, thereby inheriting responsibility for its internals
- Tracking B's main branch instead of a pinned commit, so the comparison shifts under you
- Reporting a gain without establishing *P*, leaving the paper unable to answer "why should this transfer?"
- Applying tuning effort asymmetrically and not logging it
- Treating arXiv-first as a reason to relax G2 — without peer review, **nobody else will catch an inherited bug**, so the gate matters more, not less
