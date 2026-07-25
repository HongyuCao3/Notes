# Jacobian Determinant as Local Volume Scaling: A Rigorous View

> Companion note to *Understanding Measures, Support, and Diffusion*.
> Goal: show that the intuition "the Jacobian is the stretching account of the land" is not a metaphor but literally the proof structure of the **change of variables theorem**.

---

## 0. Notation and Symbols

All symbols used in this note, with types ("eats what, returns what") and plain-language meaning:

| Symbol | Type | Meaning |
|--------|------|---------|
| $\mathbb{R}^n$ | space | $n$-dimensional Euclidean space; data live here |
| $\mathrm{Leb}$ (or $\mathrm{Leb}^n$) | set $\to$ number | **Lebesgue measure**: the rigorous "standard volume" on $\mathbb{R}^n$ — length ($n{=}1$), area ($n{=}2$), volume ($n{=}3$), and beyond. $\mathrm{Leb}(E)$ = the $n$-dim volume of set $E$. This is the "land area" in the sand analogy, and the baseline $dx$ against which all densities are defined |
| $\mu$ | set $\to$ number | a measure: $\mu(A)$ = amount of mass sitting in region $A$ |
| $p, q$ | point $\to$ number | densities of the source / transported measure w.r.t. $\mathrm{Leb}$: local "sand thickness" |
| $T$ | point $\to$ point | the transport map moving mass; $T^{-1}$ its inverse |
| $T_\sharp \mu$ | measure | pushforward of $\mu$ by $T$: $(T_\sharp\mu)(B) = \mu(T^{-1}(B))$ |
| $J_T(x) = \frac{\partial T}{\partial x}$ | point $\to$ matrix | Jacobian matrix: best linear approximation of $T$ at $x$ |
| $\det$ | matrix $\to$ number | determinant; $\lvert\det\rvert$ = its absolute value = volume scaling factor of the linear map |
| $C^1$ | property of $T$ | continuously differentiable ($J_T$ exists and is continuous) |
| diffeomorphism | property of $T$ | bijective, $C^1$, with $C^1$ inverse — "stretching without tearing or gluing" |
| $o(\lVert x - x_0\rVert)$ | error term | remainder shrinking faster than $\lVert x - x_0\rVert$: negligible at first order |
| Borel set | kind of set | any set built from open sets by countable operations — "every set you will ever integrate over in practice" |
| a.e. | qualifier | "almost everywhere": true except on a set of $\mathrm{Leb}$-measure zero |
| $\nu \ll \mathrm{Leb}$ | relation | absolute continuity: $\nu$ puts no mass on $\mathrm{Leb}$-null sets $\Leftrightarrow$ $\nu$ has a density (Radon–Nikodym) |
| $\mathrm{tr}$ | matrix $\to$ number | trace = sum of diagonal entries; infinitesimal counterpart of $\log\det$ (§6) |
| $\nabla v$, $\nabla \cdot v$ | field $\to$ matrix / number | Jacobian of a vector field $v$; its divergence $\nabla\cdot v = \mathrm{tr}(\nabla v)$ = local expansion rate of the flow |

---

## 1. The Claim to Be Made Rigorous

For a smooth invertible map $T: \mathbb{R}^n \to \mathbb{R}^n$ pushing a density $p$ forward to $q$:

$$q(y) = p(T^{-1}(y)) \left| \det \frac{\partial T^{-1}}{\partial y} \right|$$

**Intuition:** mass is conserved while land is stretched, so *density × volume element is invariant*:

$$q(y)\,|dy| = p(x)\,|dx|, \quad y = T(x)$$

The whole note is one question: why is $|\det J|$ exactly the "land stretching factor"?

---

## 2. Step 1 — Linear Maps: $|\det A|$ *Is* a Volume, Exactly

**Theorem.** For an invertible linear map $A$ and any measurable set $E \subseteq \mathbb{R}^n$:

$$\mathrm{Leb}(A(E)) = |\det A| \cdot \mathrm{Leb}(E)$$

Here $\mathrm{Leb}(E)$ is the Lebesgue measure of $E$ — its $n$-dimensional volume (see §0).

**Proof idea (SVD decomposition).** Every matrix admits a **singular value decomposition** $A = U \Sigma V^\top$, where $U, V$ are orthogonal matrices (rotations/reflections, i.e. rigid motions) and $\Sigma = \mathrm{diag}(\sigma_1, \dots, \sigma_n)$ is diagonal with **singular values** $\sigma_i \geq 0$ (the stretching factors along $n$ orthogonal axes). Then:
- $U, V^\top$ are rigid motions → they **preserve** Lebesgue measure (isometries: they move sets without deforming them).
- $\Sigma$ stretches axis $i$ by $\sigma_i$ → a box's volume is multiplied by $\prod_i \sigma_i$.
- Hence volume scales by $\prod_i \sigma_i = |\det \Sigma| = |\det A|$ (determinants multiply, and orthogonal matrices have $|\det| = 1$). $\blacksquare$

