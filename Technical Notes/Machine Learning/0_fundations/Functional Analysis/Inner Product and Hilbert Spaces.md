# Inner Product and Hilbert Spaces

> Scope: what an inner product is (and why it is called a *product*), Cauchy–Schwarz, orthogonality, the parallelogram test for "does this norm come from an inner product", and the definition of a Hilbert space. Source: functional analysis lecture L5.
> Companion notes: [Normed Spaces](Normed%20Spaces.md), [Banach Spaces and Completeness](Banach%20Spaces%20and%20Completeness.md), [Induced Structures](Induced%20Structures.md), [Closed vs Complete](../../2_concept_clarification/Closed%20vs%20Complete.md), [The Projection Theorem](The%20Projection%20Theorem.md).

---

## 0. Symbols

| Symbol | Type | Meaning |
|--------|------|---------|
| $X$ | real vector space | the underlying space; scalars are real (§9 for the complex case) |
| $\langle x,y\rangle$ | $X\times X\to\mathbb{R}$ | inner product — output is a **number**, not a vector |
| $\lVert x\rVert$ | $X\to[0,\infty)$ | induced norm $\sqrt{\langle x,x\rangle}$ |
| $\theta$ | number in $[0,\pi]$ | angle, **defined** by $\cos\theta=\langle x,y\rangle/(\lVert x\rVert\lVert y\rVert)$ |
| $H$ | vector space | inner product space that is also complete (a Hilbert space) |
| $\lVert A\rVert_F$ | matrices $\to[0,\infty)$ | Frobenius norm $\sqrt{\operatorname{tr}(A^{\mathsf T}A)}$ |

---

## 1. Why It Is Called a "Product"

In algebra the test for calling an operation a **product** is **bilinearity** — distributes over addition in each argument separately. It is *not* "inputs and output have the same type". Compare:

| Operation | Input | Output | A product? |
|---|---|---|---|
| scalar multiplication | $\mathbb{R}\times V$ | $V$ | yes |
| matrix multiplication | $m\times n$, $n\times p$ | $m\times p$ | yes |
| outer product $xy^{\mathsf T}$ | $V\times V$ | matrix | yes |
| **inner product** | $X\times X$ | $\mathbb{R}$ | yes |

None of these is same-type-in-same-type-out. So the word "inner product" is not a bad translation of Grassmann's *inneres Produkt* — the opacity is inherited, and it comes from the algebraic sense of *product* being wider than the everyday one.

Two consequences worth holding on to:

- **Axiom ② below is the entire reason the word "product" appears.** Axioms ① and ③ are about something else.
- The output leaves $X$, so an inner product **cannot be iterated**: there is no $x^2$ for a vector. Every square you meet — $\lVert x\rVert^2$, $\lVert x+y\rVert^2$, $\int x(t)^2dt$ — is the square of a **real number**. This is why the whole subject writes $\lVert x+y\rVert^2$ and never $(x+y)^2$.

---

## 2. The Axioms

Let $X$ be a real vector space. A map $\langle\cdot,\cdot\rangle:X\times X\to\mathbb{R}$ is an **inner product** if for all $x,y,z\in X$ and $a,b\in\mathbb{R}$:

| # | Name | Statement |
|---|---|---|
| ① | symmetry | $\langle x,y\rangle=\langle y,x\rangle$ |
| ② | linearity in the first variable | $\langle ax+bz,\,y\rangle=a\langle x,y\rangle+b\langle z,y\rangle$ |
| ③ | positive definiteness | $\langle x,x\rangle\ge0$, with equality **iff** $x=0$ |

$(X,\langle\cdot,\cdot\rangle)$ is then an **inner product space**.

> **"Linearity in the first variable" does not contradict bilinearity.** Bilinearity is a *consequence*, not a missing axiom:
> $$\langle x,\,ay+bz\rangle=\langle ay+bz,\,x\rangle=a\langle y,x\rangle+b\langle z,x\rangle=a\langle x,y\rangle+b\langle x,z\rangle$$
> — the three equalities use ①, then ②, then ① twice. An axiom list states what cannot be derived, not everything that is true. Stating ② rather than "bilinear" also has a practical payoff: it survives verbatim into the complex case (§9), where *bilinear* is false.

Axiom ③ is why $X$ is required to be **real**: "$\ge0$" presupposes an order, and $\mathbb{C}$ carries no order compatible with its arithmetic.

