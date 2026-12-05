# The Probability Simplex

> Scope: the geometry of "all probability distributions over $K$ fixed outcomes" — definition, why its dimension is $K-1$, what its boundary means, how models parametrise it, and which metric to put on it.
> Companion notes: [lagrange multiplier](lagrange%20multiplier.md), [Gaussian as Maximum-Entropy Distribution](Gaussian%20as%20Maximum-Entropy%20Distribution.md), [Understanding Measures, Support, and Diffusion A Unified Perspective](../Understanding%20Measures,%20Support,%20and%20Diffusion%20A%20Unified%20Perspective.md), [Metric vs Norm](../2_concept_clarification/Metric%20vs%20Norm.md), [The Projection Theorem](Functional%20Analysis/The%20Projection%20Theorem.md).
> Infinite-dimensional version ($\mathcal{P}(X)$ for continuous $X$, optimal transport, Wasserstein): parked for L14–L19 of [Functional Analysis for Machine Learning](Functional%20Analysis/Functional%20Analysis%20for%20Machine%20Learning.md).

---

## 0. Symbols

| Symbol | Type | Meaning |
|--------|------|---------|
| $K$ | positive integer | number of possible outcomes / classes |
| $p=(p_1,\dots,p_K)$ | vector in $\mathbb{R}^K$ | a candidate distribution; $p_i$ is the probability of outcome $i$ |
| $\Delta^{K-1}$ | subset of $\mathbb{R}^K$ | the probability simplex |
| $e_i$ | vector in $\mathbb{R}^K$ | $i$-th standard basis vector, i.e. "outcome $i$ with certainty" |
| $\mathbf{1}$ | vector in $\mathbb{R}^K$ | all-ones vector |
| $z$ | vector in $\mathbb{R}^K$ | logits, the unconstrained parameters a network actually outputs |
| $\operatorname{supp}(p)$ | subset of $\{1,\dots,K\}$ | the outcomes with $p_i>0$ |

---

## 1. Why the Object Exists

A classifier's output is not a free vector. It must have non-negative entries, and those entries must sum to one. So every valid answer lives inside one particular set in $\mathbb{R}^K$, and invalid answers live outside it.

Naming that set turns a list of constraints into a shape. Once it is a shape, questions that were awkward become geometric: *is the model's answer near a corner or near the middle?* *does gradient descent leave the set?* *is the straight line between two answers still a valid answer?*

---

## 2. Definition

The simplex is exactly the two constraints written as a set:

$$\Delta^{K-1} \ :=\ \Big\{\, p \in \mathbb{R}^K \ :\ p_i \ge 0 \ \ \forall i, \quad \sum_{i=1}^{K} p_i = 1 \,\Big\}$$

- $p_i \ge 0$: probabilities cannot be negative — this carves out the non-negative orthant.
- $\sum_i p_i = 1$: total mass is one — this is a single hyperplane, with normal vector $\mathbf 1$.
- $\Delta^{K-1}$: the intersection of the two, i.e. the orthant sliced by that hyperplane.

**Why the superscript is $K-1$.** The vector has $K$ numbers, but one equation ties them together, so only $K-1$ of them are free: fix $p_1,\dots,p_{K-1}$ and the last is forced, $p_K = 1-\sum_{i<K}p_i$. The simplex is a $(K-1)$-dimensional object sitting inside a $K$-dimensional space.

Small cases make this concrete:

| $K$ | shape | lives in |
|---|---|---|
| $2$ | a line segment from $(1,0)$ to $(0,1)$ | $\mathbb{R}^2$ |
| $3$ | a filled triangle with corners $e_1,e_2,e_3$ | $\mathbb{R}^3$ |
| $4$ | a solid tetrahedron | $\mathbb{R}^4$ |

---

## 3. Basic Geometry

