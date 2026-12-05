# Metric Spaces

> Scope: distance, convergence, Cauchy sequences, completeness. Source: functional analysis lecture L1.
> Companion notes: [Normed Spaces](Normed%20Spaces.md), [Metric vs Norm](../../2_concept_clarification/Metric%20vs%20Norm.md), [Induced Structures](Induced%20Structures.md).

---

## 0. Symbols

| Symbol | Type | Meaning |
|--------|------|---------|
| $X$ | set | the underlying set; elements may be numbers, vectors, functions, or measures |
| $d$ | $X \times X \to [0,\infty)$ | metric: eats two elements, returns a distance |
| $(X,d)$ | ordered pair | a metric space: the set bundled with its metric |
| $x_n$ | element of $X$ | the $n$-th term of a sequence; $n$ encodes order only |
| $\varepsilon$ | number | an arbitrarily small positive radius |
| $C[0,1]$ | set of functions | all continuous $f:[0,1]\to\mathbb{R}$ |

---

## 1. The Three Axioms

$d$ is a **metric** on $X$ iff for all $x,y,z \in X$:

1. **Positivity / identity**: $d(x,y)\ge 0$, and $d(x,y)=0 \Leftrightarrow x=y$.
2. **Symmetry**: $d(x,y)=d(y,x)$.
3. **Triangle inequality**: $d(x,y)\le d(x,z)+d(z,y)$ — a detour is never shorter.

---

## 2. What a Metric Space Is

- A metric space **is** the pair $(X,d)$ — not $X$ alone, not $d$ alone.
- An element of $X$ may be a whole function. Useful picture: a function is an infinite-dimensional vector whose $x$-th coordinate is $f(x)$.
- $X$ must be specified in advance: domain, codomain, defining property. Examples: $C[0,1]$; $L^1(\mathbb{R})$ (where probability densities live).
- Same bundling pattern elsewhere: group $(G,\circ)$, probability space $(\Omega,\mathcal{F},P)$, normed space $(V,\lVert\cdot\rVert)$.

**One set, many metrics.** The metric is a choice, not a property of the set:

- On $\mathbb{R}^2$: Euclidean $d_2$ vs. Manhattan $d_1$.
- On $C[0,1]$: $d_\infty(f,g)=\max_x|f(x)-g(x)|$ vs. $d_1(f,g)=\int|f-g|\,dx$.

---

## 3. Convergence

- **Subject of the definition**: a sequence in a metric space $(X,d)$ — an assignment $n \mapsto x_n \in X$ for $n = 1,2,3,\dots$
- **Definition**: $x_n \to x \iff d(x_n,x)\to 0$.
- Why this is the right move: $d(x_n,x)$ is always a real number, so convergence in *any* abstract space reduces to convergence of a real sequence.
- Picture: for every $\varepsilon$-ball around $x$, the sequence eventually stays inside.

**Convergence depends on the metric.** Spike functions $f_n$ (height $1$, width $1/n$):

- Under $d_1$ (area): $f_n \to 0$. ✓
- Under $d_\infty$ (max): no convergence. ✗
- Rule: fix the metric first, then talk about convergence.

---

## 4. Cauchy Sequences

- **Definition**: $\forall \varepsilon>0\ \exists N$ such that $m,n>N \Rightarrow d(x_m,x_n)<\varepsilon$.
- It inspects only **internal** gaps — no knowledge of a limit required. That is its value: you can say "the sequence is settling down" before knowing what it settles to.
- Convergent $\Rightarrow$ Cauchy, always. The converse needs completeness (§5).

**Warning — vanishing steps are not Cauchy.**

- $d(x_{n+1},x_n)\to 0$ is strictly weaker than Cauchy.
- Counterexample: $x_n = 1+\tfrac12+\dots+\tfrac1n$. Steps shrink, yet $x_n \to \infty$.
- Practical reading: "the loss curve flattened" or small $\lVert\theta_{n+1}-\theta_n\rVert$ certifies small steps only. Engineering proxy, not proof of convergence.

---

## 5. Completeness

- **Definition**: $(X,d)$ is **complete** iff every Cauchy sequence in $X$ converges to an element **inside** $X$.
- The subject is the **space**, not one sequence: the definition quantifies over all Cauchy sequences.
- The limit must land in $X$. A limit existing in some larger space is precisely the failure mode.
- Counterexample: $\mathbb{Q}$ with $d(x,y)=|x-y|$. The sequence $1,\ 1.4,\ 1.41,\dots$ is Cauchy but $\sqrt2 \notin \mathbb{Q}$ — the space has a hole.
- Completeness is not a property of the set alone; it depends on the metric (see [Normed Spaces](Normed%20Spaces.md) §10 for $C[0,1]$ under two different norms).

---

## 6. Correspondence with ML

- Choosing a loss = choosing a metric. Empirical loss and population $L^2$ distance are different rulers; their mismatch is the generalization gap.
- Training is a sequence $f_{\theta_1}, f_{\theta_2},\dots$ in a function space. "Training converged" is only meaningful once a metric is fixed.
- Constant-learning-rate SGD generally does **not** converge (oscillation / stationary distribution).
- Why completeness matters later: the function class of a fixed architecture is not closed in $L^p$ (Petersen–Raslan–Voigtlaender), so a Cauchy sequence of networks can approach a function no such network represents. Theory therefore works in complete spaces ($L^2$, RKHS).

---

## 7. Key Takeaways

- Metric space = $(X,d)$; the ruler is chosen, not intrinsic.
- Convergence $\Leftrightarrow$ $d(x_n,x)\to 0$: abstract convergence reduces to a real sequence.
- Cauchy = internal gaps vanish; needs no limit.
- Complete = every Cauchy sequence has its limit inside the space.
- Shrinking steps $\ne$ Cauchy $\ne$ convergent-in-this-space. Three distinct statements.