Equivalently: $|\det A|$ = volume of the parallelepiped $A([0,1]^n)$, the image of the unit cube.

**No approximation here** — for linear maps, "determinant = volume scaling" is an identity, not an intuition.

---

## 3. Step 2 — Nonlinear Maps: Locally Affine + Riemann Sum

Let $T$ be a $C^1$ diffeomorphism on an open set $U$. Near any $x_0$:

$$T(x) = T(x_0) + J_T(x_0)(x - x_0) + o(\|x - x_0\|)$$

**Proof skeleton of the change of variables theorem:**
1. Partition $U$ into small cubes $\{Q_i\}$ with centers $x_i$.
2. On each cube, $T(Q_i) \approx T(x_i) + J_T(x_i)(Q_i - x_i)$: a translated parallelepiped.
3. By Step 1: $\mathrm{Leb}(T(Q_i)) \approx |\det J_T(x_i)| \cdot \mathrm{Leb}(Q_i)$, with error controlled by the modulus of continuity of $J_T$ (i.e. how much $J_T$ can vary within one small cube; since $T \in C^1$, this variation vanishes uniformly on compact sets as the cubes shrink).
4. Sum over cubes and let the mesh $\to 0$; the Riemann sums converge to:

$$\int_{T(U)} f(y)\,dy = \int_U f(T(x))\,|\det J_T(x)|\,dx$$

So the theorem's proof **is** the sand picture: chop the land into tiny plots, each plot is stretched affinely, tally the stretching account, integrate.

*(Full rigor: Rudin, Real and Complex Analysis, Thm 7.26; or Folland, Real Analysis, Thm 2.47.)*

---

## 4. Step 3 — Mass Conservation Yields the Density Formula

Let $\mu$ have density $p$, and $q$ be the density of $T_\sharp \mu$. For every Borel set $B$:

$$\int_B q(y)\,dy = (T_\sharp \mu)(B) = \mu(T^{-1}(B)) = \int_{T^{-1}(B)} p(x)\,dx$$

Apply Step 3's change of variables ($y = T(x)$, $dy = |\det J_T(x)|\,dx$) to the right side:

$$\int_B q(y)\,dy = \int_B p(T^{-1}(y)) \left|\det J_{T^{-1}}(y)\right| dy$$

Since $B$ is arbitrary, the integrands agree a.e.:

$$\boxed{\,q(y) = p(T^{-1}(y))\,\bigl|\det J_{T^{-1}}(y)\bigr|\,}$$

Pointwise form ("density × volume element invariant"):

$$q(T(x))\,|\det J_T(x)| = p(x)$$

**1D sanity check** ($T$ monotone increasing): let $P(x) = \int_{-\infty}^x p$ and $Q(y) = \int_{-\infty}^y q$ be the cumulative distribution functions (CDFs) of the source and transported mass. "Mass below $y$ after transport" = "mass below $T^{-1}(y)$ before transport" gives $Q(y) = P(T^{-1}(y))$; differentiating both sides in $y$ (chain rule) → $q(y) = p(T^{-1}(y))\,|dT^{-1}/dy|$. Fully elementary and rigorous.

**Micro-example** $T(x) = 2x$: land stretched ×2, so the pile height halves: $q(y) = p(y/2) \cdot \tfrac{1}{2}$.

---

## 5. Where the Intuition Needs Care (and Its Rigorous Repairs)

| Situation | What breaks | Rigorous repair |
|-----------|-------------|-----------------|
| $T$ not injective (e.g. $T(x) = x^2$) | Several plots of land pile onto the same spot | Sum over preimage branches: $q(y) = \sum_{x \in T^{-1}(y)} \frac{p(x)}{\lvert\det J_T(x)\rvert}$ (each branch delivers its own mass; example: $T(x){=}x^2$, $y{>}0$ gives $q(y) = \frac{p(\sqrt{y}) + p(-\sqrt{y})}{2\sqrt{y}}$) |
| $\det J_T = 0$ somewhere ("critical points") | Land crushed to zero volume; density blows up | Exclude critical points; **Sard's theorem** guarantees their images (the "critical values") form a $\mathrm{Leb}$-null set, so the formula still holds a.e. |
| $T: \mathbb{R}^d \to \mathbb{R}^D$, $d < D$ (decoder / generator) | Sand squeezed onto a thin $d$-dim sheet → pushforward is **singular**: it lives on a $\mathrm{Leb}^D$-null set, so no density w.r.t. $\mathrm{Leb}^D$ exists | **Area formula** (geometric measure theory): here $J \in \mathbb{R}^{D \times d}$ is rectangular, so $\det J$ is undefined; the correct $d$-dim volume scaling is the **Gram determinant** $\sqrt{\det(J^\top J)}$ ($J^\top J$ is $d {\times} d$: the metric the map induces on the sheet). A density then exists w.r.t. the $d$-dim **Hausdorff (surface) measure** — "area measured along the sheet itself" — instead of $\mathrm{Leb}^D$ |
| $T$ merely measurable, not $C^1$ | No pointwise Jacobian | The **Radon–Nikodym derivative** $\frac{d(T_\sharp\mu)}{d\mathrm{Leb}}$ (the abstract "density of one measure w.r.t. another", defined whenever $T_\sharp\mu \ll \mathrm{Leb}$) still makes sense — the Jacobian formula is its smooth special case |