---

## 3. Standard Examples

| Space | Elements | Inner product |
|---|---|---|
| $\mathbb{R}^n$ | vectors | $\displaystyle\sum_{i=1}^{n}x_iy_i$ |
| $\ell^2$ | sequences with $\sum x_i^2<\infty$ | $\displaystyle\sum_{i=1}^{\infty}x_iy_i$ |
| $L^2[a,b]$ | functions with $\int x(t)^2dt<\infty$ | $\displaystyle\int_a^b x(t)y(t)\,dt$ |
| $L^2(\Omega)$ | random variables with $\mathbb{E}[X^2]<\infty$ | $\mathbb{E}[XY]$ |

$\ell^2$ and $L^2$ are the same construction on different index sets: a sequence *is* a function on $\{1,2,\dots\}$; sum becomes integral.

**Why the exponent is 2 and not something else.** Pointwise $\lvert x(t)y(t)\rvert\le\tfrac12(x(t)^2+y(t)^2)$, so square-integrability of both factors is exactly what makes $\int xy$ finite. For $p\ne2$, $\int\lvert x\rvert^p<\infty$ does **not** control $\int\lvert xy\rvert$, and no inner product is available. $L^2$ is the only $L^p$ that pairs with itself — the same fact §7 rediscovers from the parallelogram law.

Caveat carried forward to L9: elements of $L^2$ are **equivalence classes** of functions modulo equality almost everywhere, and the integral is the Lebesgue integral. Both are forced — the first by axiom ③ (a function nonzero at one point has $\langle x,x\rangle=0$), the second by completeness. Neither is available before L7–L9, so at L5 the entry "$L^2$ is a Hilbert space" is quoted, not proved.

---

## 4. Induced Norm

$$\lVert x\rVert:=\sqrt{\langle x,x\rangle},\qquad d(x,y):=\lVert x-y\rVert$$

Both steps are *inductions* in the sense of [Induced Structures](Induced%20Structures.md): fixed construction, no extra choices. Information only decreases going down — inner product knows lengths **and** angles, the norm knows only lengths.

The direction is one-way: §7 gives the exact test for when a norm can be pulled back up.

---

## 5. Cauchy–Schwarz

$$\boxed{\;\lvert\langle x,y\rangle\rvert\le\lVert x\rVert\,\lVert y\rVert\;}$$

with equality **iff** $x,y$ are linearly dependent.

**Proof.** For every real $t$,

$$q(t)=\lVert x+ty\rVert^2=\lVert y\rVert^2t^2+2\langle x,y\rangle t+\lVert x\rVert^2\ \ge\ 0 .$$

An upward parabola that never crosses the axis has discriminant $\le0$: $4\langle x,y\rangle^2-4\lVert x\rVert^2\lVert y\rVert^2\le0$. $\square$

**Read the proof for what it consumes**: expansion uses ① and ②, non-negativity uses ③, and everything after that is ordinary quadratics **in $\mathbb{R}$**. Nothing about the nature of $x$ and $y$ is used. That is why one proof covers every instance:

| Instance | Statement |
|---|---|
| $\mathbb{R}^n$ | $\lvert x^{\mathsf T}y\rvert\le\lVert x\rVert_2\lVert y\rVert_2$; cosine similarity $\in[-1,1]$ |
| matrices, Frobenius inner product | $\lvert\operatorname{tr}(A^{\mathsf T}B)\rvert\le\lVert A\rVert_F\lVert B\rVert_F$ |
| $L^2(\Omega)$ | $\lvert\operatorname{Cov}(X,Y)\rvert\le\sigma_X\sigma_Y$, i.e. $\lvert\rho\rvert\le1$ |
| $L^2[a,b]$ | $\lvert\int fg\rvert\le\lVert f\rVert_2\lVert g\rVert_2$ (Hölder at $p=q=2$) |

These are not four similar theorems. They are one theorem, four substitutions.

