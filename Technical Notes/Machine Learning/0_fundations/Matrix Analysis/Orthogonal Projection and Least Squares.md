# Orthogonal Projection and Least Squares

> Scope: least-squares problem, normal equations, projection matrix $P$ and $I-P$, invertibility of $A^{\mathsf T}A$, orthonormal-basis form $P=QQ^{\mathsf T}$, QR. Source: matrix analysis lecture M2 (slides: `E:\Matrix Analysis Learning`).
> Companion notes: [Four Fundamental Subspaces and Rank](Four%20Fundamental%20Subspaces%20and%20Rank.md) (M1 — the four subspaces used throughout), [Matrix Analysis for Machine Learning](Matrix%20Analysis%20for%20Machine%20Learning.md) (index).
> Style: formulas and conclusions only; geometry, the toy walkthrough and the step-by-step derivations live in the M2 slides. What is written here is deliberately what the slides *state without proof* plus what later lectures will cite.

---

## 0. Symbols

| Symbol | Type | Meaning |
|--------|------|---------|
| $A$ | $m\times n$, **full column rank** unless stated | coefficient matrix; general formulas assume $r=n\le m$ |
| $b$ | $\mathbb{R}^m$ | target vector, generally $b\notin C(A)$ |
| $\hat x$ | $\mathbb{R}^n$ | least-squares solution |
| $p$ | $\mathbb{R}^m$ | $p=A\hat x$, projection of $b$ onto $C(A)$ |
| $e$ | $\mathbb{R}^m$ | $e:=b-p$, residual |
| $P$ | $m\times m$ | orthogonal projector onto $C(A)$ |
| $Q$ | $m\times n$ | $Q^{\mathsf T}Q=I_n$ (orthonormal columns) |
| $R$ | $n\times n$ | $R:=Q^{\mathsf T}A$, upper triangular; $A=QR$ |

Notation discipline used in this series: `:=` introduces a definition, `⇔` connects propositions. Note $R$ here is the QR factor, **unrelated to** the RREF $R$ of the M1 note.

---

## 1. The Problem

$Ax=b$ has a solution iff $b\in C(A)$ (M1). When it does not, replace "reach $b$" by "get closest to $b$":

$$\hat x \in \arg\min_{x\in\mathbb{R}^n}\ \|b-Ax\|_2 .$$

The minimised object is a sum of squared residual components — hence *least squares*. Everything below characterises the minimiser.

---

## 2. Orthogonality Condition and the Normal Equations

**Theorem.** For $p\in C(A)$: $p$ minimises $\|b-p'\|$ over $p'\in C(A)$ $\iff$ $b-p \perp C(A)$.

($\Leftarrow$ is §3; $\Rightarrow$ follows since a nonzero component of $b-p$ inside $C(A)$ could be subtracted to decrease the norm.)

Writing the condition out:

$$e\perp C(A) \iff a_j^{\mathsf T}e=0\ \ (j=1,\dots,n) \iff A^{\mathsf T}e=0 .$$

Substituting $e=b-A\hat x$:

$$\boxed{\ A^{\mathsf T}\!A\,\hat x = A^{\mathsf T}b\ }\qquad\text{(normal equations)}$$

Shapes: $A^{\mathsf T}\!A$ is $n\times n$, $A^{\mathsf T}b$ is $n$ — as many equations as unknowns.

- Checking orthogonality against a **basis** suffices, because the inner product is bilinear.
- $n=1$ is the whole structure in miniature: $a^{\mathsf T}(b-\hat x a)=0 \Rightarrow \hat x = \dfrac{a^{\mathsf T}b}{a^{\mathsf T}a}$, $\ p=\left[\dfrac{aa^{\mathsf T}}{a^{\mathsf T}a}\right]b$. Note $a^{\mathsf T}a$ is a scalar, $aa^{\mathsf T}$ is a rank-1 $m\times m$ matrix.

---

## 3. Why Orthogonality Is Optimality

For **any** $x\in\mathbb{R}^n$, split $b-Ax=(b-p)+(p-Ax)$ with $b-p=e\perp C(A)$ and $p-Ax\in C(A)$. Pythagoras:

$$\|b-Ax\|^2=\|e\|^2+\|p-Ax\|^2\ \ge\ \|e\|^2,$$

with equality iff $Ax=p$. Hence the orthogonality condition of §2 characterises the minimiser, and $\min_x\|b-Ax\|^2=\|e\|^2$.

**Uniqueness caveat.** $\arg\min$ is a *set*. The projection $p$ is always unique; $\hat x$ is unique iff $A$ has full column rank (§4). Rank-deficient case: §7.

---

## 4. $A^{\mathsf T}A$ (Gram Matrix)

**Theorem.** $N(A^{\mathsf T}\!A)=N(A)$.

Proof: $A^{\mathsf T}\!Ax=0 \Rightarrow x^{\mathsf T}A^{\mathsf T}\!Ax=\|Ax\|^2=0 \Rightarrow Ax=0$; the reverse inclusion is immediate. $\square$

