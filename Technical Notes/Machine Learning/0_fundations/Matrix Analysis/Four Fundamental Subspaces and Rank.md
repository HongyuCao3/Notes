# Four Fundamental Subspaces and Rank

> Scope: column / null / row / left-null spaces, rank, rank–nullity, orthogonal complements, solvability of $Ax=b$. Source: matrix analysis lecture M1 (slides: `E:\Matrix Analysis Learning`).
> Companion notes: [Matrix Analysis for Machine Learning](Matrix%20Analysis%20for%20Machine%20Learning.md) (index), [Dimension of a Vector Space](../Functional%20Analysis/Dimension%20of%20a%20Vector%20Space.md) (span, independence, dimension), [Orthogonal Projection and Least Squares](Orthogonal%20Projection%20and%20Least%20Squares.md) (M2 — what to do when $Ax=b$ has no solution).
> Style: formulas and conclusions only; intuition and worked pictures live in the M1 slides.

---

## 0. Symbols

| Symbol | Type | Meaning |
|--------|------|---------|
| $A$ | $m\times n$ real matrix | the linear map $x \mapsto Ax$, $\mathbb{R}^n \to \mathbb{R}^m$ |
| $a_j$ | vector in $\mathbb{R}^m$ | $j$-th column of $A$ |
| $x$ | vector in $\mathbb{R}^n$ | input |
| $b$ | vector in $\mathbb{R}^m$ | output / right-hand side |
| $R$ | $m\times n$ matrix | reduced row echelon form (RREF) of $A$ |
| $r$ | integer | rank of $A$ |
| $C(\cdot)$ | subspace | column space of a matrix |
| $N(\cdot)$ | subspace | null space of a matrix |
| $S^{\perp}$ | subspace | orthogonal complement of $S$ within its ambient space |

---

## 1. Two Readings of $Ax$

$$(Ax)_i = (\text{row}_i)\cdot x \qquad\text{(row reading)}$$
$$Ax = \sum_{j=1}^{n} x_j\, a_j \qquad\text{(column reading)}$$

- Same computation, two readings.
- Column reading → fastest route to all four subspace definitions (§2).
- Row reading → orthogonality falls out for free (§4).
- Main working skill of M1: switch readings at will.

---

## 2. The Four Subspaces — Definitions

| Space | Definition | Lives in | Dimension |
|---|---|---|---|
| column space | $C(A) = \{Ax : x\in\mathbb{R}^n\} = \operatorname{span}\{a_1,\dots,a_n\}$ | $\mathbb{R}^m$ | $r$ |
| null space | $N(A) = \{x : Ax = 0\}$ | $\mathbb{R}^n$ | $n-r$ |
| row space | $C(A^{\mathsf T}) = \operatorname{span}\{\text{rows of } A\}$ | $\mathbb{R}^n$ | $r$ |
| left null space | $N(A^{\mathsf T}) = \{y : y^{\mathsf T}A = 0\}$ | $\mathbb{R}^m$ | $m-r$ |

- Each is a subspace: closed under addition and scaling, immediate from linearity of $A$.
- Pairing by ambient space: $C(A^{\mathsf T}), N(A) \subset \mathbb{R}^n$; $\ C(A), N(A^{\mathsf T}) \subset \mathbb{R}^m$.
- Orthogonality statements only make sense **within one** ambient space.

---

## 3. Rank

**Definition.** $r := \dim C(A)$.

**Theorem (row rank = column rank).** $\dim C(A^{\mathsf T}) = \dim C(A) = r = $ number of pivots of $R$.

Proof skeleton:

1. Row operations are invertible row combinations ⇒ they preserve the row space and the solution set of $Ax=0$.
2. Pivot columns of $R$ are distinct standard basis vectors ⇒ independent; row operations are invertible ⇒ independence of a column set transfers between $A$ and $R$ ⇒ pivot columns *of $A$* form a basis of $C(A)$.
3. Nonzero rows of $R$ form a basis of the row space.
4. Both counts = number of pivots. $\square$

**Basis recipes** (all read off $R$):

