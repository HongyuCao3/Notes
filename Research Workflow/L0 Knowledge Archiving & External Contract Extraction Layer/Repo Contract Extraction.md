# Repo Contract Extraction

L0 archives what prior work *implemented* and what its contracts were — explicit and implicit. When a repository is going to be reused (evaluated against, or adopted as a host under [Host-Graft mode](../Utils/host_graft_mode.md)), that extraction targets the **code**, not only the paper.

Produce one `external_contract_<repo>.md` per reused repository. Extraction only: no design, no synthesis, no judgment about your own method.

> A repository's paper states what the authors meant. The repository states what produced their numbers. Where they disagree, the code is the contract.

---

## 1. Identity

| Field | Value |
|---|---|
| Repository | |
| Paper / venue / year | |
| **Pinned commit** | |
| License | |
| Last upstream activity | |
| Known open correctness issues | |

The pinned commit is mandatory. Anything recorded below is a statement about that commit only.

---

## 2. Data Contract

- Datasets and versions; how they are obtained
- Split definition — file, seed, or hard-coded indices
- Preprocessing steps, and whether they are explicit or baked into cached artifacts / checkpoints
- Any filtering or subsetting not mentioned in the paper
- Is the loader reusable standalone, or coupled to the training loop?

---

## 3. Metric Contract

For each metric the repository reports:

- Name as used in the paper, and the function that actually computes it
- Exact definition as implemented — averaging scheme, normalization, tie handling, edge cases
- **Divergences from the standard definition of the same metric name**
- Whether it can be computed from stored outputs alone, or requires a rerun

This section is the most valuable and the most often skipped. A metric name shared with another paper does not imply a shared definition, and an inherited divergence silently invalidates every cross-paper comparison you make.

---

## 4. Method & Baseline Inventory

| Method | Implemented here? | Matches its original paper's setting? | Provenance rank |
|---|---|---|---|

Ranks per [02_baseline_risk_control.md](../L3%20Engineering%20Contract%20Design%20%26%20Coding/02_baseline_risk_control.md). Note any baseline present in name but reimplemented by these authors rather than taken from its original source.

---

## 5. Training & Evaluation Contract

- Optimizer, schedule, epochs, batch size — as configured by default
- Sources of randomness and whether seeds are controlled
- Evaluation protocol: checkpoint selection, number of runs, aggregation
- Implicit contracts: assumptions the code relies on but never states

---

## 6. Reproduction Record

| Reported number | Config used | Reproduced value | Gap | Explanation |
|---|---|---|---|---|

An unexplained gap disqualifies the repository as a host and downgrades any number taken from it. See the Host Reproduction Gate (G2) in [host_graft_mode.md](../Utils/host_graft_mode.md).

---

## 7. Modification Surface

Only if this repository is a host candidate:

- Which module implements the feature to be changed
- Is it isolated, or diffused across the training loop?
- Estimated patch size for a crude version of the intended change (G3 threshold: ~100 lines, few files)
- What else the patch would touch

---

## 8. Attribution Obligations

License terms, required notices, and the sentence to include in the paper stating what the implementation builds on and at which commit.
