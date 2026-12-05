# Functional Analysis for Machine Learning — Index

> Notes for the functional analysis lecture series (slides in Chinese, notes in English).
> Slides & syllabus: `E:\functional analysis learning`.
> Organised by topic rather than by lecture: one note per concept, extended as the course goes.

## Topic notes

- [Metric Spaces](Metric%20Spaces.md) — distance axioms, convergence, Cauchy sequences, completeness (L1)
- [Normed Spaces](Normed%20Spaces.md) — norm axioms, unit balls, function-space norms, equivalence of norms, finite vs infinite dimension (L2)
- [Banach Spaces and Completeness](Banach%20Spaces%20and%20Completeness.md) — completeness as the existence ticket, $C[a,b]$ complete, $(C[0,1],\lVert\cdot\rVert_1)$ not, closed-subset criterion (L3)
- [Contraction Mappings and Fixed Points](Contraction%20Mappings%20and%20Fixed%20Points.md) — contraction constant, Banach fixed point theorem, proof skeleton, convergence rate (L4)
- [Inner Product and Hilbert Spaces](Inner%20Product%20and%20Hilbert%20Spaces.md) — why "product" means bilinear, the three axioms, Cauchy–Schwarz and its four instantiations, angle as definition vs theorem, the parallelogram characterisation, Hilbert spaces (L5)
- [The Projection Theorem](The%20Projection%20Theorem.md) — best approximation, existence/uniqueness proof skeleton, orthogonality characterisation for closed subspaces, $H=M\oplus M^\perp$, least squares and conditional expectation (L5)
- [Dimension of a Vector Space](Dimension%20of%20a%20Vector%20Space.md) — span, linear independence, finite vs infinite dimension, why $C[0,1]$ is infinite-dimensional
- [Induced Structures](Induced%20Structures.md) — what "induced" means as a piece of mathematical vocabulary

## Concept clarifications

- [Metric vs Norm](../../2_concept_clarification/Metric%20vs%20Norm.md) — in `2_concept_clarification`
- [Closed vs Complete](../../2_concept_clarification/Closed%20vs%20Complete.md) — in `2_concept_clarification`; closed-under-an-operation vs closed set vs complete, and why closed is relative while complete is intrinsic

## Post-course extensions (待学习)

Parked until the 19 lectures are done; each already has its prerequisites in place.

- [Representation Similarity Measures](Representation%20Similarity%20Measures.md) — CKA, CCA/SVCCA and the functional alternatives. Both mainstream families turn out to be L5 material one level up: CKA is cosine similarity between Gram matrices under the Frobenius inner product, CCA is the cosines of principal angles between subspaces. Only *principal angles* are genuinely new.

- [Probability Simplex](../Probability%20Simplex.md) — in `0_fundations`; the finite-dimensional case of $\mathcal{P}(X)$ (L14). Compact convex polytope, softmax as its chart, and the choice between KL / Hellinger–Fisher–Rao / Wasserstein. Written early because discrete diffusion needs it; the infinite-dimensional statements are flagged there as not yet proved.

## Research opportunities (等待调研)

In `Research Opportunities/` — observations from this course that may be worth pursuing, none verified.

- [Cosine Similarity as a Latent-Space Metric](../../../../Research%20Opportunities/Cosine%20Similarity%20as%20a%20Latent-Space%20Metric.md) — four documented defects of latent cosine similarity, all traceable to the fact that $\cos\theta$ depends on a *chosen* inner product (L5 §6). Gap noticed: the anisotropy audits exist for language models, not for generative latents.
- [Knowledge Distillation as Function-Space Projection](../../../../Research%20Opportunities/Knowledge%20Distillation%20as%20Function-Space%20Projection.md) — MSE-on-logits distillation is literally the best-approximation problem of the projection theorem, but the student's function class is neither convex nor closed, so the theorem does not apply. KL distillation lives in a different (Bregman) projection theory altogether.

## Framework applicability

- [Fixed Point Theory for Residual and Implicit Networks](../../3_framework_applicability/Fixed%20Point%20Theory%20for%20Residual%20and%20Implicit%20Networks.md) — in `3_framework_applicability`; when the fixed point theorem does and does not describe a deep-learning iteration

## Course map (19 lectures)

| Stage | Lectures | Topics |
|---|---|---|
| Analysis & spaces | L1–L6 | metric spaces, normed spaces & norm equivalence, Banach & completeness, contraction mapping, Hilbert spaces, orthonormal bases |
| Measure & integration | L7–L10 | $\sigma$-algebras, Lebesgue integral, $L^p$ spaces, Radon–Nikodym |
| Operators & duality | L11–L13 | bounded operators, dual spaces & Riesz, weak convergence |
| Generative-model tools | L14–L19 | $\mathcal{P}(X)$, optimal transport, Wasserstein & duality, gradient flows, diffusion, flow matching |

## Progress

- L1 metric spaces — slides done, notes done
- L2 normed spaces & norm equivalence — slides done, notes done
- L3 Banach spaces & completeness — slides done, notes done
- L4 contraction mappings & fixed points — slides done, notes done
- L5 inner product & Hilbert spaces — slides done (29 pages), notes done (two topic notes + one clarification)
- L6 orthonormal bases & expansion — next

## Open threads

- Series terminology (partial sums, absolute vs conditional convergence, why "geometric") — discussed but not yet written up; natural home is a standalone terminology note alongside [Induced Structures](Induced%20Structures.md).
- **Debt from L5**: $L^2$ is used from L5 onward but only becomes definable at L7–L9. Three things are quoted, not proved — the integral must be Lebesgue (otherwise the space is not complete), elements are equivalence classes modulo equality almost everywhere (forced by the positive-definiteness axiom), and completeness itself is Riesz–Fischer. Settle all three in the L9 note.
- **Complex scalars**: L5 is stated over $\mathbb{R}$ because positive definiteness needs an order. L6's Fourier expansion in $e^{int}$ needs $\mathbb{C}$, so conjugate symmetry and sesquilinearity ([Inner Product and Hilbert Spaces](Inner%20Product%20and%20Hilbert%20Spaces.md) §9) become live there.
- Neural tangent kernel / RKHS connection — park until L6; the projection language it needs is now in place.
- Weak convergence — the sequence $e_n$ in $\ell^2$ converges weakly to $0$ while not being Cauchy, which is the honest version of "converges but not in the norm sense". Belongs to L13, and is what "generated samples approach the true distribution" actually means.