> **Do not confuse Cauchy–Schwarz with submultiplicativity.**
>
> | | left-hand side | name | holds because |
> |---|---|---|---|
> | $\lvert\langle A,B\rangle_F\rvert\le\lVert A\rVert_F\lVert B\rVert_F$ | a **number** | Cauchy–Schwarz | the three axioms — never fails |
> | $\lVert AB\rVert\le\lVert A\rVert\lVert B\rVert$ | the norm of a **matrix** | submultiplicativity | an extra property of that particular norm |
>
> Submultiplicativity *can* fail: with $\lVert A\rVert_{\max}=\max_{ij}\lvert a_{ij}\rvert$ and $A=B$ the all-ones $2\times2$ matrix, $\lVert AB\rVert_{\max}=2>1=\lVert A\rVert_{\max}\lVert B\rVert_{\max}$.
> The two are related in one direction only: since $(AB)_{ij}=\langle\text{row}_i A,\ \text{col}_j B\rangle$, applying C–S entrywise and summing **proves** $\lVert AB\rVert_F\le\lVert A\rVert_F\lVert B\rVert_F$.

Two immediate uses: C–S is what makes the triangle inequality hold for the induced norm, and it is what licenses §6.

---

## 6. Angle and Orthogonality

$$\cos\theta:=\frac{\langle x,y\rangle}{\lVert x\rVert\,\lVert y\rVert},\qquad\qquad x\perp y:\iff\langle x,y\rangle=0$$

**The logical direction reverses between $\mathbb{R}^n$ and the abstract setting, and this is the point of the section.**

- In $\mathbb{R}^n$ angle is given by Euclidean geometry, and $\langle x,y\rangle=\lVert x\rVert\lVert y\rVert\cos\theta$ is a **theorem** — expanding $\lVert x-y\rVert^2=\lVert x\rVert^2-2\langle x,y\rangle+\lVert y\rVert^2$ and comparing with the law of cosines gives it in one line.
- In $L^2$ there is no prior notion of the angle between two functions. So the identity is **promoted to a definition** — and it is well posed only because Cauchy–Schwarz puts the ratio in $[-1,1]$, so $\arccos$ is defined.

So the honest slogan is not "the inner product gives us angles" but: **the angle is what is left of the inner product after the two lengths are divided out.**

**Pythagoras.** If $x\perp y$ then $\lVert x+y\rVert^2=\lVert x\rVert^2+2\langle x,y\rangle+\lVert y\rVert^2=\lVert x\rVert^2+\lVert y\rVert^2$. Orthogonality has no content beyond "inner product is zero"; two *functions* can be orthogonal in exactly this sense.

---

## 7. Which Norms Come from an Inner Product

$$\boxed{\;\lVert x+y\rVert^2+\lVert x-y\rVert^2=2\lVert x\rVert^2+2\lVert y\rVert^2\;}\qquad\text{(parallelogram law)}$$

- **Necessity**: expand both sides of the left-hand side; ① and ② give the identity.
- **Sufficiency (Jordan–von Neumann)**: if a norm satisfies it, then $\langle x,y\rangle:=\tfrac14(\lVert x+y\rVert^2-\lVert x-y\rVert^2)$ is an inner product inducing that norm.

So this is a **characterisation**, not merely a necessary condition — it marks out exactly where inner product spaces sit among normed spaces. Cauchy–Schwarz does not do this: every inner product space satisfies it, but satisfying it does not make a normed space an inner product space. The reason is structural: an **identity** has no slack and can be inverted; an **inequality** cannot pin down a class.

**Counterexample, and the template for using the test.** On $C[0,1]$ with $\lVert h\rVert_\infty=\max\lvert h(t)\rvert$ take $f\equiv1$, $g(t)=t$:

$$\lVert f\rVert_\infty=\lVert g\rVert_\infty=1,\quad \lVert f+g\rVert_\infty=2,\quad\lVert f-g\rVert_\infty=1$$
$$\text{LHS}=4+1=5,\qquad \text{RHS}=2+2=4 .$$

One concrete pair suffices to kill it. Hence $(C[0,1],\lVert\cdot\rVert_\infty)$ is Banach ([Banach Spaces and Completeness](Banach%20Spaces%20and%20Completeness.md) §5) but **not** Hilbert; likewise $\ell^p,L^p$ for $p\ne2$.

---

## 8. Hilbert Space

$$\text{Hilbert} = \text{inner product space} + \text{complete}$$

where complete is the [Banach Spaces and Completeness](Banach%20Spaces%20and%20Completeness.md) notion, under the norm induced in §4. Equivalently: a Banach space whose norm passes the §7 test.

