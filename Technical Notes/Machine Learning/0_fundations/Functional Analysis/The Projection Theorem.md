# The Projection Theorem

> Scope: best approximation in a Hilbert space — existence and uniqueness of the nearest point, what each hypothesis does, the orthogonality characterisation for closed subspaces, and $H=M\oplus M^\perp$. Source: functional analysis lecture L5.
> Companion notes: [Inner Product and Hilbert Spaces](Inner%20Product%20and%20Hilbert%20Spaces.md), [Banach Spaces and Completeness](Banach%20Spaces%20and%20Completeness.md), [Closed vs Complete](../../2_concept_clarification/Closed%20vs%20Complete.md), [Contraction Mappings and Fixed Points](Contraction%20Mappings%20and%20Fixed%20Points.md).

---

## 0. Symbols

| Symbol | Type | Meaning |
|--------|------|---------|
| $H$ | vector space | Hilbert space — inner product space **and** complete |
| $M$ | subset of $H$ | the set we approximate from; non-empty, **closed**, **convex** |
| $x$ | element of $H$ | the target; typically $x\notin M$ |
| $d$ | number in $[0,\infty)$ | $d=\inf_{m\in M}\lVert x-m\rVert$ — always exists as a real number |
| $m^\ast$ | element of $M$ | the nearest point; conclusion of the theorem |
| $y_n$ | element of $M$ | minimising sequence, $\lVert x-y_n\rVert\to d$ |
| $M^\perp$ | subset of $H$ | $\{z\in H:\langle z,y\rangle=0\ \forall y\in M\}$ |
| $P$ | $H\to M$ | orthogonal projection, $Px=m^\ast$ |

---

## 1. The Problem

Given $x\in H$ and $M\subseteq H$, set $d=\inf_{m\in M}\lVert x-m\rVert$. Three questions, in order of difficulty:

1. Is the infimum **attained** (existence)?
2. Is the minimiser **unique**?
3. Can it be **computed**?

The theorem answers 1 and 2; §8 answers 3 for the subspace case.

---

## 2. Theorem

> Let $H$ be a **Hilbert space**, $M\subseteq H$ **non-empty, closed and convex**, and $x\in H$ arbitrary. Then there is **exactly one** $m^\ast\in M$ with
> $$\lVert x-m^\ast\rVert=\inf_{m\in M}\lVert x-m\rVert .$$

Four hypotheses, and §7 shows each is doing real work: drop any one and something specific fails.

---

## 3. Observation 1 — an infimum need not be attained

$\{\lVert x-m\rVert:m\in M\}$ is a non-empty set of reals bounded below by $0$, so **$d$ exists as a number**. That is *not* the same as some $m$ realising it: on $M=(0,1)\subset\mathbb{R}$ with $x=2$ the distance $d=1$ is approached and never reached ([Banach Spaces and Completeness](Banach%20Spaces%20and%20Completeness.md) §1).

Therefore the proof cannot pick a minimiser. It must **build a sequence and then manufacture a limit** — the existence-ticket pattern again.

---

## 4. Observation 2 — what convexity is for

Convexity says $m,m'\in M\Rightarrow\tfrac12(m+m')\in M$. Combined with the definition of $d$:

$$\left\lVert x-\tfrac{y_n+y_m}{2}\right\rVert\ \ge\ d\qquad\text{for all }y_n,y_m\in M .$$

That is convexity's entire contribution — it converts a membership statement into **an inequality that can be substituted into a formula**. Note that convexity is a *closure under an operation* condition (see [Closed vs Complete](../../2_concept_clarification/Closed%20vs%20Complete.md) §2), algebraic in nature, unlike closedness.

---

## 5. Proof Skeleton

| # | What the step produces | Which hypothesis it consumes |
|---|---|---|
| 1 | $y_n\in M$ with $d\le\lVert x-y_n\rVert<d+\tfrac1n$, hence $\lVert x-y_n\rVert\to d$ | **only** the definition of $\inf$ — no completeness, closedness or convexity yet |
| 2 | $\lVert y_n-y_m\rVert^2=2\lVert x-y_n\rVert^2+2\lVert x-y_m\rVert^2-4\lVert x-\tfrac{y_n+y_m}{2}\rVert^2\le 2\lVert x-y_n\rVert^2+2\lVert x-y_m\rVert^2-4d^2\to0$, so $\{y_n\}$ is **Cauchy** | parallelogram law (with $a=x-y_n$, $b=x-y_m$) + **convexity** via §4 |
| 3 | $y_n\to m^\ast$ for some $m^\ast\in H$ | **completeness of $H$ — used exactly once** |
| 4 | $m^\ast\in M$, and $\lVert x-m^\ast\rVert=\lim\lVert x-y_n\rVert=d$ | **closedness of $M$**; then continuity of the norm |
| 5 | uniqueness: if $\lVert x-m_1\rVert=\lVert x-m_2\rVert=d$, the same identity gives $\lVert m_1-m_2\rVert^2\le2d^2+2d^2-4d^2=0$ | parallelogram law **again** + convexity |

