# Metric vs Norm — A Structured Note

Related: [Metric Spaces](../0_fundations/Functional%20Analysis/Metric%20Spaces.md), [Normed Spaces](../0_fundations/Functional%20Analysis/Normed%20Spaces.md), [Induced Structures](../0_fundations/Functional%20Analysis/Induced%20Structures.md).

## 1. One-Line Distinction

- **Metric**: how far apart two elements are. Needs only a set.
- **Norm**: how big one element is. Needs a vector space.

> A metric compares two things. A norm measures one thing.

---

## 2. Definitions Side by Side

| | Metric $d(x,y)$ | Norm $\lVert x\rVert$ |
|---|---|---|
| Lives on | any set $X$ | a vector space $X$ |
| Arity | two elements | one element |
| Axiom 1 | $d(x,y)=0 \Leftrightarrow x=y$ | $\lVert x\rVert=0 \Leftrightarrow x=0$ |
| Axiom 2 | $d(x,y)=d(y,x)$ | $\lVert \lambda x\rVert=\lvert\lambda\rvert\lVert x\rVert$ |
| Axiom 3 | $d(x,y)\le d(x,z)+d(z,y)$ | $\lVert x+y\rVert\le\lVert x\rVert+\lVert y\rVert$ |

The structural difference sits in axiom 2: symmetry is a statement about a *pair*; homogeneity is a statement about *scaling*, which only makes sense when multiplication by scalars exists.

---

## 3. The Bridge: Every Norm Induces a Metric

Define $d(x,y):=\lVert x-y\rVert$. The metric axioms follow:

- $d(x,y)=0 \Leftrightarrow \lVert x-y\rVert = 0 \Leftrightarrow x=y$ — positivity.
- $d(y,x)=\lVert-(x-y)\rVert=\lvert-1\rvert\lVert x-y\rVert=d(x,y)$ — **symmetry comes from homogeneity** with $\lambda=-1$.
- $d(x,y)=\lVert(x-z)+(z-y)\rVert\le d(x,z)+d(z,y)$ — triangle inequality carries over.

So: **normed space $\Rightarrow$ metric space**, always. That is why completeness, convergence and Cauchy sequences are defined for normed spaces without any new work.

---

## 4. The Converse Fails — and There Is a Criterion

Not every metric on a vector space comes from a norm. A metric $d$ is induced by a norm **iff** it is

1. **translation invariant**: $d(x+a,\,y+a)=d(x,y)$, and
2. **absolutely homogeneous**: $d(\lambda x,\lambda y)=\lvert\lambda\rvert\, d(x,y)$.

Then $\lVert x\rVert:=d(x,0)$ is a norm inducing $d$.

**Counterexample.** The discrete metric $d(x,y)=1$ for $x\ne y$ on $\mathbb{R}$: $d(2x,0)=1$ but $2\,d(x,0)=2$. Homogeneity fails, so no norm induces it.

> Mental model: a metric only knows "how far"; a norm also knows "twice as far".

---

## 5. What the Extra Structure Buys

Because a norm interacts with addition and scaling:

- **Scaling is predictable.** $\lVert \lambda x\rVert$ is determined by $\lVert x\rVert$. A bare metric gives no such rule.
- **One ball determines all balls.** Every ball is a translated, scaled copy of the unit ball, so the geometry of a norm is a single convex symmetric shape (diamond / circle / square on $\mathbb{R}^2$).
- **Comparison theory exists.** Two norms can be compared by constants, $c_1\lVert x\rVert \le \lvert x\rvert \le c_2\lVert x\rVert$ — the notion of *equivalent norms* (see [Normed Spaces](../0_fundations/Functional%20Analysis/Normed%20Spaces.md)). Two arbitrary metrics have no such clean comparison.
- **Operators can be measured.** $\lVert T\rVert = \sup_{\lVert x\rVert\le 1}\lVert Tx\rVert$ needs linearity plus a norm; it gives Lipschitz control of network layers (spectral normalization). No analogue from a metric alone.

---

## 6. When Only a Metric Is Available (ML-relevant)

The distinction is not academic in generative modelling:

- **The space of probability distributions $\mathcal{P}(X)$ is convex, not a vector space** — $\mu+\nu$ is not a probability measure. So Wasserstein distance $W_p(\mu,\nu)$ is a **metric**, not a norm, and there is no "$\lVert\mu\rVert_{W}$".
- Widen the space to **signed measures**, which do form a vector space, and norms reappear: total variation $\lVert\mu\rVert_{TV}$ is a genuine norm, and $d_{TV}(\mu,\nu)=\lVert\mu-\nu\rVert_{TV}$ is its induced metric.
- Practical consequence: results proved with norm machinery (linearity, operator norms, duality) do not transfer to $W_p$ for free. This is why optimal transport needs its own geometry rather than reusing Banach-space theory.

---

## 7. Comparison Table

| Aspect | Metric | Norm |
|---|---|---|
| Underlying structure | set | vector space |
| Measures | distance between two elements | size of one element |
| Scaling behaviour | unconstrained | $\lVert\lambda x\rVert=\lvert\lambda\rvert\lVert x\rVert$ |
| Geometry | balls can differ from place to place | all balls are copies of the unit ball |
| Induces the other? | no (needs translation invariance + homogeneity) | yes, always: $d=\lVert x-y\rVert$ |
| Typical ML example | $W_p$ on distributions | $\lVert\theta\rVert_2$, $\lVert W\rVert_{\mathrm{op}}$, $L^p$ norms |

---

## 8. One-Sentence Summary

> A **norm** is the stronger notion: it measures single elements, respects scaling, and automatically produces a **metric** via $d(x,y)=\lVert x-y\rVert$ — while a metric compares pairs on any set at all and only comes from a norm when it is translation invariant and homogeneous.
