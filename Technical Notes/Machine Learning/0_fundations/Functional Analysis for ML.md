# Functional Analysis for ML

> Running notes for the functional analysis lecture series (slides in Chinese; notes in English).
> Slides & syllabus: `E:\functional analysis learning`.
> One entry per recording session. Entries are appended over time.

---

## Entry 1 | L1 Metric Spaces: Definition, Convergence, Cauchy (2026-07-28)

### 0. Symbols in this entry

| Symbol | Type | Meaning |
|--------|------|---------|
| $X$ | set | the underlying set; its elements may be numbers, vectors, functions, or distributions |
| $d$ | $X \times X \to [0,\infty)$ | metric ("ruler"): eats two elements, returns a distance |
| $(X, d)$ | pair | a metric space: the set bundled with its ruler |
| $x_n$ | element of $X$ | the $n$-th term of a sequence; $n$ encodes order |
| $\varepsilon$ | number | an arbitrarily small positive radius |
| $C[0,1]$ | set of functions | all continuous $f : [0,1] \to \mathbb{R}$ |
| $L^1(\mathbb{R})$ | set of functions | all integrable functions; probability densities live here |

### 1. The three axioms of a metric

$d$ is a **metric** on $X$ iff for all $x, y, z \in X$:

1. **Non-negativity & identity**: $d(x,y) \ge 0$, and $d(x,y) = 0 \Leftrightarrow x = y$.
	- Zero distance = same element.
2. **Symmetry**: $d(x,y) = d(y,x)$.
	- Same distance both ways.
3. **Triangle inequality**: $d(x,y) \le d(x,z) + d(z,y)$.
	- A detour is never shorter.

### 2. What a metric space consists of

- A metric space **is** the ordered pair $(X, d)$.
	- Not $X$ alone. Not $d$ alone. The bundle.
	- The parentheses mean "ordered pair" (same symbol as intervals/coordinates; context decides).
- A "point" of the space = an **element** of $X$.
	- If $X$ is a set of functions, each element is one whole function.
	- View a function as an infinite-dimensional vector: the $x$-th coordinate of $f$ is $f(x)$.
- $X$ must be specified in advance: domain, codomain, defining property.
	- Example: $C[0,1]$. Example: $L^1(\mathbb{R})$.
- The same set can carry **different metrics** → different metric spaces.
	- On $\mathbb{R}^2$: Euclidean $d_2$ vs. Manhattan $d_1$.
	- On $C[0,1]$: sup metric $d_\infty(f,g) = \max_x |f(x) - g(x)|$ vs. integral metric $d_1(f,g) = \int |f-g|\,dx$.
- Same pattern everywhere in math: group $(G, \circ)$, probability space $(\Omega, \mathcal{F}, P)$, normed space $(V, \|\cdot\|)$.

### 3. Convergence of sequences in a metric space

- **Subject of the definition**: a sequence in $(X, d)$.
	- A sequence assigns to each index $n = 1, 2, 3, \dots$ an element $x_n \in X$.
	- $n$ is pure order. Think "time step".
- **Definition**: $x_n \to x \iff d(x_n, x) \to 0$.
- Why this is clever:
	- $d(x_n, x)$ is always just a real number.
	- So convergence in any abstract space **reduces to** convergence of a real sequence — a known concept from calculus.
- Geometric picture: for every $\varepsilon$-ball around $x$, the sequence eventually stays inside.
- **Convergence depends on the metric.**
	- Spike functions $f_n$: height $1$, width $1/n$.
	- Under $d_1$: area $\to 0$, so $f_n \to 0$. ✓
	- Under $d_\infty$: max stays $1$, no convergence. ✗
	- Rule: fix the metric first; only then talk about convergence.
- ML correspondence:
	- Choosing a loss = choosing a metric.
	- Empirical loss (training set) and population $L^2$ distance are different rulers.
	- Their mismatch = the generalization gap.

### 4. Cauchy sequences — the essentials

- **Definition**: $\forall \varepsilon > 0\ \exists N$ such that $m, n > N \Rightarrow d(x_m, x_n) < \varepsilon$.
- Key property: it only inspects **internal** pairwise gaps.
	- No knowledge of the limit is required.
	- Value: you can discuss "settling down" while the limit is unknown.
- Relation to convergence:
	- Convergent $\Rightarrow$ Cauchy. Always.
	- Cauchy $\Rightarrow$ convergent: **only in a complete space**.
	- Complete $\iff$ every Cauchy sequence converges to an element **inside** the space.
	- Counterexample: in $\mathbb{Q}$, the sequence $1, 1.4, 1.41, \dots$ is Cauchy, but $\sqrt{2} \notin \mathbb{Q}$. The space has a hole.
- **Warning**: vanishing successive differences $\ne$ Cauchy.
	- $d(x_{n+1}, x_n) \to 0$ is strictly weaker.
	- Counterexample: $x_n = 1 + \tfrac{1}{2} + \dots + \tfrac{1}{n}$. Steps shrink, yet $x_n \to \infty$.
	- Practical reading: "loss curve flattened" / small $\|\theta_{n+1} - \theta_n\|$ certifies only small steps. It is an engineering proxy, not proof of convergence.
- Connection to NN training (brainstorm archive; details in syllabus "Research connections"):
	- Training = a sequence $f_{\theta_1}, f_{\theta_2}, \dots$ in a function space.
	- "Training converged" rigorously means: this sequence converges under some chosen metric.
	- Constant-LR SGD: generally does **not** converge (oscillation / stationary distribution).
	- NTK regime (infinite width): provable convergence to a kernel-regression solution.
	- Mean-field regime: training = Wasserstein gradient flow of the neuron distribution.
	- Completeness pitfall: the function class of a fixed architecture is **not closed** in $L^p$ (Petersen–Raslan–Voigtlaender). A Cauchy sequence of networks can approach a function no such network represents. Hence theory works in complete spaces: $L^2$, RKHS.