Two accounting facts, matching the pattern in [Contraction Mappings and Fixed Points](Contraction%20Mappings%20and%20Fixed%20Points.md) §4:

- **The parallelogram law is consumed twice** — row 2 (Cauchy) and row 5 (uniqueness). Without noticing this, uniqueness looks like a separate trick.
- **Completeness is consumed once**, in row 3, and nothing substitutes for it.

---

## 6. The Split That Must Not Be Merged

- Rows 1–2 live in $\mathbb{R}$: they are assertions about the numbers $\lVert y_n-y_m\rVert$. Their entire output is **Cauchy** — a statement about distances between terms, making no reference to a limit.
- Row 3 lives in $H$: its output is an **element**. Only completeness produces elements.
- Row 4 is a third, separate claim: the element produced lies **in $M$**.

Merging rows 2 and 3 into "by the parallelogram law and completeness the limit exists" is the standard way to lose the distinction between *Cauchy* and *convergent* — see [Closed vs Complete](../../2_concept_clarification/Closed%20vs%20Complete.md) §3. Merging rows 3 and 4 loses the distinction between *complete* (a property of $H$) and *closed* (a property of $M$ relative to $H$).

---

## 7. Where It Breaks

| Hypothesis dropped | Example | Fails at row | Symptom |
|---|---|---|---|
| $H$ complete | an incomplete inner product space | 3 | minimising sequence Cauchy, no limit |
| $M$ closed | $M$ an open ball, $x$ outside | 4 | limit sits on the boundary, outside $M$ |
| $M$ convex | $M$ a circular arc, $x$ its centre | 5 | **existence survives, uniqueness dies** — two equidistant points |
| $M$ non-empty | — | 1 | $\inf\emptyset=+\infty$; nothing to build from |

The convexity row is the one usually mis-stated. Convexity participates in **both** existence (row 2, via §4) and uniqueness (row 5); dropping it kills only the second in the arc example, but the theorem as proved needs it in both places.

---

## 8. Closed Subspaces: the Orthogonality Characterisation

If $M$ is additionally a **subspace** (closed under addition and scalar multiplication), the qualitative conclusion upgrades to an equation:

$$\boxed{\;m^\ast\ \text{is the nearest point}\iff\langle x-m^\ast,\ y\rangle=0\quad\text{for every }y\in M\;}$$

i.e. the **residual is orthogonal to $M$**.

**Proof (variational).** For $y\in M$ and $t\in\mathbb{R}$, $m^\ast+ty\in M$, so nearest means $\varphi(t)\ge\varphi(0)$ where

$$\varphi(t)=\lVert x-m^\ast-ty\rVert^2=\lVert x-m^\ast\rVert^2-2t\langle x-m^\ast,y\rangle+t^2\lVert y\rVert^2 .$$

If $c=\langle x-m^\ast,y\rangle\ne0$, take $t=c/\lVert y\rVert^2$: then $\varphi(t)-\varphi(0)=-c^2/\lVert y\rVert^2<0$, contradicting minimality. Conversely $c=0$ makes $\varphi(t)-\varphi(0)=t^2\lVert y\rVert^2\ge0$. $\square$

A subspace has more structure than a convex set — its elements can be scaled arbitrarily — and that surplus is exactly what turns an inequality (nearest) into an equality (orthogonal).

> **Subspace $\ne$ closed subspace.** Closure under the vector-space operations does not imply topological closedness: polynomials form a subspace of $(C[0,1],\lVert\cdot\rVert_\infty)$ that is dense, hence not closed (Weierstrass). The word *closed* in the theorem cannot be dropped. See [Closed vs Complete](../../2_concept_clarification/Closed%20vs%20Complete.md).

---

## 9. Orthogonal Decomposition

For a closed subspace $M$ of a Hilbert space $H$:

$$H=M\oplus M^\perp,\qquad x=Px+(x-Px),\qquad Px\perp(x-Px)$$

and the decomposition is unique.