- $C(A)$: pivot columns **of $A$** (not of $R$).
- $C(A^{\mathsf T})$: nonzero rows of $R$.
- $N(A)$: one special solution per free variable.
- $N(A^{\mathsf T})$: solve $A^{\mathsf T}y = 0$ (same algorithm, applied to $A^{\mathsf T}$).

**Rank–nullity.**

- $\dim N(A) = n - r$ (one free variable per non-pivot column).
- Dually: $\dim N(A^{\mathsf T}) = m - r$.

**Parametrization $(m, n, r)$.**

- Constraint: $0 \le r \le \min(m,n)$; every such triple is realized by some matrix.
- The triple determines all four dimensions: $(r,\ n-r,\ r,\ m-r)$ — only one degree of freedom beyond shape.
- Rank fixes the **sizes** of the four subspaces, not the subspaces themselves: equal shape + equal rank ⇏ equal subspaces (orientations differ).
- Equivalent characterizations of $r$: number of pivots = $\dim C(A)$ = $\dim C(A^{\mathsf T})$ = dimension of the image of $x\mapsto Ax$.

---

## 4. Orthogonality

**Definition.** Subspaces $S, T$ of the same space are orthogonal iff $v\cdot w = 0$ for **all** $v\in S$, $w\in T$.

- All-pairs condition, but by bilinearity of the dot product: checking all basis-pair combinations suffices.

**Theorem (two orthogonal complements).**
$$N(A) = C(A^{\mathsf T})^{\perp} \ \text{ in } \mathbb{R}^n, \qquad N(A^{\mathsf T}) = C(A)^{\perp} \ \text{ in } \mathbb{R}^m.$$

- Proof: $Av=0 \iff$ every row of $A$ ⊥ $v$ $\iff v \perp \operatorname{span}\{\text{rows}\}$; apply to $A^{\mathsf T}$ for the second identity. $\square$

**Orthogonal vs. orthogonal complement** (strictly stronger):

- Orthogonality alone does not fill the space — e.g. $x$-axis ⊥ $y$-axis in $\mathbb{R}^3$, span only a plane.
- Orthogonal $S,T$ ⇒ $S\cap T=\{0\}$ (a self-orthogonal vector is $0$) ⇒ $\dim S + \dim T \le \dim(\text{ambient})$.
- Dimensions summing to the ambient dimension (here $r+(n-r)=n$, $r+(m-r)=m$) upgrades orthogonal → complement, and the space splits:
$$\mathbb{R}^n = C(A^{\mathsf T}) \oplus N(A), \qquad \mathbb{R}^m = C(A) \oplus N(A^{\mathsf T}).$$
- Consequence: every $x\in\mathbb{R}^n$ has a **unique** decomposition $x = x_{\text{row}} + x_{\text{null}}$, with $x_{\text{row}}\perp x_{\text{null}}$ (engine of projection & least squares — M2).

**Corollary (restricted bijection).**

- $A$ restricted to $C(A^{\mathsf T})$ is a bijection onto $C(A)$.
- Proof: $x_1\ne x_2$ in row space with $Ax_1=Ax_2$ ⇒ $x_1-x_2 \in C(A^{\mathsf T})\cap N(A) = \{0\}$, contradiction.

---

## 5. Solvability of $Ax=b$

$$Ax=b \ \text{ solvable} \iff b\in C(A) \iff b \perp N(A^{\mathsf T}) \iff y^{\mathsf T}b=0 \ \ \forall y \in N(A^{\mathsf T}).$$

- Checking a basis of $N(A^{\mathsf T})$ suffices: exactly $m-r$ scalar conditions.
- Each basis vector $y$ encodes one linear dependence among the rows of $A$; solvability = "$b$ satisfies the same dependences".
- This is the finite-dimensional Fredholm alternative.

---

## 6. Worked Example (the M1 toy matrix)

$$A=\begin{pmatrix}1&2&0&2\\2&4&1&5\\3&6&1&7\end{pmatrix} \xrightarrow{\ \text{row ops}\ } R=\begin{pmatrix}1&2&0&2\\0&0&1&1\\0&0&0&0\end{pmatrix}, \qquad r=2,\ \ m=3,\ n=4.$$

