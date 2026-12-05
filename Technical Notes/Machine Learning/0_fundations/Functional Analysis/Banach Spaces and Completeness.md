# Banach Spaces and Completeness

> Scope: what completeness buys you, how to decide whether a space has it, and why every existence proof in analysis needs it. Source: functional analysis lecture L3.
> Companion notes: [Metric Spaces](Metric%20Spaces.md) (§4–5 define Cauchy and completeness), [Normed Spaces](Normed%20Spaces.md), [Induced Structures](Induced%20Structures.md), [Contraction Mappings and Fixed Points](Contraction%20Mappings%20and%20Fixed%20Points.md).

---

## 0. Symbols

| Symbol | Type | Meaning |
|--------|------|---------|
| $(X,d)$ | ordered pair | metric space |
| $(V,\lVert\cdot\rVert)$ | ordered pair | normed space |
| $M$ | subset of $X$ | the subset whose completeness is being tested |
| $C[a,b]$ | set of functions | continuous $f:[a,b]\to\mathbb{R}$ |
| $\lVert f\rVert_\infty$ | $C[a,b]\to[0,\infty)$ | $\max_{x\in[a,b]}\lvert f(x)\rvert$ — the worst-case gap |
| $\lVert f\rVert_1$ | $C[a,b]\to[0,\infty)$ | $\int_a^b\lvert f\rvert\,dx$ — the total-area gap |
| $f_n$ | element of the space | $n$-th term of a sequence of functions |

---

## 1. Completeness, and What It Is a Property Of

$(X,d)$ is **complete** iff every Cauchy sequence in $X$ converges to a limit **inside** $X$. Definition and the $\mathbb{Q}$ counterexample: [Metric Spaces](Metric%20Spaces.md) §5.

The point worth repeating: **completeness belongs to the pair, not to the set.**

| Same metric, different set | Same set, different norm |
|---|---|
| $(0,1)$ incomplete — $1/n$ escapes | $C[0,1]$ with $\lVert\cdot\rVert_\infty$: complete |
| $[0,1]$ complete | $C[0,1]$ with $\lVert\cdot\rVert_1$: **not** complete |

So "is this space complete?" is not a well-posed question until the metric is named.

Consequence, read together with [Normed Spaces](Normed%20Spaces.md): on a finite-dimensional space all norms are equivalent, so the verdict cannot flip. On an infinite-dimensional space norms need not be equivalent, and the verdict **does** flip — §5 and §6 below are the same set with two norms and two opposite answers.

---

## 2. Banach Space

A **Banach space** is a normed space that is complete under the metric induced by its norm ([Induced Structures](Induced%20Structures.md)).

$$\text{Banach} = \text{vector space} + \text{norm} + \text{completeness}$$

Nothing more is being asserted; the word just bundles the three.

---

## 3. Why Analysis Insists on Completeness — the Existence Ticket

Almost every existence theorem in analysis has the same three-move shape:

1. **Build** a sequence of approximations to the object you want.
2. **Show it is Cauchy** — an internal statement about gaps, requiring no knowledge of a limit.
3. **Invoke completeness** to produce the limit, and check it lies in the space.

Move 2 delivers only "the approximations are settling down". Move 3 is what converts that into "the answer exists". Without a complete space there is no object to name, and the proof has nothing to return.

Instances in this course: [Contraction Mappings and Fixed Points](Contraction%20Mappings%20and%20Fixed%20Points.md) §4 step 3; Picard–Lindelöf for ODEs; the Riesz–Fischer theorem for $L^p$.

**Series form of the same fact.** A normed space $V$ is Banach **iff** every absolutely convergent series in $V$ converges:

$$\sum_n \lVert v_n\rVert<\infty \implies \sum_n v_n \text{ converges in } V.$$

This is an equivalent definition of completeness and is often the easiest one to verify.

---

## 4. Working List

| Complete | Not complete |
|---|---|
| $\mathbb{R}$, $\mathbb{C}$, $\mathbb{R}^n$; every finite-dimensional normed space | $\mathbb{Q}$ with $\lvert x-y\rvert$ |
| $C[a,b]$ with $\lVert\cdot\rVert_\infty$ (§5) | $(0,1)$ with $\lvert x-y\rvert$ |
| $L^p(\mu)$ and $\ell^p$ for $1\le p\le\infty$ | $C[0,1]$ with $\lVert\cdot\rVert_1$ (§6) |
| every Hilbert space | polynomials on $[0,1]$ with $\lVert\cdot\rVert_\infty$ |
| every **closed** subset of a complete space (§7) | $c_{00}\subset\ell^2$ (finitely many nonzero entries) |

---

## 5. $C[a,b]$ with the Sup Norm Is Complete — Proof Skeleton

