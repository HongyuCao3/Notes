# Dimension of a Vector Space

> Scope: what *finite-dimensional* means, how to check it, and why $C[0,1]$ is infinite-dimensional.
> This is a purely **algebraic** notion — no norm, no distance, no limits are involved.
> Companion notes: [Normed Spaces](Normed%20Spaces.md), [Metric Spaces](Metric%20Spaces.md), [Induced Structures](Induced%20Structures.md).
> Needed by: the "all norms are equivalent in finite dimension" theorem in [Normed Spaces](Normed%20Spaces.md) §8–§9.

---

## 0. Symbols

| Symbol | Type | Meaning |
|--------|------|---------|
| $V$ | real vector space | a set where $u+v$ and $\lambda v$ stay inside |
| $v_1,\dots,v_n$ | elements of $V$ | a finite list of candidate building blocks |
| $c_1,\dots,c_n$ | real numbers | coefficients of a combination |
| $\operatorname{span}\{v_1,\dots,v_n\}$ | finite list $\to$ subset of $V$ | everything reachable by combining the list |
| $\dim V$ | vector space $\to \mathbb{N}\cup\{\infty\}$ | length of the shortest spanning list |
| $C[0,1]$ | set of functions | all continuous $f:[0,1]\to\mathbb{R}$ |

---

## 1. Two Ingredients

**Linear combination.** Given $v_1,\dots,v_n \in V$ and reals $c_1,\dots,c_n$:

$$c_1v_1+c_2v_2+\cdots+c_nv_n .$$

Only **finitely many** terms are allowed. An infinite series $\sum_{k=1}^{\infty}c_kv_k$ needs a notion of convergence, which a bare vector space does not have. This restriction is what makes the definitions below work.

**Spanning.** $\{v_1,\dots,v_n\}$ *spans* $V$ if every $v\in V$ can be written as such a combination.

**Linear independence.** $\{v_1,\dots,v_n\}$ is *linearly independent* if

$$c_1v_1+\cdots+c_nv_n = 0 \quad\Longrightarrow\quad c_1=\cdots=c_n=0 .$$

Read it as: no vector in the list is redundant — none of them can be built from the others.

> Careful in function spaces: the $0$ on the right is the **zero function**, i.e. the value is $0$ at *every* point, not at one particular point.

---

## 2. Definition

> $V$ is **finite-dimensional** iff there exists a finite list $v_1,\dots,v_n \in V$ that spans $V$.
> The smallest such $n$ is the **dimension** $\dim V$. A spanning list of that minimal length is a **basis**.
> If no finite list spans $V$, then $V$ is **infinite-dimensional**.

Two conditions hide in that sentence:

1. Each element is a **finite** combination.
2. The **same** list works for every element of $V$ — you may not pick a different list per element.

---

## 3. The Test You Actually Use

Directly exhibiting a spanning list proves finite dimension. To prove the opposite, use this equivalent form:

> $V$ is finite-dimensional $\iff$ there is an $N$ such that **any** $N+1$ vectors of $V$ are linearly dependent.

Taking the contrapositive gives the recipe:

> **To prove $V$ is infinite-dimensional:** for **every** $n$, produce $n$ linearly independent elements of $V$.

You never have to describe a basis — you only have to keep finding independent directions.

---

## 4. Worked Case: $C[0,1]$

**Construction A — monomials.** Fix any $n$ and take $1, x, x^2, \dots, x^{n-1}$. Suppose

$$c_0 + c_1x + \cdots + c_{n-1}x^{n-1} = 0 \quad\text{for every } x\in[0,1].$$

A nonzero polynomial of degree $\le n-1$ has at most $n-1$ roots, but this one vanishes at infinitely many points. So it is the zero polynomial and all $c_k = 0$. The $n$ functions are independent; since $n$ was arbitrary, $C[0,1]$ is infinite-dimensional.

**Construction B — disjoint bumps.** Cut $[0,1]$ into $n$ pieces and let $\varphi_k$ be a continuous triangular bump supported on the $k$-th piece and $0$ elsewhere. If $\sum_k c_k\varphi_k = 0$, evaluate at the peak $t_k$ of piece $k$: every other term is $0$ there, so $c_k\varphi_k(t_k)=0$, hence $c_k=0$. Repeat for each $k$.

Construction B is the more telling one: the height on each small piece can be tuned **independently**, and the pieces can be made arbitrarily many. That is what "infinitely many independent directions" means concretely.

---

## 5. Three Traps

1. **Infinitely many elements $\neq$ infinite dimension.** $\mathbb{R}$ contains infinitely many numbers but $\dim\mathbb{R}=1$: every element is a multiple of $1$. Dimension counts independent directions, not elements.
2. **Dimension does not depend on the norm.** $C[0,1]$ is infinite-dimensional whether you equip it with $\lVert\cdot\rVert_\infty$, $\lVert\cdot\rVert_1$, or no norm at all. Dimension is fixed before any norm is chosen.
3. **Infinite-dimensional spaces contain finite-dimensional subspaces.** Polynomials of degree $\le d$ form a $(d+1)$-dimensional subspace of $C[0,1]$. Being a subspace of an infinite-dimensional space says nothing.

---

## 6. Why This Matters in This Course

| | finite-dimensional | infinite-dimensional |
|---|---|---|
| Norms | all norms equivalent | norms may disagree |
| Closed unit ball | compact | not compact |
| Completeness | same under every norm | can depend on the norm |
| Example | $\mathbb{R}^n$ | $C[0,1]$, $\ell^p$, $L^p$ |

This single distinction is the reason $(C[0,1],\lVert\cdot\rVert_\infty)$ is complete while $(C[0,1],\lVert\cdot\rVert_1)$ is not — see [Normed Spaces](Normed%20Spaces.md) §9–§10. In $\mathbb{R}^n$ that situation cannot arise.

---

## 7. Aside: Two Meanings of "Basis"

- **Hamel basis** (algebraic, the one used above): finite combinations only, no convergence involved. Every vector space has one, but for $C[0,1]$ it is uncountable and cannot be written down. It is nevertheless the right notion for deciding finite vs infinite dimension, precisely because it ignores the norm.
- **Schauder basis** (analytic): allows $f=\sum_{k=1}^{\infty}c_ke_k$ with convergence measured by a norm. $C[0,1]$ has one (the Faber–Schauder system). This is the kind of basis meant by "expanding a function in a series".

The two are different objects; only the Hamel version appears in the definition of dimension.

---

## 8. Key Takeaways

- Finite-dimensional = one finite list spans everything, using **finite** combinations.
- To prove infinite-dimensional: for every $n$, exhibit $n$ independent elements. No basis needed.
- $C[0,1]$ qualifies — monomials, or disjoint bumps.
- Dimension is algebraic: independent of any norm, and it is what decides whether norm equivalence, compactness of the unit ball, and norm-independent completeness hold.
