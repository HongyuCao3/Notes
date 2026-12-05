# Normed Spaces and Equivalence of Norms

> Scope: norm axioms, unit balls, norms on function spaces, and when two norms are interchangeable. Source: functional analysis lecture L2.
> Companion notes: [Metric Spaces](Metric%20Spaces.md), [Metric vs Norm](../../2_concept_clarification/Metric%20vs%20Norm.md), [Induced Structures](Induced%20Structures.md), [Dimension of a Vector Space](Dimension%20of%20a%20Vector%20Space.md).
> Completeness / Banach spaces: next lecture, not covered here.

---

## 0. Symbols

| Symbol | Type | Meaning |
|--------|------|---------|
| $X$ | real vector space | elements can be added and scaled; may be functions |
| $\lVert\cdot\rVert$, $\lvert\cdot\rvert$ | $X \to [0,\infty)$ | two norms on the same space |
| $\lambda$ | real number | scaling factor |
| $B$ | subset of $X$ | unit ball $\{x : \lVert x\rVert \le 1\}$ |
| $c_1,c_2$ | positive numbers | constants **independent of $x$** |
| $e_i$ | element of $X$ | $i$-th basis vector / $i$-th coordinate sequence |
| $C[a,b]$ | set of functions | all continuous $f:[a,b]\to\mathbb{R}$ |

---

## 1. Prerequisite: A Vector Space

A norm needs addition and scaling, so the underlying set must be a **vector space**: for all $f,g \in X$ and $\lambda \in \mathbb{R}$, $f+g \in X$ and $\lambda f \in X$.

Examples: $\mathbb{R}^n$; $C[0,1]$ (addition is pointwise: $(f+g)(x)=f(x)+g(x)$); all real polynomials.

---

## 2. The Three Axioms

$\lVert\cdot\rVert : X \to [0,\infty)$ is a **norm** iff for all $x,y \in X$, $\lambda \in \mathbb{R}$:

1. **Positivity**: $\lVert x\rVert = 0 \Leftrightarrow x=0$.
2. **Absolute homogeneity**: $\lVert \lambda x\rVert = |\lambda|\,\lVert x\rVert$.
3. **Triangle inequality**: $\lVert x+y\rVert \le \lVert x\rVert + \lVert y\rVert$.

The pair $(X,\lVert\cdot\rVert)$ is a **normed space**.

---

## 3. A Norm Induces a Metric

$$d(x,y) := \lVert x-y\rVert$$

satisfies the metric axioms, so every normed space is automatically a metric space and the whole vocabulary of [Metric Spaces](Metric%20Spaces.md) applies. The converse fails — see [Metric vs Norm](../../2_concept_clarification/Metric%20vs%20Norm.md).

---

## 4. The Unit Ball Encodes the Norm

$B = \{x \in X : \lVert x\rVert \le 1\}$. On $\mathbb{R}^2$:

- $\lVert x\rVert_1 = |x_1|+|x_2|$ → diamond
- $\lVert x\rVert_2 = \sqrt{x_1^2+x_2^2}$ → circle
- $\lVert x\rVert_\infty = \max(|x_1|,|x_2|)$ → square

A unit ball is always convex, bounded, and symmetric about the origin. Bigger ball ⇒ smaller norm values for the same element.

---

## 5. Norms on Function Spaces

For $f \in C[a,b]$:

- **Sup norm**: $\lVert f\rVert_\infty = \max_x |f(x)|$ — worst-case deviation; small value ⇒ the whole curve sits in a narrow band.
- **$L^1$ norm**: $\lVert f\rVert_1 = \int |f|\,dx$ — total deviation (area).
- **$L^2$ norm**: $\lVert f\rVert_2 = \sqrt{\int f^2 dx}$ — energy type, penalizes large deviations more.
- General: $\lVert f\rVert_p^p = \int |f|^p dx$, $p \ge 1$.

One $f$, three norms, three different numbers. Which one is "the" size is a modelling choice.

---

## 6. Equivalence of Norms — Definition

Let $\lVert\cdot\rVert$ and $\lvert\cdot\rvert$ be two norms on the same $X$. They are **equivalent** iff there exist constants $c_1,c_2>0$ such that for **all** $x \in X$:

$$c_1\lVert x\rVert \ \le\ \lvert x\rvert \ \le\ c_2\lVert x\rVert$$

- Left half: $\lvert\cdot\rvert$ cannot be arbitrarily small relative to $\lVert\cdot\rVert$.
- Right half: nor arbitrarily large.
- The whole difficulty is "$c_1,c_2$ independent of $x$". Constants that must shrink or grow with $x$ do not count.
- Geometrically: the two unit balls sandwich each other, $c_1 B \subseteq B' \subseteq c_2 B$.

---

## 7. Three Equivalent Readings

If two norms are equivalent, the following are all equivalent statements:

1. **Same convergent sequences**: $\lVert x_n - x\rVert \to 0 \iff \lvert x_n - x\rvert \to 0$. Same Cauchy sequences too.
2. **Same open sets** — the two norms induce the same topology.
3. **The identity map is bounded both ways**: $\mathrm{id}:(X,\lVert\cdot\rVert)\to(X,\lvert\cdot\rvert)$ and its inverse are both bounded.

Consequence: under equivalence you never have to say which norm you meant. Without it, "converged" and "the error got small" are ambiguous.

---

## 8. Finite Dimension: All Norms Are Equivalent

*What "finite-dimensional" means and how to check it: [Dimension of a Vector Space](Dimension%20of%20a%20Vector%20Space.md).*

**Theorem.** On a finite-dimensional real vector space, any two norms are equivalent.

Proof in three steps (compare an arbitrary $\lvert\cdot\rvert$ with $\lVert\cdot\rVert_1$; equivalence is transitive):

1. **Upper bound.** Expand $x=\sum_i x_i e_i$ and use the triangle inequality:
   $\lvert x\rvert \le \sum_i |x_i|\,\lvert e_i\rvert \le c_2 \lVert x\rVert_1$ with $c_2=\max_i \lvert e_i\rvert$.
2. **Continuity.** Step 1 makes $g(x)=\lvert x\rvert$ continuous with respect to $\lVert\cdot\rVert_1$.
3. **Lower bound.** The sphere $S=\{\lVert x\rVert_1=1\}$ is closed and bounded, hence **compact**, so the continuous $g$ attains a minimum $c_1$ on $S$; $c_1>0$ because $g$ vanishes only at $0 \notin S$.

Concrete instance on $\mathbb{R}^2$ with $\lvert\cdot\rvert=\lVert\cdot\rVert_2$: on $\{\lVert x\rVert_1=1\}$ the minimum of $\lVert x\rVert_2$ is $1/\sqrt2$ (edge midpoints) and the maximum is $1$ (vertices). General chain in $\mathbb{R}^n$: $\lVert x\rVert_\infty \le \lVert x\rVert_2 \le \lVert x\rVert_1 \le n\lVert x\rVert_\infty$.

---

## 9. Why Infinite Dimension Differs: Compactness

Step 3 above is the only step that uses finite dimension, through "closed and bounded ⇒ every sequence has a convergent subsequence" (Bolzano–Weierstrass).

In infinite dimensions the unit sphere is **not** compact. In $\ell^p$ take $e_n$ (the sequence with $1$ in slot $n$, $0$ elsewhere):

- $\lVert e_n\rVert = 1$ for every $n$;
- $\lVert e_n - e_m\rVert = 2^{1/p}$ for all $n \ne m$.

Pairwise distances never shrink, so no subsequence converges. The minimum in step 3 need not be attained, and the infimum can be $0$ — which is exactly a failure of the lower bound.

---

## 10. Counterexample on $C[0,1]$

Take spike functions $f_n \in C[0,1]$ of height $1$ and width $2/n$:

$$\lVert f_n\rVert_\infty = 1, \qquad \lVert f_n\rVert_1 = 1/n \to 0 .$$

If some $c_1>0$ satisfied $c_1\lVert f\rVert_\infty \le \lVert f\rVert_1$ for all $f$, substituting $f_n$ would give $c_1 \le 1/n$ for every $n$, hence $c_1 \le 0$ — contradiction. So $\lVert\cdot\rVert_\infty$ and $\lVert\cdot\rVert_1$ are **not** equivalent on $C[0,1]$.

Note the asymmetry: the other half, $\lVert f\rVert_1 \le \lVert f\rVert_\infty$, does hold. Only one direction breaks.

---

## 11. How to Decide

1. **Finite dimension?** Then equivalent, no verification needed.
2. **To prove equivalence**: produce explicit $c_1,c_2$ and check they do not depend on $x$.
3. **To disprove equivalence**: normalize $\lVert x_n\rVert = 1$ and show $\lvert x_n\rvert \to 0$ or $\to \infty$. One counterexample sequence suffices — much easier than proving equivalence.
4. **Warning sign**: a norm weaker than the space's natural one (e.g. $\lVert\cdot\rVert_1$ on continuous functions). Also, $\ell^1,\ell^2,\ell^\infty$ are pairwise non-equivalent on infinite sequence spaces.

---

## 12. Key Takeaways

- Norm = length; it needs a vector space, and it induces a metric.
- The unit ball is the norm drawn as a picture.
- Equivalence means constants sandwich the two norms **uniformly in $x$**; then convergence, Cauchy sequences and topology all agree.
- Finite dimension ⇒ always equivalent. The proof rests on compactness of the unit sphere.
- Infinite dimension ⇒ generally not equivalent, because that compactness fails. Choosing a norm on a function space is choosing what convergence means.
