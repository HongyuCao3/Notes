# Induced Structures: What "Induced" Means in Mathematics

> Terminology note. Trigger: the phrase "a norm **induces** a metric" in L2 of the functional analysis series ([[Functional Analysis for ML]]).
> Goal: turn a piece of mathematical jargon into a precise, checkable notion — and show that "A induces B" is a *load-bearing* statement, not filler.

---

## 0. Notation and Symbols

| Symbol | Type | Meaning |
|--------|------|---------|
| $X, Y$ | sets / vector spaces | underlying sets; elements may be numbers, vectors, functions, or measures |
| $d$ | $X \times X \to [0,\infty)$ | a metric: eats two elements, returns a distance |
| $\lVert \cdot \rVert$ | $X \to [0,\infty)$ | a norm: eats one element, returns its length |
| $\langle \cdot, \cdot \rangle$ | $X \times X \to \mathbb{R}$ | an inner product |
| $\tau$ | family of subsets of $X$ | a topology: the declared collection of open sets |
| $B_r(x)$ | set | open ball $\{y : d(x,y) < r\}$ |
| $T$ | $X \to Y$ | a map (linear operator, transport map, or generator network) |
| $\mu$ | measure | $\mu(A)$ = mass assigned to region $A$ |
| $T_\sharp \mu$ | measure | pushforward: $(T_\sharp\mu)(B) = \mu(T^{-1}(B))$ |
| $\mathcal{F}$ | $\sigma$-algebra | the collection of measurable sets |
| $\lVert T \rVert_{\mathrm{op}}$ | number | operator norm $\sup\{\lVert Tx\rVert_Y : \lVert x \rVert_X \le 1\}$ |
| $c_1, c_2$ | numbers | positive constants independent of the element $x$ |
| $\Rightarrow$ / $\Leftrightarrow$ | logic | implies / if and only if |

---

## 1. The Definition of the Word

**Usage.** "Structure $A$ **induces** structure $B$" means:

> there is a fixed construction that takes $A$ as its *only* input and outputs $B$.

Three properties are being asserted, all of them checkable:

1. **No extra choices.** The construction consumes $A$ and nothing else — no basis, no coordinates, no parameter, no arbitrary selection. (This is the substantive part. Synonym in the literature: the construction is **canonical**.)
2. **Compatibility.** The structures agree where they overlap: statements about $B$ can be re-expressed in terms of $A$.
3. **One-directional.** $A$ determines $B$. The converse fails in general: not every $B$ arises from some $A$.

**Contrast with "generated".** *Generated* means "closed up from a small seed by allowed operations" — small to large, same category (generated subspace, generated $\sigma$-algebra, generated subgroup). *Induced* means "transported to a different kind of structure by a canonical recipe" — one category to another.

---

## 2. The Canonical Example

**Norm induces metric.** Given a norm on a vector space $X$, define

$$d(x,y) := \lVert x - y \rVert .$$

- No extra input was needed → induced.
- The three metric axioms follow from the three norm axioms:
	- $d(x,y) = 0 \Leftrightarrow \lVert x-y\rVert = 0 \Leftrightarrow x = y$ (positivity).
	- $d(y,x) = \lVert y - x\rVert = \lvert -1\rvert \lVert x-y \rVert = d(x,y)$ (homogeneity with $\lambda = -1$ gives symmetry).
	- $d(x,y) = \lVert (x-z) + (z-y) \rVert \le d(x,z) + d(z,y)$ (triangle inequality).
- Consequence: **every normed space is a metric space**, so the entire vocabulary of $(X,d)$ — convergence, Cauchy sequences, completeness, open sets — applies verbatim. A Banach space is *defined* as a normed space complete **in its induced metric**.

**The converse fails, and the failure is characterizable.** A metric $d$ on a vector space comes from a norm **iff** it is

- translation-invariant: $d(x+a,\, y+a) = d(x,y)$, and
- absolutely homogeneous: $d(\lambda x, \lambda y) = \lvert\lambda\rvert\, d(x,y)$.

Then $\lVert x \rVert := d(x,0)$ is a norm inducing $d$. The discrete metric $d(x,y) = 1$ for $x \neq y$ violates homogeneity ($d(2x, 0) = 1 \neq 2\,d(x,0)$), hence comes from no norm.