- **It is the convex hull of the vertices.** Every $p$ can be written as $p=\sum_i p_i e_i$, which is literally "a weighted average of the certain answers". The weights *are* the probabilities.
- **It is convex.** If $p,q \in \Delta^{K-1}$ then $\lambda p + (1-\lambda)q \in \Delta^{K-1}$ for $\lambda\in[0,1]$: both constraints survive averaging. This is why mixing two models' predictions (ensembling) needs no repair step.
- **It is compact** — closed and bounded in $\mathbb{R}^K$. So a continuous objective over distributions always attains its optimum; existence is free, as in step 3 of the norm-equivalence proof in [Normed Spaces](Functional%20Analysis/Normed%20Spaces.md).
- **Centre.** The barycenter is the uniform distribution $u=(1/K,\dots,1/K)$, the point of maximum entropy. Corners are the minimum-entropy points. Entropy is, geometrically, a "how far from the corners" score.
- **Faces = support.** Setting $p_i=0$ drops you onto a face, which is itself a smaller simplex over the remaining outcomes. So $\operatorname{supp}(p)$ tells you exactly which face of the boundary $p$ sits on.
- **Relative interior.** $\operatorname{ri}\Delta^{K-1}=\{p: p_i>0 \ \forall i\}$ — strictly positive everywhere. "Interior" needs the qualifier *relative* because the set has empty interior in $\mathbb{R}^K$ (it is a flat slab of one dimension too few); the interior is taken within the hyperplane.

---

## 4. The Boundary Is Where Things Break

Many quantities used daily are finite on the inside and singular on the edge:

- $\log p_i \to -\infty$ as $p_i \to 0$, so cross-entropy blows up when the model puts zero mass on the true class.
- $D_{\mathrm{KL}}(q \,\|\, p) = \infty$ whenever $\operatorname{supp}(q) \not\subseteq \operatorname{supp}(p)$ — a mismatch of faces, not of numbers. This is the discrete echo of the support discussion in [Understanding Measures, Support, and Diffusion A Unified Perspective](../Understanding%20Measures,%20Support,%20and%20Diffusion%20A%20Unified%20Perspective.md).
- A distribution on the boundary has a *smaller* effective outcome set; no amount of reweighting can bring an outcome back once its mass is exactly zero. Re-expanding support requires an operation that adds noise, not one that rescales.

Practical consequence: methods deliberately keep iterates off the boundary — label smoothing, entropy bonuses in RL, Dirichlet priors with $\alpha>0$, and $\varepsilon$-clipping all push toward the barycenter.

---

## 5. How Models Actually Parametrise It

Optimising directly over $p$ would need the constraints enforced at every step. The standard trick is to optimise over an unconstrained $z$ and map it in.

Intuition: exponentiating forces positivity, and dividing by the total forces the sum to one. That is the whole of softmax:

$$p_i \ = \ \mathrm{softmax}(z)_i \ = \ \frac{e^{z_i}}{\sum_{j=1}^{K} e^{z_j}}$$

- $z_i$: the unconstrained logit for outcome $i$, any real number.
- $e^{z_i}$: an unnormalised positive score.
- the denominator: the normalising constant that lands the result on the hyperplane.

Three facts worth holding onto:

1. **Shift invariance.** $\mathrm{softmax}(z+c\mathbf 1)=\mathrm{softmax}(z)$, so $K$ logits carry only $K-1$ degrees of freedom — matching the dimension of the simplex, not the ambient space.
2. **The image is the open interior.** Softmax output is never exactly $0$ or $1$, so the model can approach a vertex but never reach it. A "confident" model is one with large logit gaps, not one that arrived at the corner.
3. **The alternative is projection.** When you must work with $p$ directly (e.g. sparse attention, portfolio weights), take a gradient step in $\mathbb{R}^K$ and then apply the Euclidean projection onto $\Delta^{K-1}$ — a sort-and-threshold procedure, $\Pi(y)_i = \max(y_i-\tau,0)$ with $\tau$ chosen so the entries sum to one. This is the projection theorem applied to a convex set instead of a subspace ([The Projection Theorem](Functional%20Analysis/The%20Projection%20Theorem.md)); sparsemax is exactly this map.