Properties of $P:x\mapsto m^\ast$:

- **linear**, and $P^2=P$ (already in $M$ $\Rightarrow$ unchanged)
- **self-adjoint**: $\langle Px,y\rangle=\langle x,Py\rangle$
- **norm-decreasing**: $\lVert x\rVert^2=\lVert Px\rVert^2+\lVert x-Px\rVert^2$ (Pythagoras) so $\lVert Px\rVert\le\lVert x\rVert$

$M^\perp$ is **always a closed subspace**, whatever $M$ is: each $z\mapsto\langle z,y\rangle$ is continuous by Cauchy–Schwarz, so $M^\perp$ is an intersection of zero sets of continuous maps. This is the one place where the inner product interacts with closedness — through **continuity**, not through closure under an operation.

Read the decomposition as the exact version of "split an object into the part your model can represent plus the residual it cannot".

---

## 10. Correspondence with Machine Learning

**Least squares.** Minimising $\lVert y-A\theta\rVert^2$ over $\theta$ is projecting the observation $y$ onto the column space of $A$. The orthogonality condition of §8 says the residual is orthogonal to every column:

$$A^{\mathsf T}(y-A\hat\theta)=0\iff A^{\mathsf T}A\,\hat\theta=A^{\mathsf T}y$$

— the **normal equations are the orthogonality characterisation written in matrix form**. In finite dimensions completeness is automatic ($\mathbb{R}^n$), which is why undergraduate treatments never mention it; move to $L^2$ or an RKHS and it must be assumed explicitly.

**Conditional expectation is an $L^2$ projection.** Minimising $\mathbb{E}[(X-g)^2]$ over all $g$ measurable with respect to a sub-$\sigma$-algebra $\mathcal F$ is projecting $X\in L^2(\Omega)$ onto the closed subspace $L^2(\mathcal F)$. The minimiser is $\mathbb{E}[X\mid\mathcal F]$.

**Diffusion denoising is the same statement.** With $x_t=\alpha_tx_0+\sigma_t\varepsilon$, the objective $\mathbb{E}\lVert\varepsilon_\theta(x_t,t)-\varepsilon\rVert^2$ is minimised over functions of $x_t$ by $\varepsilon_\theta^\star(x_t,t)=\mathbb{E}[\varepsilon\mid x_t]$ — a projection, not a heuristic. It ties to the score by

$$\nabla_{x_t}\log p_t(x_t)=-\frac{\mathbb{E}[\varepsilon\mid x_t]}{\sigma_t},$$

so training a denoiser and learning a score are the same problem up to the noise scale. Score matching, $\mathbb{E}\lVert s_\theta(x)-\nabla\log p(x)\rVert^2$, is the same projection with a different target.

The transferable reading: **whenever a training objective is a squared $L^2$ distance, its Bayes-optimal solution is an orthogonal projection**, and §8 tells you the equation that characterises it.

---

## 11. Practical Checklist

1. Does the norm satisfy the parallelogram law? If not there is no inner product and the theorem is unavailable ([Inner Product and Hilbert Spaces](Inner%20Product%20and%20Hilbert%20Spaces.md) §7).
2. Is the space complete?
3. Is the target set non-empty, closed and convex? If not, expect existence or uniqueness to fail per §7.
4. Is it a **closed subspace**? If yes, solve via $\langle x-m^\ast,y\rangle=0$; if only convex, you get existence and uniqueness but no formula.

---

## 12. Key Takeaways

- Hilbert + non-empty closed convex $M$ $\Rightarrow$ nearest point **exists and is unique**.
- Proof shape: build a minimising sequence (inf only) $\to$ prove Cauchy (parallelogram + convexity) $\to$ take the limit (**completeness**) $\to$ land it back in $M$ (**closedness**) $\to$ uniqueness (parallelogram again).
- **Cauchy is a statement about distances; existence of the limit is a statement about the space; membership is a statement about the subset.** Three separate claims, three separate hypotheses.
- The parallelogram law is used twice, completeness exactly once.
- Convexity is closure under an operation; closedness is topological. They are unrelated, and the theorem needs both.
- For a **closed subspace**, nearest $\iff$ residual $\perp M$ — this is what makes the answer computable, and it is where the normal equations come from.
- $H=M\oplus M^\perp$ with $P$ linear, idempotent, self-adjoint, norm-decreasing; $M^\perp$ is always closed because the inner product is continuous.
- Squared-$L^2$ training objectives have projections as their optima: least squares, conditional expectation, diffusion denoising, score matching.