---

## 3. Catalogue

| Input $A$ | Induced output $B$ | Construction |
|-----------|--------------------|--------------|
| norm $\lVert\cdot\rVert$ | metric | $d(x,y) = \lVert x-y\rVert$ |
| inner product $\langle\cdot,\cdot\rangle$ | norm | $\lVert x \rVert = \sqrt{\langle x,x\rangle}$ |
| metric $d$ | topology $\tau$ | open sets = unions of balls $B_r(x)$ |
| metric $d$ | convergence, Cauchy, completeness | $x_n \to x :\Leftrightarrow d(x_n,x) \to 0$, etc. |
| metric on $X$, subset $S \subseteq X$ | metric on $S$ | restriction $d\vert_{S \times S}$ (the *subspace* / induced metric) |
| norms on $X$ and $Y$ | operator norm on linear maps $X \to Y$ | $\lVert T\rVert_{\mathrm{op}} = \sup_{\lVert x\rVert \le 1} \lVert Tx \rVert$ |
| map $T$, measure $\mu$ | pushforward measure | $(T_\sharp\mu)(B) = \mu(T^{-1}(B))$ |
| map $T$, $\sigma$-algebra $\mathcal{F}_Y$ | $\sigma$-algebra on $X$ | $\{T^{-1}(B) : B \in \mathcal{F}_Y\}$ |
| norm on $X$, closed subspace $M$ | norm on the quotient $X/M$ | $\lVert [x] \rVert = \inf_{m \in M} \lVert x - m\rVert$ |
| embedding of a submanifold into $\mathbb{R}^D$ | Riemannian metric on the submanifold | pull back the ambient inner product: $G = J^\top J$ (see [[Jacobian Determinant as Local Volume Scaling A Rigorous View]]) |

Two observations about the catalogue:

- The chain **inner product $\to$ norm $\to$ metric $\to$ topology** is the backbone of the first half of the course. Each arrow is one-directional, and each has its own counterexample (§4).
- Some entries take *two* inputs (operator norm, pushforward, quotient norm). That is still "induced": what matters is that no input beyond the listed structures is required.

---

## 4. The Converse Failures (Where the Content Is)

Each strict inclusion below is exactly one induced-construction arrow that cannot be reversed. The counterexample is the thing worth memorizing.

| Claim | Counterexample | Criterion for when the converse *does* hold |
|-------|----------------|---------------------------------------------|
| Not every metric comes from a norm | discrete metric on $\mathbb{R}$ | translation-invariant **and** absolutely homogeneous (§2) |
| Not every norm comes from an inner product | $\lVert x \rVert_1$ on $\mathbb{R}^2$ | **parallelogram law** $\lVert x+y\rVert^2 + \lVert x-y\rVert^2 = 2(\lVert x\rVert^2 + \lVert y\rVert^2)$ — Jordan–von Neumann theorem; check $x = e_1, y = e_2$ to see $\lVert\cdot\rVert_1$ fail |
| Not every topology comes from a metric | the topology $\{\emptyset, X\}$ on any $X$ with $\ge 2$ elements | metrizability criteria (Urysohn, Nagata–Smirnov); for topological *vector* spaces, Birkhoff–Kakutani |
| Not every measure is a pushforward with a density | $T: \mathbb{R}^d \to \mathbb{R}^D$, $d < D$: $T_\sharp\mu$ is singular, no Lebesgue density exists | $T_\sharp\mu \ll \mathrm{Leb}$ (Radon–Nikodym); smooth case: $\lvert\det J_T\rvert \neq 0$ |

Reading the table as a workflow: whenever a lecture says "$A$ induces $B$", immediately ask *which $B$ are not induced* — the answer is where the concept has teeth.

---

## 5. What the Word Buys You

**(a) Transfer of theorems, for free.** If $B$ is induced by $A$, then $B$ carries **no information beyond $A$**. So every question about $B$ can be pushed back to $A$:

- "Is this normed space complete?" is a question about the induced metric, answered with L1's Cauchy-sequence machinery. No new theory needed.
- Continuity of a linear operator (a topological notion) becomes boundedness $\lVert T\rVert_{\mathrm{op}} < \infty$ (a normed notion), because the topology is induced by the norm.