The $d < D$ row is exactly the **manifold assumption** scenario: a generator's pushforward lives on a low-dimensional support inside pixel space — which is why "support can change" is the distinctive power of diffusion/pushforward in the unified table of the companion note.

---

## 6. Infinitesimal Version: From $\det$ to $\mathrm{trace}$ (Bridge to Flows & Diffusion)

Setup: a **flow** $\dot{x} = v(x, t)$ means every particle moves with velocity field $v$ (point $\to$ velocity vector); the **flow map** $T_t$ sends each starting position $x$ to the particle's position at time $t$, so $\{T_t\}$ is a whole family of transport maps indexed by time. **Jacobi's formula** (derivative of a determinant along a matrix path) gives:

$$\frac{d}{dt} \log \bigl|\det J_{T_t}(x)\bigr| = \mathrm{tr}\bigl(\nabla v(T_t(x), t)\bigr) = \nabla \cdot v$$

Intuition: over an instant $dt$, the map is $x \mapsto x + v\,dt$, so $J \approx I + (\nabla v)\,dt$ and
$\log \det(I + \varepsilon M) \approx \varepsilon\, \mathrm{tr}(M)$ — **det is the finite-time stretching account; trace (divergence) is the stretching rate**.

Combined with mass conservation this is the **continuity / Liouville equation**:

$$\frac{d}{dt} \log p(x(t), t) = -\nabla \cdot v(x(t), t)$$

Consequences:
- **Normalizing flows**: log-likelihood = base log-density − $\sum \log|\det J|$ of each layer.
- **Continuous normalizing flows / Neural ODE**: instantaneous change of variables $= -\mathrm{tr}(\partial f / \partial x)$ (Chen et al., 2018).
- **Diffusion models**: the probability-flow ODE of a score SDE computes exact likelihoods via this same trace formula (Song et al., 2021) — the reverse diffusion is a learnable pushforward whose stretching account is tracked in continuous time.

---

## 7. Summary

| Level | Statement | Rigor status |
|-------|-----------|--------------|
| Linear | $\mathrm{Leb}(A(E)) = \lvert\det A\rvert\,\mathrm{Leb}(E)$ | Exact identity (SVD / elementary matrices) |
| Nonlinear, $C^1$ diffeo | $\int f\,dy = \int f \circ T\,\lvert\det J_T\rvert\,dx$ | Change of variables theorem (locally affine + Riemann sums) |
| Densities | $q(y) = p(T^{-1}(y))\lvert\det J_{T^{-1}}\rvert$ | Mass conservation + the above |
| Dimension-changing | $\sqrt{\det(J^\top J)}$ w.r.t. surface measure | Area formula (geometric measure theory) |
| Infinitesimal | $\tfrac{d}{dt}\log\lvert\det J\rvert = \nabla \cdot v$ | Jacobi's formula → continuity equation |

> **Key takeaway:** "Jacobian = local volume scaling" is provable at every level of generality one needs in ML.
> The sand-stretching picture is the proof: linearize locally, use the exact linear identity, integrate the error away.
> When dimensions collapse ($d < D$), replace $\lvert\det J\rvert$ by $\sqrt{\det(J^\top J)}$ and Lebesgue by surface measure — the account book survives even when the land becomes a thin sheet.

---

## References

1. Rudin, W. *Real and Complex Analysis*, Thm 7.26 (change of variables).
2. Folland, G. *Real Analysis*, Thm 2.47.
3. Evans, L. C., & Gariepy, R. F. *Measure Theory and Fine Properties of Functions* (area & coarea formulas).
4. Chen, R. T. Q., et al. (2018). *Neural Ordinary Differential Equations*. NeurIPS.
5. Papamakarios, G., et al. (2021). *Normalizing Flows for Probabilistic Modeling and Inference*. JMLR.
6. Song, Y., et al. (2021). *Score-Based Generative Modeling through Stochastic Differential Equations*. ICLR.