- Pivot columns: 1, 3; free variables: $x_2, x_4$.
- Column dependences: $a_2 = 2a_1$, $\ a_4 = 2a_1+a_3$; row dependence: $\text{row}_3=\text{row}_1+\text{row}_2$.

| Space | Basis | Dim |
|---|---|---|
| $C(A)$ | $(1,2,3),\ (0,1,1)$ | 2 |
| $N(A)$ | $v_1=(-2,1,0,0),\ v_2=(-2,0,-1,1)$ | 2 |
| $C(A^{\mathsf T})$ | $(1,2,0,2),\ (0,0,1,1)$ | 2 |
| $N(A^{\mathsf T})$ | $y=(-1,-1,1)$ | 1 |

Checks:

- Dimensions: $2+2=4=n$ ✓, $\ 2+1=3=m$ ✓.
- Orthogonality: $\text{row}_1\cdot v_1 = 0$, $\ \text{row}_2\cdot v_2 = -4+0-1+5 = 0$, $\ y\cdot a_1 = y\cdot a_3 = 0$.
- Solvability: $b=(5,12,17)$: $y\cdot b=0$ ⇒ solvable, $b = 5a_1+2a_3$;  $b'=(0,0,1)$: $y\cdot b'=1\ne 0$ ⇒ no solution.
- Geometry: $C(A^{\mathsf T}) \perp N(A)$ is a genuine 2-plane ⊥ 2-plane in $\mathbb{R}^4$ — impossible in $\mathbb{R}^3$, since orthogonal subspaces obey $\dim S+\dim T\le 3$.

---

## 7. Notation Interfaces (LA vs. statistics vs. DL)

Both conventions obey the classical rule "early alphabet = known, late alphabet = unknown"; they differ in *which quantity is treated as the variable*. Read roles, not letters:

| Role | LA $Ax=b$ | Regression $X\beta = y$ | DL forward $y=Wx+b$ | Optimization $\min_x f(x)$ |
|---|---|---|---|---|
| given data | $A,\ b$ | $X,\ y$ | $x$ (and trained $W, b$) | $f$ |
| unknown / learned | $x$ | $\beta$ | — (training: $W, b$) | $x$ = parameters |

Cautions:

- The two $b$'s differ in kind: RHS target (given by the task) vs. learned bias (a parameter).
- $y=Wx+b$ is affine, not linear; augmentation $\begin{pmatrix}W & b\end{pmatrix}\begin{pmatrix}x \\ 1\end{pmatrix}$ restores a pure matrix product.
- Frameworks may transpose the product: PyTorch `nn.Linear` computes $xW^{\mathsf T}+b$ (batch-first, row vectors).
- Training a linear layer = solving a linear system with the unknown rotated from the solution slot into the coefficient slot (least squares, M2).

---

## 8. Key Takeaways

- One matrix, four subspaces, one number: $(m,n,r)$ fixes all four dimensions $r,\ n-r,\ r,\ m-r$; rank fixes sizes, never orientations.
- The two orthogonality theorems are the definition read twice ($Av=0$ row-wise; $y^{\mathsf T}A=0$ column-wise), not extra structure; with the dimension count they upgrade to orthogonal *complements* and direct-sum decompositions.
- Solvability is an orthogonality test against $N(A^{\mathsf T})$ — $m-r$ scalar conditions.
- $A$ is a bijection between row space and column space; the null space is what it forgets.
- Exact rank is a binary ledger (a direction counts or it doesn't). SVD (M8–M9) refines it into a weighted ledger via singular values; "numerically low rank" then replaces "rank" in noisy/ML settings.

## Open threads

- $x = x_{\text{row}}+x_{\text{null}}$ decomposition → projection matrices and least squares: [Orthogonal Projection and Least Squares](Orthogonal%20Projection%20and%20Least%20Squares.md) (M2).
- Bases above are not orthonormal; SVD (M8) provides orthonormal bases for all four subspaces simultaneously.