Given: $(f_n)\subset C[a,b]$ Cauchy in $\lVert\cdot\rVert_\infty$.

| # | What the step produces | What it consumes |
|---|---|---|
| 1 | Freeze $x$. Then $(f_n(x))$ is a Cauchy sequence of **reals**, so it has a limit. Define $f(x)$ to be that limit. | sup-norm Cauchy $\Rightarrow$ pointwise Cauchy; completeness of $\mathbb{R}$ |
| 2 | Let $m\to\infty$ inside $\lVert f_n-f_m\rVert_\infty<\varepsilon$. Get $\lVert f_n-f\rVert_\infty\le\varepsilon$: the convergence is **uniform**, not merely pointwise. | limits preserve $\le$ (strict $<$ degrades to $\le$) |
| 3 | A uniform limit of continuous functions is continuous, so $f\in C[a,b]$. | uniformity from step 2 — pointwise would not suffice |

Read the skeleton as a slogan: **build a candidate, upgrade the mode of convergence, check membership.** The same three moves reappear in the completeness proof of $L^p$.

Step 3 is the only step that can fail when the norm changes — and §6 is exactly that failure.

---

## 6. $(C[0,1],\lVert\cdot\rVert_1)$ Is Not Complete

Take ramp functions $f_n$ that are $0$ on $[0,\tfrac12]$, rise linearly to $1$ on $[\tfrac12,\tfrac12+\tfrac1n]$, and stay $1$ afterwards.

- The $L^1$ distance between $f_n$ and $f_m$ is the area of a thin sliver $\to 0$, so $(f_n)$ is Cauchy in $\lVert\cdot\rVert_1$.
- The only candidate limit is the step function, which is discontinuous, hence not in $C[0,1]$.

Same set as §5, different norm, opposite verdict.

**Template for proving incompleteness** (three moves): exhibit one sequence; show it is Cauchy *in the given norm*; show every candidate limit fails to belong to the set.

---

## 7. The Closed-Subset Criterion

Let $X$ be complete and $M\subseteq X$. Then

$$(M,d) \text{ is complete} \iff M \text{ is closed in } X.$$

This is the workhorse: checking closedness is usually easier than rerunning a Cauchy argument. It is also what licenses the standard repair move "shrink the domain until the map no longer escapes it" — see [Contraction Mappings and Fixed Points](Contraction%20Mappings%20and%20Fixed%20Points.md) §6, where the shrunken domain must stay complete.

---

## 8. Deciding in Practice

- **To prove complete**: quote the standard list (§4), or run the build-candidate skeleton (§5), or exhibit it as a closed subset of something complete (§7).
- **To prove incomplete**: one escaping Cauchy sequence is enough (§6).

---

## 9. Correspondence with Machine Learning

- The set of functions realised by a **fixed architecture** is generally **not closed** in $L^p$ (Petersen–Raslan–Voigtlaender). By §7 it is therefore not complete: a Cauchy training trajectory can converge to a target that no network of that architecture represents — a hole in the hypothesis class, structurally identical to $\sqrt2\notin\mathbb{Q}$.
- Cleanest finite-dimensional analogue: $c_{00}\subset\ell^2$. Each iterate has finitely many nonzero coordinates; the limit $(1,\tfrac12,\tfrac13,\dots)$ has infinitely many. Finite parameters approximating an object of infinite description length.
- Consequence: theory is done in complete spaces ($L^2$, RKHS) and the network class is treated as a subset, not as the ambient space.
- Choosing a loss is choosing a norm (§1), so the completeness verdict travels with that choice.

---

## 10. Completion and "Dense"

Every metric space sits isometrically inside a complete space in which it is **dense**, and this completion is unique up to isometry.

- *Dense* means: every point of the big space is a limit of points of the small one — the small space has no gaps of its own, only missing limit points.
- $\mathbb{R}$ is the completion of $\mathbb{Q}$; $L^p$ is the completion of the continuous compactly supported functions under $\lVert\cdot\rVert_p$.
- Practical reading: "we work in the completion" means "we agree to also admit the limits our constructions were already producing".

---

## 11. Key Takeaways

- Complete = every Cauchy sequence has its limit **inside**; a property of $(X,d)$, never of $X$ alone.
- Banach = normed + complete.
- Completeness is the **existence ticket**: Cauchy says "settling", only completeness says "settles to something here".
- Equivalent: absolutely convergent $\Rightarrow$ convergent.
- $M$ complete $\iff$ $M$ closed, inside a complete ambient space.
- Changing the norm on an infinite-dimensional space can destroy completeness — $C[0,1]$ under $\lVert\cdot\rVert_\infty$ vs $\lVert\cdot\rVert_1$.