**Corollary (equivalences).**
$$A \text{ has independent columns} \iff N(A)=\{0\} \iff A^{\mathsf T}\!A \text{ invertible}.$$
The first equivalence and "square matrix with trivial null space is invertible" are M1 facts; only the middle step is new here.

**Other properties** (used later):

- $A^{\mathsf T}\!A$ is **symmetric**: $(A^{\mathsf T}\!A)^{\mathsf T}=A^{\mathsf T}\!A$.
- $A^{\mathsf T}\!A$ is **positive semidefinite**: $x^{\mathsf T}A^{\mathsf T}\!Ax=\|Ax\|^2\ge 0$; positive definite iff full column rank. → entry point for M6 (PSD matrices) and for covariance/kernel/Hessian examples.
- Full column rank forces $n\le m$ (overdetermined) — the ordinary regression regime, more data points than parameters.

---

## 5. Projection Matrix

Eliminating $\hat x=(A^{\mathsf T}\!A)^{-1}A^{\mathsf T}b$ from $p=A\hat x$:

$$P:=A(A^{\mathsf T}\!A)^{-1}A^{\mathsf T},\qquad p=Pb,\quad e=(I-P)b .$$

Shape chain $(m\times n)(n\times n)(n\times m)=m\times m$: $n$ cancels, $P$ depends only on the output side.

**Properties.**

- $P^2=P$ (idempotent), $P^{\mathsf T}=P$ (symmetric; uses that the inverse of a symmetric matrix is symmetric).
- **Converse (characterisation).** If $P^2=P$ and $P^{\mathsf T}=P$, then $P$ is the orthogonal projector onto $C(P)$. So idempotence + symmetry is not merely necessary but a complete description. *(Stated without proof in the slides.)*
- $I-P$ is the orthogonal projector onto $C(A)^{\perp}=N(A^{\mathsf T})$ — the M1 complement pair. Thus $\mathbb{R}^m=C(A)\oplus N(A^{\mathsf T})$ is realised by $b=Pb+(I-P)b$.
- Extremes: $b\in C(A)\Rightarrow Pb=b$; $b\perp C(A)\Rightarrow Pb=0$. Eigenvalues of $P$ are $1$ ($r$ times) and $0$ ($m-r$ times); $\operatorname{tr}P=\operatorname{rank}P=r$.
- **$P$ depends only on the subspace $C(A)$, not on the basis chosen for it.** *(Stated without proof in the slides; it is what makes §6 legitimate.)*

Practical note: $P$ is $m\times m$ and is essentially never formed explicitly; it is a description, not an algorithm.

---

## 6. Orthonormal Basis and QR

Gram–Schmidt on the columns of $A$: $q_1:=a_1/\|a_1\|$, and for $k\ge 2$

$$w_k:=a_k-\sum_{i<k}(q_i^{\mathsf T}a_k)\,q_i,\qquad q_k:=w_k/\|w_k\| .$$

Full column rank $\Rightarrow \|w_k\|>0$ at every step, so the divisions are legitimate. Set $Q:=[\,q_1\ \cdots\ q_n\,]$, so $Q^{\mathsf T}Q=I_n$ and $C(Q)=C(A)$.

Since $P$ depends only on the subspace (§5),

$$P=Q(Q^{\mathsf T}Q)^{-1}Q^{\mathsf T}=QQ^{\mathsf T}=\sum_{i=1}^{n}q_iq_i^{\mathsf T},\qquad p=\sum_{i=1}^{n}(q_i^{\mathsf T}b)\,q_i .$$

Read: a subspace projection is $n$ independent one-dimensional projections summed — the $n=1$ case of §2 applied along each $q_i$.

**QR and the numerical argument.** With $R:=Q^{\mathsf T}A$ (upper triangular) one has $A=QR$, and the normal equations collapse to

$$R\hat x=Q^{\mathsf T}b,$$

solved by back substitution ($R$ invertible iff full column rank). This is preferred numerically because forming $A^{\mathsf T}\!A$ squares the conditioning:

$$\kappa_2(A^{\mathsf T}\!A)=\kappa_2(A)^2 .$$

Quantified in M11; $\kappa_2(A)=\sigma_1/\sigma_n$ after M8.

---

## 7. Rank-Deficient Case

If $\operatorname{rank}A=r<n$:

- $A^{\mathsf T}\!A$ is singular, the formula for $P$ fails as written, and $\arg\min$ is an affine set: $\hat x+N(A)$.
- The projection $p$ and residual $e$ are **still unique** — they depend on $C(A)$, not on the parametrisation.
- Practical fix used in the slides: replace $A$ by any $B$ whose columns are a basis of $C(A)$ (e.g. the pivot columns). Then $p,e$ are unchanged, but $\hat x$ changes dimension and meaning — it is now coordinates in a different basis.
- Canonical fix: the **minimum-norm** least-squares solution $\hat x=A^{+}b$ via the Moore–Penrose pseudoinverse → M12; $P=UU^{\mathsf T}$ for any orthonormal basis $U$ of $C(A)$ via SVD → M8.

