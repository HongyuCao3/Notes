# Literature Selection Strategy

---

## What This Document Covers

The other L0 documents assume the paper is already on your desk. [Paper Reading](Paper%20Reading.md) governs how a paper is compressed; [Literature Review Organization Protocol](Literature%20Review%20Organization%20Protocol.md) governs how a paper already read is filed by its structural role.

Neither answers the upstream question: **which line of work do you enter in the first place?**

That decision is made once per project and constrains everything downstream — the baselines you will be expected to run, the reviewers you will be assigned, the citation network you will or will not enter. It is a design decision and belongs in the project log, not an accident of whichever arXiv digest you happened to open.

---

## Core Strategy: Enter Through an Active Group's Line

**Default: select a line of work maintained by a group that publishes on it repeatedly, and read that line in publication order.**

The word *line* is load-bearing. The unit of selection is not a paper and not a topic — it is a sequence of papers by the same group in which each entry is a response to the previous one.

### Why the line, not the paper

Two distinct returns, and they must be kept distinct because they fail under different conditions.

#### 1. The knowledge structure arrives pre-built

A single group's consecutive papers form a chain in which each entry states what the previous one could not do. Reading the chain in order, the *gap* of paper `n+1` is the *limitation* of paper `n`, written by people who know exactly where the limitation was.

This is a genuine saving, and it is worth being precise about what is saved. Building this structure yourself from scattered papers means reconstructing, by inference, which limitation motivated which follow-up — and that inference is exactly the step where a beginner most often goes wrong, because the published framing of a gap is frequently not the historical reason for it. In a single group's line, the connection is stated rather than inferred.

Concretely, the chain hands you three things that otherwise cost weeks:
- a problem formulation that has already survived review,
- the group's own account of what remains open,
- a working notion of what counts as a convincing experiment in this setting.

#### 2. The citation network is already assembled

Publishing on an active line places the work where people are already looking. Reviewers know the setting, so the introduction does not have to establish that the problem exists; subsequent papers on the line cite it as part of routine related-work coverage.

This is real, but it is the **weaker** argument and must never be used alone. It is an argument about visibility, not about correctness, and a project selected only for visibility will be abandoned the moment the line cools.

---

## The Cost: Both Returns Come From the Same Fact

Both benefits above come from one underlying condition — **many competent people are working here.** The costs come from the same condition, so they cannot be avoided by being careful:

| Consequence | Mechanism |
|---|---|
| Highest collision probability | The obvious next step is obvious to everyone reading the same chain |
| Systematic novelty threat | Papers you read land disproportionately in **L0 (direct baselines)** and rate **High** on `Threat to Novelty` in [Literature Review Organization Protocol](Literature%20Review%20Organization%20Protocol.md) |
| Inherited blind spots | The line's shared assumptions are invisible from inside it; a premise nobody on the line questions will not be questioned by you either |
| Heaviest baseline burden | A well-populated line has an established mandatory comparison set, and reviewers know it |

> **Follow-the-line buys you a pre-built knowledge structure and early collision detection. It costs you the highest collision rate and the line's blind spots. These are the same fact seen from two sides.**

---

## The Compensating Discipline

Choosing this strategy incurs an obligation. Without it the strategy inverts: you get all of the collision risk and none of the early detection.

### 1. Scan the line at a fixed cadence

Set a recurring scan — weekly is usually enough — over:

- new arXiv entries from the group and its close collaborators,
- papers citing the line's most recent entry,
- the group's public repositories: issues, pull requests, forks, release notes.

This is the same signal as **G1 Prior-Art Collision Check** in [Host-Graft Mode](../Utils/host_graft_mode.md), applied continuously rather than once. In Host-Graft mode the collision signal "arrives for free" *only because you are already looking at these places daily*. Stop looking and the same position makes you the last person to learn your idea was published.

### 2. Record the line explicitly

In the project log, before reading starts:

- the line (group + the 3–5 papers forming the chain),
- the entry point (which paper's limitation you intend to attack),
- the scan cadence and sources,
- the date of the last scan.

An unrecorded line cannot be re-examined when results start disagreeing with it.

### 3. Name one premise the line does not question

Force the blind spot to be explicit. Write a single sentence: *everyone on this line assumes ___, and no paper in the chain tests it.*

You are not required to attack that premise. You are required to have written it down, because it is the most likely location of a contribution the line's own members cannot see — and, symmetrically, the most likely place for your results to fail in a way the line's framing cannot explain.

This connects forward: when experiments fail, this sentence is the first hypothesis to revisit — see [Bad Case Analysis Protocol](../L4%20Experimental%20Execution%20%26%20Evidence%20Layer/Bad%20Case%20Analysis%20Protocol.md).

---

## When to Deviate

Follow-the-line is the default, not a law. Deviate deliberately, and record which condition applies:

1. **The line is saturated.** Recent entries report diminishing gains on the same benchmark; the remaining headroom is smaller than run-to-run variance.
2. **The line is cooling.** No entry from the group or the citing set in roughly 18 months, and no successor group has taken it over.
3. **The load-bearing premise is the target.** Your intended contribution *is* an attack on the line's unquestioned premise. Then you are writing against the line, not on it, and the strategy's citation benefit does not apply — plan for a harder introduction.
4. **No group owns the problem.** The problem you care about is addressed only by isolated one-off papers. Reconstruct the structure yourself and accept that it will take longer.
   - One way to reconstruct it: take a widely used standard framework of the domain, sort the papers into its sub-areas, and count. Sub-areas with few papers are gap candidates, which you then check by hand. Example: an LLM-for-cybersecurity survey mapped papers onto the NIST framework and found Recover nearly empty ([arXiv 2402.00891](https://arxiv.org/abs/2402.00891)).

---

## Interaction With Other Documents

| Document | Relation |
|---|---|
| [Paper Reading](Paper%20Reading.md) | A recorded line justifies the light note tier for most of its entries: within one chain, each paper's delta is small by construction |
| [Literature Review Organization Protocol](Literature%20Review%20Organization%20Protocol.md) | Predicts the layer distribution — expect L0-heavy, `Threat to Novelty: High` |
| [Host-Graft Mode](../Utils/host_graft_mode.md) | The line usually supplies both the host **B** and the insight source **A**; G1 becomes a continuous scan rather than a one-time check |
| [Claim-Driven Literature Review](../L2%20Claim%20Construction%20%26%20Rhetorical%20Translation%20Layer/01_claim_driven_literature_review.md) | Downstream: once a claim exists, search shifts from *follow the line* to *search by implication* |

---

## Common Failure Modes

- Treating "this group is strong" as the whole argument, and skipping the scan discipline that makes the position safe
- Selecting the line after the idea, then presenting it as the entry point — the same post-hoc inversion as choosing a host before freezing the baseline list
- Reading only the newest paper on the line, which discards the structure that made the line worth selecting
- Mistaking the citation benefit for a correctness benefit: a well-cited line can be wrong together
- Entering a line and never writing the unquestioned premise down, so every anomalous result gets attributed to a bug
- Letting the scan lapse for a quarter, converting the mode's main defense into its main exposure
