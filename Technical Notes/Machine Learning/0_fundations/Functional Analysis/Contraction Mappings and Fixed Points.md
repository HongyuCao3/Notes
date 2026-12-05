# Contraction Mappings and Fixed Points

> Scope: fixed points, contraction mappings, the Banach fixed point theorem, and what each hypothesis is actually doing. Source: functional analysis lecture L4.
> Companion notes: [Metric Spaces](Metric%20Spaces.md), [Banach Spaces and Completeness](Banach%20Spaces%20and%20Completeness.md), [Fixed Point Theory for Residual and Implicit Networks](../../3_framework_applicability/Fixed%20Point%20Theory%20for%20Residual%20and%20Implicit%20Networks.md).

---

## 0. Symbols

| Symbol | Type | Meaning |
|--------|------|---------|
| $(X,d)$ | ordered pair | non-empty complete metric space |
| $T$ | $X\to X$ | the map being iterated; the image must stay in $X$ or iteration stops |
| $x^\ast$ | element of $X$ | fixed point: $T(x^\ast)=x^\ast$ |
| $q$ | number in $[0,1)$ | contraction constant — **independent of $x,y$** |
| $L$ | number in $[0,\infty)$ | Lipschitz constant (contraction is the case $L<1$) |
| $x_0$ | element of $X$ | starting point, arbitrary |
| $x_n$ | element of $X$ | $x_{n+1}=T(x_n)$, $n=0,1,2,\dots$ |
| $d_0$ | number in $[0,\infty)$ | $d(x_1,x_0)$ — fixed once the start is chosen |

---

## 1. Fixed Point

Let $X$ be a non-empty set and $T:X\to X$. A point $x^\ast\in X$ with $T(x^\ast)=x^\ast$ is a **fixed point** of $T$.

The definition says what a fixed point *is*, not that one *exists*. All three cases occur: none ($T(x)=x+1$), exactly one, infinitely many ($T=\mathrm{id}$).