**(b) A precise meaning for "same".** Two different $A$'s can induce the *same* $B$ — this is how equivalence is usually defined:

- Two norms on $X$ are **equivalent** $\Leftrightarrow$ $c_1\lVert x\rVert \le \lvert x \rvert \le c_2 \lVert x \rVert$ for all $x$ $\Leftrightarrow$ they induce the same topology $\Leftrightarrow$ they induce the same convergent sequences and the same Cauchy sequences.
- On a finite-dimensional space all norms are equivalent, so "converges in $\mathbb{R}^n$" needs no norm specified. In infinite dimensions this collapses: on $C[0,1]$, the spike functions $f_n$ (height $1$, width $2/n$) satisfy $\lVert f_n\rVert_\infty = 1$ but $\lVert f_n \rVert_1 \to 0$, so $\lVert\cdot\rVert_\infty$ and $\lVert\cdot\rVert_1$ induce different topologies. **Choosing a norm on a function space is choosing what convergence means.**

**(c) A warning about "well-defined".** Induced constructions on quotients require a proof that the recipe does not depend on the representative chosen. "Well-defined" is the standard phrase for having discharged that obligation — e.g. the quotient norm $\lVert [x]\rVert = \inf_{m}\lVert x - m\rVert$ needs $M$ closed, otherwise the "norm" is only a seminorm ($\lVert [x]\rVert = 0$ for some $[x] \neq 0$).

---

## 6. Where This Shows Up in Generative Modeling

- **A generator induces a distribution.** $G_\theta$ plus the latent law $\mu$ induces $G_{\theta\sharp}\mu$ — the model distribution. Training does not manipulate the distribution directly; it manipulates $\theta$ and inspects the induced object. All the singularity phenomena (support on a low-dimensional set, no density, KL undefined) are properties of an induced measure.
- **Weight norms induce Lipschitz control.** The operator norm $\lVert W \rVert_{\mathrm{op}}$ (induced by the vector norms) bounds each layer's Lipschitz constant; spectral normalization and WGAN's Lipschitz constraint act on the induced quantity, not on the weights' entries individually.
- **A loss induces a topology on function space.** Which functions count as "close to the target" is decided by the norm the loss encodes. Statements like "the model converged" are meaningless until that induced topology is fixed — and in infinite dimensions different losses genuinely disagree.
- **Optimal transport induces a metric on distributions.** $W_p$ is built from a ground cost on the sample space; the geometry of the space of distributions is induced by the geometry of the underlying space. Later lectures (Wasserstein gradient flows) work entirely in that induced geometry.

---

## 7. Summary

| Question | Answer |
|----------|--------|
| What does "induced" assert? | A fixed construction produces $B$ from $A$ alone — no extra choices |
| Synonym | canonical (emphasis on "the only natural choice") |
| Not a synonym | generated (small $\to$ large, same category) |
| Practical consequence 1 | $B$ carries no new information; theorems about $B$ reduce to $A$ |
| Practical consequence 2 | The converse fails; the counterexample is the real content |
| Diagnostic question to ask | "Which $B$ are *not* induced by any $A$?" |

> **Key takeaway:** "induced" is a claim about *dependency*, not about notation.
> Reading "$A$ induces $B$" as "$B$ is fully determined by $A$, and the reverse direction has counterexamples" converts a throwaway word into two usable facts every time it appears.

---

## References

1. Rudin, W. *Functional Analysis*, ch. 1 (topologies induced by seminorms; metrizability of topological vector spaces).
2. Jordan, P., & von Neumann, J. (1935). *On inner products in linear metric spaces*. Annals of Mathematics — parallelogram law characterization.
3. Kreyszig, E. *Introductory Functional Analysis with Applications*, §2.2–2.4 (norm-induced metric, equivalent norms), §2.7 (operator norm).
4. Munkres, J. *Topology*, §20 (metric topology), §13 (subspace topology).
5. Villani, C. *Optimal Transport: Old and New*, ch. 1 (pushforward), ch. 6 (Wasserstein distances).
6. Miyato, T., et al. (2018). *Spectral Normalization for Generative Adversarial Networks*. ICLR.