---

## 8. Worked Example (the M1 toy matrix)

$A$ is $3\times 4$ with $r=2$, so use its pivot columns $B:=[\,a_1\ a_3\,]=\begin{pmatrix}1&0\\2&1\\3&1\end{pmatrix}$, $\ C(B)=C(A)$. Target $b'=(0,0,1)\notin C(A)$; $N(A^{\mathsf T})=\operatorname{span}\{y\}$, $y=(-1,-1,1)$.

| Route | Computation | Result |
|---|---|---|
| normal equations | $B^{\mathsf T}\!B=\begin{pmatrix}14&5\\5&2\end{pmatrix}$, $\det=3$, $B^{\mathsf T}b'=(3,1)$ | $\hat x=(\tfrac13,-\tfrac13)$, $p=\tfrac13(a_1-a_3)$ |
| orthogonal complement | $e=\dfrac{y\cdot b'}{\|y\|^2}y=\tfrac13(-1,-1,1)$ | $p=b'-e$ |
| QR | $q_1=\tfrac{(1,2,3)}{\sqrt{14}}$, $q_2=\tfrac{(-5,4,-1)}{\sqrt{42}}$ | $p=\tfrac{3}{14}(1,2,3)-\tfrac{1}{42}(-5,4,-1)$ |

All three give $p=\left(\tfrac13,\tfrac13,\tfrac23\right)$, $e=\left(-\tfrac13,-\tfrac13,\tfrac13\right)=y/3$.

Checks: $e\cdot a_1=e\cdot a_3=0$; $\|p\|^2+\|e\|^2=\tfrac23+\tfrac13=1=\|b'\|^2$ (§3). Also $\det(B^{\mathsf T}\!B)=3=\|y\|^2$ — not a coincidence: $a_1\times a_3=(-1,-1,1)=y$, and $\det(B^{\mathsf T}\!B)$ is the squared area of the parallelogram spanned by the two columns.

---

## 9. Interfaces

**Regression.** Design matrix $X$ (columns = features), target $y$: $\hat\beta$ solves $X^{\mathsf T}\!X\hat\beta=X^{\mathsf T}y$; the fitted vector $\hat y=X\hat\beta$ is the projection of $y$ onto $C(X)$ — the part explained by the features — and the residual is orthogonal to every feature column. With an intercept column, $\|y-\bar y\mathbf 1\|^2=\|\hat y-\bar y\mathbf 1\|^2+\|e\|^2$, and $R^2$ is the ratio of the first two — a ratio of squared lengths, i.e. §3 read statistically.

**Variants** (not covered in the M2 slides, one line each):

- *Weighted least squares*: $\min\|W^{1/2}(b-Ax)\|$ with $W\succ 0$ gives $A^{\mathsf T}WA\,\hat x=A^{\mathsf T}Wb$ — the same theorem in the inner product $\langle u,v\rangle_W=u^{\mathsf T}Wv$; "orthogonal" now means $W$-orthogonal.
- *Ridge / Tikhonov*: $\min\|b-Ax\|^2+\lambda\|x\|^2$ gives $\hat x=(A^{\mathsf T}\!A+\lambda I)^{-1}A^{\mathsf T}b$ — forces invertibility even when $A$ is rank-deficient, at the price that $A\hat x$ is no longer the exact projection (it shrinks along the poorly determined directions). Quantified once singular values are available (M8, M11).

**Deep learning.** A final linear head fitted by squared loss is exactly this problem; and "how much of a representation is explained by a concept subspace" is $\|Pv\|/\|v\|$ for $P$ the projector onto that subspace.

---

## 10. Key Takeaways

- One condition, three readings: residual $\perp$ column space (geometry) $\iff$ normal equations (algebra) $\iff$ minimum sum of squares (optimisation). §2–§3.
- $A^{\mathsf T}\!A$ invertible $\iff$ $A$ has independent columns; it is always symmetric PSD, which is why it reappears in M6.
- $P$ and $I-P$ split $\mathbb{R}^m$ along the M1 complement pair; idempotent + symmetric is a complete characterisation of an orthogonal projector.
- The projector belongs to the **subspace**, not to the matrix: any orthonormal basis gives $P=QQ^{\mathsf T}$, and any basis of $C(A)$ gives the same $p$.
- Rank never affects $p$, only the uniqueness of $\hat x$.
- Numerically prefer QR: $\kappa_2(A^{\mathsf T}\!A)=\kappa_2(A)^2$.

## Open threads

- Pseudoinverse and the minimum-norm solution → M12; SVD form $P=UU^{\mathsf T}$ → M8.
- Conditioning made quantitative → M11.
- PSD matrices, Cholesky, covariance/kernel/Hessian → M6.
- Ridge geometry (shrinkage per singular direction) is only stateable after M8; revisit there or in a Stage-4 topic.