**Solving equations is finding fixed points.** $f(x^\ast)=0 \iff x^\ast=T(x^\ast)$ with $T(x)=x-f(x)$. The rewriting is free; different rewritings give different $T$ (Newton's method is another one) and therefore different convergence behaviour.

---

## 2. Lipschitz and Contraction

**Lipschitz**: there exists $L\ge0$ with $d(T(x),T(y))\le L\,d(x,y)$ for **all** $x,y\in X$.

**Contraction**: Lipschitz with a constant $q<1$.

$$d(T(x),T(y))\le q\,d(x,y)\qquad \forall x,y\in X,\quad 0\le q<1$$

The whole content is the word *all*: one constant must dominate every pair simultaneously. A contraction is automatically (uniformly) continuous — take $\delta=\varepsilon/q$ — which is needed in §4 step 4.

> **Trap — pointwise strict $<$ does not replace uniform $\le q$.**
> On $X=[1,\infty)$ (complete), $T(x)=x+\tfrac1x$ satisfies $d(T(x),T(y))<d(x,y)$ for every $x\ne y$, yet $T$ has no fixed point: the graph of $T$ and the diagonal are separated by a gap $1/x$ that shrinks but never closes. The per-pair contraction ratios creep up towards $1$, so no single $q<1$ covers them.

---

## 3. Theorem (Banach Fixed Point / Contraction Mapping Principle)

Let $(X,d)$ be a **non-empty complete** metric space and let $T:X\to X$ be a **contraction** with constant $q\in[0,1)$. Then $T$ has **exactly one** fixed point $x^\ast\in X$, and for **every** $x_0\in X$ the iterates $x_{n+1}=T(x_n)$ converge to $x^\ast$.

Three separate claims: existence, uniqueness, independence of the starting point.

---

## 4. Proof Skeleton

| # | What the step produces | Which hypothesis it consumes |
|---|---|---|
| 1 | $d(x_{n+1},x_n)\le q^{\,n}d_0$ | contraction, applied to consecutive pairs and unrolled |
| 2 | $d(x_n,x_m)\le\dfrac{q^{\,n}}{1-q}\,d_0$ for all $m>n$, a bound **independent of $m$** $\Rightarrow\ \{x_n\}$ is Cauchy | triangle inequality + $q<1$ (geometric series converges) |
| 3 | $x_n\to x^\ast$ for some $x^\ast\in X$ | **completeness — used exactly once, unavoidably** |
| 4 | $T(x^\ast)=x^\ast$: the sequence $\{T(x_n)\}$ equals $\{x_{n+1}\}\to x^\ast$ and also $\to T(x^\ast)$ | continuity of $T$ (from §2) + uniqueness of limits |
| 5 | uniqueness: $r=d(x^\ast,y^\ast)\le q\,r\Rightarrow(1-q)r\le0\Rightarrow r=0$ | $q<1$ **again** |

Two accounting facts that are easy to miss:

- **$q<1$ is consumed twice** — row 2 (decay) and row 5 (uniqueness). They fail differently: with $q=1$ and $T(x)=x+1$ existence dies; with $q=1$ and $T=\mathrm{id}$ existence survives but uniqueness dies.
- **Completeness is consumed once**, and nothing else can substitute for it.

---

## 5. The Insight Worth Keeping

**Two statements that are easy to merge, and must not be.**

- Steps 1–2 live in $\mathbb{R}$. They are assertions about the *numbers* $d(x_n,x_m)$. Their entire output is **Cauchy**.
- Step 3 lives in $X$. Its output is an **element**. Only completeness produces elements.

Decisive test: on $X=(0,1)$ with $T(x)=x/2$ the constant is $q=\tfrac12$, the geometric series still converges, the iterates $\tfrac12,\tfrac14,\dots$ are still Cauchy — and there is no fixed point, because the limit $0$ is not in $X$. So "the series converges" cannot by itself have constructed anything.

**Transferable lemma** (no contraction needed, any metric space):

$$\sum_{n\ge0} d(x_{n+1},x_n)<\infty \implies \{x_n\}\ \text{is Cauchy}.$$

The proof is step 2 verbatim: consecutive gaps bound $d(x_n,x_m)$ by a tail of a convergent series. **The only job the contraction hypothesis does in the whole theorem is to make that series geometric, hence summable.**

- The converse is false: $x_n=\sum_{k\le n}(-1)^k/k$ converges (so is Cauchy) while $\sum 1/k=\infty$.
- Standard repair: every Cauchy sequence has a **subsequence** with summable gaps. This is the device used to prove $L^p$ is complete.
- Normed version: absolutely convergent $\Rightarrow$ convergent — and that implication *characterises* Banach spaces ([Banach Spaces and Completeness](Banach%20Spaces%20and%20Completeness.md) §3). The lemma and completeness are the two halves of the same statement.

---

## 6. Where It Breaks

| Hypothesis dropped | Example | Fails at step | Symptom |
|---|---|---|---|
| completeness of $X$ | $X=(0,1)$, $T(x)=x/2$ | 3 | iterates Cauchy, limit $0\notin X$ |
| $q<1$, taking $q=1$ | $T(x)=x+1$ on $\mathbb{R}$ | 2 | gaps never decay |
| $q<1$, taking $q=1$ | $T=\mathrm{id}$ | 5 | existence fine, uniqueness gone |
| uniform $q$ (only strict $<$) | $T(x)=x+\tfrac1x$ on $[1,\infty)$ | 1–2 | no single decay factor to unroll |
| $T(X)\subseteq X$ | image leaves $X$ | 1 | $x_2$ is undefined |

**Repair for the last row**: shrink $X$ to a closed subset that $T$ maps into itself. Legitimate because closed subsets of complete spaces stay complete ([Banach Spaces and Completeness](Banach%20Spaces%20and%20Completeness.md) §7). Shrinking the domain is the first thing to try, not a reason to abandon the theorem.

---

## 7. Rate of Convergence

$$\text{a priori:}\quad d(x_n,x^\ast)\le\frac{q^{\,n}}{1-q}d_0 \qquad\qquad \text{a posteriori:}\quad d(x_n,x^\ast)\le\frac{q}{1-q}\,d(x_n,x_{n-1})$$

- The a priori bound is step 2 with $m\to\infty$; computable **before** iterating, so it answers "how many steps do I need": $n\approx\ln\varepsilon/\ln q$.
- The a posteriori bound uses only the last observed displacement; usually tighter, and it is the standard **stopping rule** in solvers.

**Vocabulary warning.** The same behaviour "error multiplied by a constant $q<1$ each step" is called *geometric* convergence (the errors form a geometric sequence), *linear* convergence (numerical analysis: $e_{n+1}\approx Ce_n$), and *exponential* convergence ($q^n=e^{n\ln q}$). All three names, one phenomenon. Do **not** confuse with *quadratic* convergence $e_{n+1}\approx Ce_n^2$ (Newton's method), which is genuinely faster.

---

## 8. Practical Checklist

1. Is $X$ complete under the metric you chose?
2. Does $T$ map $X$ into $X$? (If not: shrink to a closed invariant subset.)
3. Is there **one** $q<1$ valid for all $x,y$? For differentiable $T$ on an interval, $\lvert T'\rvert\le q<1$ holding uniformly is the usual certificate.

All three yes $\Rightarrow$ existence, uniqueness, and $q^{\,n}$ error decay from any start.

---

## 9. Generalisation

If some iterate $T^k$ ($k\ge1$) is a contraction, then $T$ still has a unique fixed point and the iterates still converge. Single steps may temporarily push points apart; only the $k$-step composite has to contract. Proof sketch: apply the theorem to $T^k$, then check that $T$ maps its fixed point to a fixed point of $T^k$, so uniqueness forces them to coincide.

---

## 10. Correspondence with Machine Learning

- **Applies**: value iteration in reinforcement learning — the Bellman operator is a $\gamma$-contraction in the sup norm, so the optimal value function exists and is unique.
- **Does not apply**: gradient descent on a general network, where no uniform $q<1$ exists. Note that even if it did, the conclusion "every starting point converges to the same limit" would be fatal for a feature extractor — all inputs would collapse to one representation.
- Full treatment, including why residual connections deliberately sit at $q\approx1$: [Fixed Point Theory for Residual and Implicit Networks](../../3_framework_applicability/Fixed%20Point%20Theory%20for%20Residual%20and%20Implicit%20Networks.md).

---

## 11. Key Takeaways

- Contraction = Lipschitz with **one** constant $q<1$ valid for all pairs; pointwise strict $<$ is not enough.
- The theorem gives three things at once: existence, uniqueness, start-independence.
- The proof separates cleanly: **$q<1$ buys Cauchy (a statement in $\mathbb{R}$); completeness buys the limit (a statement in $X$).** Never merge these.
- Reusable core: summable consecutive gaps $\Rightarrow$ Cauchy. Contraction's only role is to make those gaps geometric.
- $q<1$ is used twice — decay and uniqueness — and they fail independently.
- Error decays like $q^{\,n}$; "geometric" = "linear" = "exponential" convergence, all one thing.
