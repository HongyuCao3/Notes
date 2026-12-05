# Closed vs Complete

> Scope: two words that the Chinese 闭 and the English *closed* both overload, and how "closed" differs from "complete". What each one is a property **of**, the implications between them, and one counterexample per failure.
> Companion notes: [Banach Spaces and Completeness](../0_fundations/Functional%20Analysis/Banach%20Spaces%20and%20Completeness.md), [Metric Spaces](../0_fundations/Functional%20Analysis/Metric%20Spaces.md), [The Projection Theorem](../0_fundations/Functional%20Analysis/The%20Projection%20Theorem.md), [Metric vs Norm](Metric%20vs%20Norm.md).

---

## 1. The Word Problem

English *closed* and Chinese 闭 each carry two unrelated meanings:

- **closed under an operation** — algebraic (closed under addition; 对加法封闭)
- **closed set** — topological (contains its limit points; 闭集)

The confusion is not a translation artefact; it exists in the source language too. A third word, **complete**, is often mentally merged with the second. They are three different things.

---

## 2. Three Notions

| Notion | What it constrains | What it needs to be stated | Typical carrier |
|---|---|---|---|
| **closed under an operation** | the **output** of an operation stays in the set | just the operation | subspace (closed under $+$, scalar $\cdot$); convex set (closed under midpoints) |
| **closed (set)** | **limit points** stay in the set | an **ambient space** and a metric | $[0,1]\subset\mathbb{R}$ |
| **complete** | every **Cauchy sequence** has its limit inside | only the set and its metric | $\mathbb{R}$, $C[a,b]$ with $\lVert\cdot\rVert_\infty$ |

Two immediate consequences.

**Inner products never appear in a closure condition.** $\langle\cdot,\cdot\rangle:X\times X\to\mathbb{R}$ sends two vectors to a *scalar*; the output already leaves $X$, so "closed under the inner product" is not a well-formed statement. Only operations whose output lands back in $X$ — addition, scalar multiplication, convex combination — admit closure conditions. The inner product does interact with closedness, but through **continuity**: $z\mapsto\langle z,y\rangle$ is continuous by Cauchy–Schwarz, which is why $M^\perp$ is always a closed set ([The Projection Theorem](../0_fundations/Functional%20Analysis/The%20Projection%20Theorem.md) §9).

**Closed under operations $\ne$ closed set.** Polynomials form a subspace of $(C[0,1],\lVert\cdot\rVert_\infty)$ — closed under addition and scaling — but by Weierstrass approximation they are **dense**, so their closure is all of $C[0,1]$ and they are not a closed set. This is why the projection theorem says *closed subspace* and not just *subspace*.

---

## 3. Closed Is Relative, Complete Is Intrinsic

This is the distinction worth memorising.

| | defined via | changes if the ambient space changes? |
|---|---|---|
| **closed** | **convergence** — needs a limit point to exist somewhere | **yes** |
| **complete** | **Cauchy** — only mentions distances between terms of the sequence | **no** |

Concretely, take the sequence $(1/n)$:

- in $\mathbb{R}$: Cauchy, and convergent to $0$;
- in $(0,1)$: **still Cauchy** (the gaps are unchanged), but **not convergent** — $0$ is not in the space.

Same sequence, Cauchy-ness unchanged, convergence lost. Correspondingly $(0,1)$ is not closed **in $\mathbb{R}$**, yet $(0,1)$ *is* closed in itself — every space is both open and closed in itself, because there is no "outside" left.

So "is this set closed?" is ill-posed until the ambient space is named, exactly as "is this space complete?" is ill-posed until the metric is named ([Banach Spaces and Completeness](../0_fundations/Functional%20Analysis/Banach%20Spaces%20and%20Completeness.md) §1).

**Why the definition of completeness uses Cauchy and not convergence.** "Every convergent sequence converges" is vacuous. Cauchy is the useful condition precisely because it is checkable **without knowing whether a limit exists** — which is what lets a proof build a sequence first and produce its limit afterwards.

Restating completeness in one line:

$$\{\text{convergent sequences}\}\subseteq\{\text{Cauchy sequences}\}\ \text{always};\qquad \textbf{complete}\iff\text{the two coincide.}$$

Completeness is not an extra demand on some new class of sequence; it upgrades that inclusion to an equality. The gap between the two sets is exactly the space's holes.

---

## 4. Implications, with Counterexamples

Let $M\subseteq X$, $X$ a metric space.

| Claim | Status | Witness |
|---|---|---|
| $M$ complete $\Rightarrow$ $M$ closed in $X$ | **always true** | if $x_n\in M$, $x_n\to x\in X$, then $(x_n)$ is Cauchy, so it converges in $M$; limits are unique, so $x\in M$ |
| $M$ closed $\Rightarrow$ $M$ complete | **false in general** | $X=\mathbb{Q}$, $M=\{q\in\mathbb{Q}:0\le q\le1\}$: closed in $\mathbb{Q}$, but a rational sequence approaching $1/\sqrt2$ is Cauchy with no limit in $M$ |
| $X$ complete **and** $M$ closed $\Rightarrow$ $M$ complete | **true** | the closed-subset criterion, [Banach Spaces and Completeness](../0_fundations/Functional%20Analysis/Banach%20Spaces%20and%20Completeness.md) §7 |
| $M$ a subspace $\Rightarrow$ $M$ closed | **false** | polynomials in $(C[0,1],\lVert\cdot\rVert_\infty)$ |

So inside a complete ambient space the two coincide — $M$ complete $\iff$ $M$ closed — and that equivalence is what makes "closed" the practical hypothesis to state: it is verified by inspecting boundary points, not by rerunning a Cauchy argument.

---

## 5. How the Two Appear Side by Side

In the projection theorem ($H$ Hilbert, $M$ non-empty closed convex):

| Hypothesis | Which notion | What it delivers in the proof |
|---|---|---|
| $M$ **convex** | closed under midpoints (algebraic) | the midpoint stays in $M$, giving the inequality that forces Cauchy |
| $H$ **complete** | intrinsic | the Cauchy sequence has a limit **in $H$** |
| $M$ **closed** | relative to $H$ | that limit lies **in $M$** |

The last two are deliberately separate rows: one is a property of the ambient space, the other of the subset. Because $H$ is complete, "M closed" could equivalently be stated as "M complete" — the theorem picks the closed formulation because it is the checkable one.

---

## 6. Key Takeaways

- Three notions, one overloaded word: **closed under an operation** (algebraic), **closed set** (topological), **complete** (metric).
- Inner products take no closure condition — their output is a scalar. They touch closedness only via **continuity**.
- **Closed is relative** (needs an ambient space), **complete is intrinsic** (only needs the set and its metric). Same sequence, different ambient space: Cauchy-ness never changes, convergence can.
- Complete $\iff$ convergent sequences and Cauchy sequences are the *same* set; the gap between them is the holes.
- complete $\Rightarrow$ closed always; the converse needs the ambient space to be complete.
- Subspace $\ne$ closed subspace — polynomials in $C[0,1]$ are the standard witness, and the reason the projection theorem spells out *closed*.
