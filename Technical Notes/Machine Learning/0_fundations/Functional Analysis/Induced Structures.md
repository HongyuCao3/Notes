# Induced: What the Word Means in Mathematics

> Terminology note. Scope: the meaning of the word "induced" and examples of its use. Nothing else.
> Encountered in "a norm **induces** a metric" ([Functional Analysis for Machine Learning](Functional%20Analysis%20for%20Machine%20Learning.md), L2).

---

## 0. Symbols

| Symbol | Type | Meaning |
|--------|------|---------|
| $X$ | set / vector space | the underlying set; elements may be numbers, vectors, or functions |
| $d$ | $X \times X \to [0,\infty)$ | a metric: eats two elements, returns a distance |
| $\lVert \cdot \rVert$ | $X \to [0,\infty)$ | a norm: eats one element, returns its length |
| $\langle \cdot,\cdot \rangle$ | $X \times X \to \mathbb{R}$ | an inner product |
| $T$ | $X \to Y$ | a map between sets |

---

## 1. The Meaning

"Structure $A$ **induces** structure $B$" means:

> there is a fixed construction that takes $A$ as its **only** input and returns $B$.

Three assertions are packed into the word:

1. **No extra choices.** The construction uses $A$ alone — no basis, no coordinates, no parameter, no arbitrary selection. This is the substantive part.
2. **Compatibility.** The axioms of $B$ follow from the axioms of $A$; statements about $B$ can be rewritten in terms of $A$.
3. **One direction only.** $A$ determines $B$. Not every $B$ arises this way.

Near-synonym: **canonical** (same idea, emphasis on "the only natural choice").

Not a synonym: **generated**. *Generated* = close up a small seed under allowed operations, staying in the same category (generated subspace, generated $\sigma$-algebra). *Induced* = cross over to a different kind of structure by a fixed recipe.

---

## 2. The Standard Example: A Norm Induces a Metric

Given a norm on $X$, define

$$d(x,y) := \lVert x - y \rVert .$$

Nothing beyond $\lVert\cdot\rVert$ was supplied → this is an induced metric. The metric axioms follow from the norm axioms:

- $d(x,y) = 0 \Leftrightarrow \lVert x-y\rVert = 0 \Leftrightarrow x = y$ — from positivity.
- $d(y,x) = \lVert -(x-y)\rVert = \lvert -1\rvert\,\lVert x-y\rVert = d(x,y)$ — from homogeneity with $\lambda = -1$.
- $d(x,y) = \lVert (x-z)+(z-y)\rVert \le d(x,z) + d(z,y)$ — from the triangle inequality.

So every normed space **is** a metric space, and a Banach space is by definition a normed space that is complete in its induced metric.

---

## 3. More Examples

| Input $A$ | Induced $B$ | Construction |
|-----------|-------------|--------------|
| inner product | norm | $\lVert x \rVert = \sqrt{\langle x,x\rangle}$ |
| metric $d$ | topology | open sets = unions of balls $\{y : d(x,y) < r\}$ |
| metric $d$ | convergence / Cauchy / completeness | $x_n \to x :\Leftrightarrow d(x_n,x) \to 0$, etc. |
| metric on $X$, subset $S \subseteq X$ | metric on $S$ | restriction $d\vert_{S\times S}$ (*subspace metric*) |
| norms on $X$ and $Y$ | operator norm on maps $X \to Y$ | $\lVert T\rVert = \sup_{\lVert x\rVert \le 1}\lVert Tx\rVert$ |
| map $T$, measure $\mu$ | pushforward measure | $(T_\sharp\mu)(B) = \mu(T^{-1}(B))$ |
| map $T$, $\sigma$-algebra on $Y$ | $\sigma$-algebra on $X$ | $\{T^{-1}(B) : B \text{ measurable}\}$ |

Notes on reading the table:

- Some constructions take two inputs (operator norm, pushforward). Still induced: what matters is that no input *beyond the listed structures* is needed.
- The chain **inner product $\to$ norm $\to$ metric $\to$ topology** is a series of induced steps. Every step loses information, and every step is one-directional.

---

## 4. One Direction Only — Examples

- A metric need not come from a norm. The discrete metric $d(x,y) = 1$ for $x \ne y$ fails homogeneity: $d(2x,0) = 1 \ne 2\,d(x,0)$.
- A norm need not come from an inner product. $\lVert\cdot\rVert_1$ on $\mathbb{R}^2$ violates the parallelogram law at $x = e_1$, $y = e_2$.
- A topology need not come from a metric. On any $X$ with at least two elements, $\tau = \{\emptyset, X\}$ is a topology, but no metric induces it.

> **Takeaway:** "$A$ induces $B$" says $B$ is fully determined by $A$ and carries no information beyond it — and that the reverse reading is a separate claim needing its own proof or counterexample.
