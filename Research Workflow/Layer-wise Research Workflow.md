# A Layered Research Framework

## Design Objective

Research projects fail from **uncontrolled coupling**: a method change silently invalidates claims, code, and experiments simultaneously. This framework prevents that by:

- Separating concerns into distinct layers with explicit artifacts
- Enforcing controlled dependencies between layers
- Requiring versioned checkpoints and formal rollback paths

---

## Project Modes

The layer structure is mode-independent; the engineering standards inside each layer are not. Two archetypes are supported.

| Mode | Description | Status |
|------|-------------|--------|
| **Host-Graft** | Adopt an open-source work **B** as host (reusing its data loading, metrics, baselines, training loop) and graft in an insight from a newer work **A** to improve one feature of B. The scientific object is the diff. | **Default** |
| **From-Scratch** | Build the method, harness, and comparisons from the formal spec outward. | Requires a recorded reason |

Both modes are legitimate; the asymmetry is in the burden of proof. Leave the default only when one of these holds, and record which:

1. No open-source repository instantiates the problem formulation.
2. Every candidate host fails to reproduce its own reported numbers.
3. The delta's blast radius has grown until evaluation, data, and baselines must all be replaced — the host provides no leverage.
4. The intended graft already exists with no remaining headroom.

Host-Graft is preferred for reasons that are epistemic before they are economic: living inside a maintained repository keeps setting, metric semantics, and defaults aligned with the community rather than growing a private evaluation, and it surfaces prior-art collisions while they are still cheap to act on. It also enforces *symmetric care* — a hand-reimplemented baseline loses the original's undocumented tricks while your own method accumulates incidental advantages, and the two errors compound into a gain that does not exist.

Full protocol, host selection rubric, and the four gates: [Utils/host_graft_mode.md](Utils/host_graft_mode.md).

---

## Layer Structure

```
L0  Knowledge Archiving & External Contract Extraction
L1  Formal Problem & Method Specification (symbol-only)
L2  Claim Construction & Rhetorical Translation
L3  Engineering Contract Design & Coding
L4  Experimental Execution & Evidence
```

Dependency graph:

```
L0 → L1 → L2
       ↓
       L3 → L4
       ↑          ┆
       └┄┄┄┄┄┄┄┄┄┄┘
        controlled backflow
```

**Rules:**
- No horizontal cross-layer mutation
- Upstream changes require explicit rollback of all downstream layers
- Each layer produces versioned artifacts
- Exactly one upward edge is sanctioned: L4 → L1, carrying a *candidate problem statement* derived from analyzed failures. It enters L1 as a new spec version and triggers the standard rollback of dependents; it never edits a frozen artifact. Protocol: [Bad Case Analysis Protocol](L4%20Experimental%20Execution%20%26%20Evidence%20Layer/Bad%20Case%20Analysis%20Protocol.md).

---

## Layer Summaries

**L0** — Extract and archive: what prior work implemented, how their systems were structured, what their explicit and implicit contracts were. No design, no synthesis. Outputs: Zotero knowledge base (paper notes follow [Paper Reading](L0%20Knowledge%20Archiving%20&%20External%20Contract%20Extraction%20Layer/Paper%20Reading.md)) + external contract documents (`external_contract_<name>.md`). For reused repositories the extraction targets the code, not only the paper — see [Repo Contract Extraction](L0%20Knowledge%20Archiving%20%26%20External%20Contract%20Extraction%20Layer/Repo%20Contract%20Extraction.md). Which literature enters this layer at all is itself a recorded decision — see [Literature Selection Strategy](L0%20Knowledge%20Archiving%20%26%20External%20Contract%20Extraction%20Layer/Literature%20Selection%20Strategy.md).

**L1** — Formalize the problem symbolically. Produce `formal_spec_vX.qmd` with: notation table, symbol sets, problem definition, objective, constraint set, solver definition, interface signatures, evaluation mapping. No motivation, no narrative — symbols only.

**L2** — Translate the formal spec into claims, contributions, and paper sections. Build the Claim–Evidence Matrix. Every claim must link to an L1 formal definition and a required L4 experiment. Outputs: LaTeX intro draft, method draft, claim-evidence matrix.

**L3** — Translate the formal spec into an executable engineering protocol: data schema, module APIs, data flow, logging schema, evaluation interface. Independent of L2. Outputs: `contract_vX.qmd`.

**L4** — Implement, run, and log experiments against the L3 contract and L2 claim-evidence matrix. Diagnose failures by layer: engineering issue → L3, conceptual issue → L1, overclaiming → L2.

Failure diagnosis above is a *correction* channel — it restores the intended state. A second, separate channel treats analyzed failures as *generative*: once defects and variance are eliminated, a surviving failure cluster identifies a premise the method silently requires, which is a candidate problem statement rather than a bug. Run correction first; the two must not be conflated. See [Bad Case Analysis Protocol](L4%20Experimental%20Execution%20%26%20Evidence%20Layer/Bad%20Case%20Analysis%20Protocol.md).

---

## L1 Formal Spec Format

`formal_spec_vX.qmd` — sections in this exact order:

1. Notation Table (≤20 words per entry, no prose after this section)
2. Symbol Sets & Domains
3. Problem Definition — data triple $(\mathcal{X}, \mathcal{Y}, \mathcal{P})$
4. Objective Definition — independently of solver
5. Constraint Set
6. Solver Definition — $S_\theta \approx f^*$, replaceable without redefining the problem
7. Interface Signatures — all tensor shapes explicit
8. Evaluation Functional Mapping
9. Version Metadata

**Structural principle:** Problem $(\mathcal{X}, \mathcal{Y}, \mathcal{P}, \mathcal{L}, \mathcal{F})$ — the §3 data triple extended with the objective $\mathcal{L}$ (§4) and the admissible function class $\mathcal{F}$ — and solver $S_\theta$ must remain separable.

---

## Versioning System

```
formal_spec_v1.0.qmd
claim_graph_v1.0.md
contract_v1.0.qmd
experiment_log_v1.0/
```

Downstream layers depend on **frozen** upstream versions. Upstream modifications invalidate all dependent artifacts until regenerated.

---

## Claim–Evidence Consistency

Before experimentation, build a matrix:

| Claim | Formal Basis (L1) | Implementation (L3) | Required Evidence (L4) |
|-------|-------------------|---------------------|------------------------|

- Claim without required evidence → revise L2
- Evidence requires unsupported output → revise L3

---

## Controlled Rollback

1. Identify the layer of origin
2. Roll back only that layer
3. Regenerate dependent artifacts
4. Increment version numbers

No implicit drift allowed.

---

## Key Separation Principles

1. Mathematics ≠ Narrative
2. Narrative ≠ Implementation
3. Implementation ≠ Evidence
4. Evidence ≠ Objective Redefinition

Each transformation must pass through its appropriate interface.

---

## State Machine

```
L0: Exploration → L1: Formalization → L2: Argument Construction → L3: System Design → L4: Validation
                     ↑                                                                      ┆
                     └┄┄┄ candidate problem statement (bad case analysis) ┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┘
```

Transitions are directional unless rollback is triggered, or the L4 → L1 backflow above is taken.

---

## Folder Structure

```
/research_project
    /L0_knowledge
    /L1_formal_spec
    /L2_claims_latex
    /L3_engineering_contract
    /L4_experiments
    /versions
```
