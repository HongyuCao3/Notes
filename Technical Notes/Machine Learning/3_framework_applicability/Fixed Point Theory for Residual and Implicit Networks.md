# Fixed Point Theory for Residual and Implicit Networks

---

## What This File Answers

When is the Banach fixed point theorem the **right tool** for a deep-learning iteration, and when does it only look like one? This is a framework-applicability question; the theorem itself, its proof skeleton and its failure modes live in [Contraction Mappings and Fixed Points](../0_fundations/Functional%20Analysis/Contraction%20Mappings%20and%20Fixed%20Points.md).

---

## Core Claim

A residual update $x\leftarrow x+F(x)$ has the **form** of a fixed-point iteration but not its hypotheses, and — more importantly — not its desired conclusion.

Two independent reasons the forward pass of a standard ResNet is outside the theorem:

1. **No single map is being iterated.** Each block has its own $F_n$, so the recursion is $x_{n+1}=T_n(x_n)$, non-autonomous. There is no "the $T$" whose fixed point one could discuss. Weight tying is required before the question is even well posed.
2. **The conclusion would be undesirable.** $\operatorname{Lip}(I+F)\in[\,1-\operatorname{Lip}(F),\ 1+\operatorname{Lip}(F)\,]$, i.e. a residual block is engineered to sit **near the identity**, which is $q\approx1$ — precisely the boundary case where the theorem fails. That is not an accident: the theorem's conclusion is convergence to one point *independent of the starting point*, which for a feature extractor means every input collapses to the same representation. Total information loss.

So for the forward pass the theorem describes a condition to **avoid**. Its genuine uses in deep learning are elsewhere: **inverting** a map, **solving** an equilibrium, and guaranteeing **well-posedness** of an ODE.

The distinction to keep: *is the contraction in the variable being learned, or in an auxiliary variable being solved for?*

---

## Where the Theorem Genuinely Applies

| Mechanism | What is actually the contraction | Constant | What the theorem buys |
|---|---|---|---|
| **Invertible ResNet / Residual Flow** | the auxiliary map $x\mapsto y-g(x)$ used to invert $y=x+g(x)$ — **not** $I+g$ itself | $\operatorname{Lip}(g)<1$, enforced by spectral normalisation | inverse exists, is unique, and is computable by plain iteration |
| **Deep Equilibrium Models (implicit layers)** | $z\mapsto f_\theta(z;x)$, contractive **in $z$**, with the input $x$ as a parameter | architecture-dependent | the layer $z^\ast(x)$ is well defined; $O(1)$ memory; solver initialisation irrelevant |
| **Neural ODE / flow matching / probability-flow ODE** | the Picard integral operator on $C([0,T];\mathbb{R}^d)$ | $L\cdot T<1$, or use the $T^k$ generalisation | Picard–Lindelöf: trajectories exist and are unique |
| **Parallel diffusion sampling** | Picard iteration over the whole trajectory at once | — | converts a sequential sampler into a parallel one |
| **Value iteration (reinforcement learning)** | Bellman operator in the sup norm | discount factor $\gamma$ | optimal value function exists and is unique |

### Invertible ResNet — the textbook-exact instance

Constraining $\operatorname{Lip}(g)<1$ makes $y=x+g(x)$ invertible, and the inverse is recovered by the iteration $x_{i+1}=y-g(x_i)$. The published error bound is

$$\lVert x-x_n\rVert\le\frac{\operatorname{Lip}(g)^{\,n}}{1-\operatorname{Lip}(g)}\,\lVert x_1-x_0\rVert,$$

which is the a priori bound of [Contraction Mappings and Fixed Points](../0_fundations/Functional%20Analysis/Contraction%20Mappings%20and%20Fixed%20Points.md) §7 verbatim. Note carefully **which** map contracts: the forward block $I+g$ does not, the inversion helper does.

The same constraint also makes the log-determinant power series converge:

$$\log\det(I+J_g)=\operatorname{tr}\log(I+J_g)=\sum_{k\ge1}\frac{(-1)^{k+1}}{k}\operatorname{tr}(J_g^k),\qquad\lVert J_g\rVert<1.$$

### Deep Equilibrium Models — where start-independence becomes a feature

$z^\ast=f_\theta(z^\ast;x)$. The contraction is in $z$ **with $x$ held as a parameter**, so the fixed point still varies with the input — the collapse that would ruin a forward pass does not occur. Three items map one-to-one onto the theorem:

- Stopping rule $\lVert z_{k+1}-z_k\rVert<\text{tol}$ is exactly the **a posteriori** bound.
- Convergence rate is $q^{\,k}$; when $q\approx1$ plain Picard iteration is too slow, hence Anderson acceleration in practice.
- Implicit backpropagation needs $(I-\partial f/\partial z)^{-1}$, expanded as the **Neumann series** $\sum_k(\partial f/\partial z)^k$ — the same geometric series as the $1/(1-q)$ in the error bound.

Because contraction is restrictive, some formulations replace it with monotone-operator conditions to guarantee a unique equilibrium.

---

## Where It Does Not Apply

| Mechanism | Why the theorem is the wrong tool | Correct framework |
|---|---|---|
| Standard (untied) ResNet forward pass | non-autonomous: a different $F_n$ per layer, no single map iterated | dynamical-systems / ODE discretisation view |
| Gradient descent on a non-convex loss | no uniform $q<1$; loss surface non-convex | optimisation theory, convergence analysis |
| Diffusion / Langevin step operators | not globally contractive | stochastic analysis, Fokker–Planck |
| Any forward feature map, hypothetically | even if contractive, the conclusion (start-independent limit) destroys the representation | — the condition is one to avoid |

---

## Why ResNet Sits on the Boundary Deliberately

He et al.'s stated motivation was the **degradation problem**: deeper plain networks had higher *training* error, and the hypothesis was that pushing $F(x)=H(x)-x$ towards zero is easier to optimise than fitting an identity map with stacked nonlinear layers. No fixed-point argument appears. The "iterative refinement" reading of residual blocks came later (unrolled iterative estimation; residual connections encourage iterative inference) — that line is adjacent to fixed-point thinking, but it describes **progressive refinement of a representation**, not convergence to a unique solution.

The dynamical-systems reading is the productive one instead: $x+hF(x)$ is a forward Euler step for $\dot x=F(x)$, so depth $\to\infty$ gives an ODE. On that side the fixed point theorem reappears in a different role — as Picard–Lindelöf, guaranteeing the trajectory exists and is unique when the vector field is Lipschitz.

---

## Shared Machinery

The geometric series shows up three times as the same object:

| Appearance | Form | Where |
|---|---|---|
| error bound | $\sum_k q^k=\dfrac1{1-q}$ | [Contraction Mappings and Fixed Points](../0_fundations/Functional%20Analysis/Contraction%20Mappings%20and%20Fixed%20Points.md) §7 |
| implicit backpropagation | $(I-A)^{-1}=\sum_k A^k$ (Neumann series) | DEQ |
| log-det estimation | $\operatorname{tr}\log(I+J)=\sum_k\frac{(-1)^{k+1}}{k}\operatorname{tr}(J^k)$ | invertible ResNet |

All three converge for the same reason: a norm strictly below $1$.

---

## References

- Behrmann, Grathwohl, Chen, Duvenaud, Jacobsen. *Invertible Residual Networks.* ICML 2019.
- Bai, Kolter, Koltun. *Deep Equilibrium Models.* NeurIPS 2019.
- Winston, Kolter. *Monotone Operator Equilibrium Networks.* NeurIPS 2020.
- Chen, Rubanova, Bettencourt, Duvenaud. *Neural Ordinary Differential Equations.* NeurIPS 2018.
- Shih, Belkhale, Ermon, Sadigh, Anari. *Parallel Sampling of Diffusion Models.* NeurIPS 2023.
- He, Zhang, Ren, Sun. *Deep Residual Learning for Image Recognition.* CVPR 2016.