The constraint $\sum_i p_i = 1$ is also the canonical setting for [lagrange multiplier](lagrange%20multiplier.md): in the entropy-maximisation derivations, the multiplier attached to the normalisation constraint is what produces the $e^{\cdot}$ / partition-function form — the same mechanism as in [Gaussian as Maximum-Entropy Distribution](Gaussian%20as%20Maximum-Entropy%20Distribution.md).

---

## 6. Which Distance to Use on It

The simplex inherits the Euclidean metric from $\mathbb{R}^K$, but inherited is not the same as appropriate. Compare $(0.50,0.50)$ vs $(0.51,0.49)$ against $(0.01,0.99)$ vs $(0.02,0.98)$: the Euclidean gap is $0.01\sqrt2$ in both cases, yet the second pair differs by a factor of two in the rare outcome. Statistically the pairs are not equally close.

Three common answers, each with a different character:

- **KL divergence** $D_{\mathrm{KL}}(p\|q)=\sum_i p_i\log\frac{p_i}{q_i}$ — not symmetric, not a metric, infinite across faces; it is a *divergence*, which is why the vocabulary of [Metric vs Norm](../2_concept_clarification/Metric%20vs%20Norm.md) does not apply to it directly.
- **Hellinger / Fisher–Rao** — the map $p \mapsto 2\sqrt{p}$ (entrywise) sends the simplex onto the positive part of a sphere of radius $2$, and the natural statistical geometry becomes ordinary spherical geometry. Bounded, symmetric, and a genuine metric.
- **Wasserstein** — requires a ground distance *between outcomes*. Categories with no meaningful order (cat, dog, truck) do not have one; ordinal categories (star ratings, tokens with an embedding) do. This is the entry point to the optimal-transport material later in the course.

Choosing a distance here is the same kind of modelling decision as choosing a norm on a function space.

---

## 7. Where It Shows Up

| Setting | The point on the simplex |
|---|---|
| Classification | the softmax output; the one-hot label is a vertex |
| Attention | each row of the attention matrix (weights $\ge0$, sum to $1$) |
| RL | a stochastic policy $\pi(\cdot\mid s)$ over a discrete action set |
| Mixture models / MoE | the mixing weights over components or experts |
| Topic models | the Dirichlet is precisely a distribution *over* the simplex |
| Calibration | reliability asks whether the predicted point matches the empirical frequency |
| Discrete diffusion / flow matching | the trajectory is a path *inside* the simplex, from uniform toward a vertex |

The last row is the reason this note is worth writing down now: continuous diffusion moves points in $\mathbb{R}^d$, while its discrete counterpart moves points inside $\Delta^{K-1}$, and the boundary behaviour of §4 is what makes that harder rather than easier.

---

## 8. Relation to $\mathcal{P}(X)$

For a finite outcome set $X=\{1,\dots,K\}$, "the set of all probability measures on $X$" *is* $\Delta^{K-1}$ — a compact convex polytope with finitely many vertices. For continuous $X$, the same set $\mathcal{P}(X)$ is still convex, but infinite-dimensional; compactness is no longer automatic (cf. [Normed Spaces](Functional%20Analysis/Normed%20Spaces.md) §9), the vertices become Dirac measures, and "sum to one" becomes "integrates to one". Most intuitions from the finite case survive; the compactness-based ones do not.

---

## 9. Key Takeaways

- The probability simplex is the set of valid distributions over $K$ outcomes: non-negative entries summing to one, hence a compact convex set of dimension $K-1$ inside $\mathbb{R}^K$.
- Its geometry encodes statistics: vertices are certainty, the barycenter is maximum entropy, and faces correspond to which outcomes have zero probability.
- The boundary is a singular place — $\log$, KL and support mismatch all break there — so training methods systematically keep iterates in the relative interior.
- Softmax is the standard chart onto that interior, and its shift invariance is the $K-1$ dimension showing up in the parametrisation.
- Euclidean distance is inherited but rarely the right statistical notion; KL, Hellinger/Fisher–Rao and Wasserstein each encode a different idea of "close".