Standard list: $\mathbb{R}^n$, $\ell^2$, $L^2[a,b]$, $L^2(\Omega)$.

**Why completeness is needed the moment inner products arrive.** The next theorem ([The Projection Theorem](The%20Projection%20Theorem.md)) constructs a best approximation by building a sequence and showing it is Cauchy. Only completeness converts that into an element. This is the same existence-ticket pattern as [Banach Spaces and Completeness](Banach%20Spaces%20and%20Completeness.md) §3 and [Contraction Mappings and Fixed Points](Contraction%20Mappings%20and%20Fixed%20Points.md) §4 step 3.

Nesting worth memorising:

$$\text{metric}\ \supset\ \text{normed}\ \supset\ \text{inner product}\ \supset\ \text{Hilbert},\qquad \text{Banach}=\text{normed}+\text{complete}$$

---

## 9. The Complex Case

Over $\mathbb{C}$ axiom ① becomes **conjugate symmetry** $\langle x,y\rangle=\overline{\langle y,x\rangle}$; ② and ③ are unchanged in form. Then the second variable is conjugate-linear, $\langle x,ay\rangle=\bar a\langle x,y\rangle$, so the map is **sesquilinear** ("one-and-a-half linear"), not bilinear.

**The conjugate is forced, not conventional.** If the form were bilinear over $\mathbb{C}$ then for $x\ne0$
$$\langle ix,ix\rangle=i^2\langle x,x\rangle=-\langle x,x\rangle<0,$$
contradicting ③. With sesquilinearity, $\langle ix,ix\rangle=i\bar i\langle x,x\rangle=\lvert i\rvert^2\langle x,x\rangle>0$.

Consequences: $\langle x,y\rangle\in\mathbb{C}$ but $\langle x,x\rangle\in\mathbb{R}_{\ge0}$ always; and **Cauchy–Schwarz, the parallelogram law and the projection theorem all survive unchanged**, because their proofs use only the axioms. Convention warning: mathematics texts take the *first* variable linear, Dirac notation the *second*; check which before reading.

Relevant from L6 onward, where Fourier expansion in $e^{int}$ needs complex scalars.

---

## 10. Correspondence with Machine Learning

- **Cosine similarity between embeddings is $\cos\theta$**, and $\lvert\cos\theta\rvert\le1$ is Cauchy–Schwarz — not a separate fact.
- **Correlation is cosine.** On centred variables in $L^2(\Omega)$: inner product = covariance, norm = standard deviation, $\cos\theta=\rho$, orthogonal = uncorrelated. $\lvert\rho\rvert\le1$ *is* C–S.
- **Gradient alignment** across tasks is $\langle g_1,g_2\rangle_F$ bounded by $\lVert g_1\rVert_F\lVert g_2\rVert_F$ — same inequality, matrix instantiation.
- Densities live in $L^1$, but **training objectives live in $L^2$**: both the diffusion denoising loss and the score-matching loss are squared $L^2$ distances, which is why [The Projection Theorem](The%20Projection%20Theorem.md) answers "what is the optimal predictor".

---

## 11. Key Takeaways

- "Product" means **bilinear**, not same-type-out. Axiom ② is the whole reason for the name; the output being a scalar is why $x^2$ is undefined for vectors and every square you see is a square of a real number.
- Linearity in the first variable **plus symmetry gives bilinearity** — the axiom list is minimal, not incomplete, and this phrasing survives into the complex case.
- **Cauchy–Schwarz**: $\lvert\langle x,y\rangle\rvert\le\lVert x\rVert\lVert y\rVert$, equality iff linearly dependent. Its proof touches only real numbers, so it holds for vectors, matrices, functions and random variables alike. It is **not** $\lVert AB\rVert\le\lVert A\rVert\lVert B\rVert$ — that is submultiplicativity, a different (and defeasible) statement.
- Angle is a **theorem** in $\mathbb{R}^n$ and a **definition** in the abstract setting; C–S is the licence for the definition.
- **Parallelogram law is the characterisation** of inner-product norms (identity, hence invertible); C–S is only necessary (inequality, hence not). Test it on one pair to disqualify a norm — $f\equiv1$, $g(t)=t$ under $\lVert\cdot\rVert_\infty$ gives $5\ne4$.
- Hilbert = inner product + complete. Completeness is needed immediately, because the next theorem constructs its answer as the limit of a Cauchy sequence.
