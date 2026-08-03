# Functional Analysis for Machine Learning — Index

> Notes for the functional analysis lecture series (slides in Chinese, notes in English).
> Slides & syllabus: `E:\functional analysis learning`.
> Organised by topic rather than by lecture: one note per concept, extended as the course goes.

## Topic notes

- [[Metric Spaces]] — distance axioms, convergence, Cauchy sequences, completeness (L1)
- [[Normed Spaces]] — norm axioms, unit balls, function-space norms, equivalence of norms, finite vs infinite dimension (L2)
- [[Banach Spaces and Completeness]] — completeness as the existence ticket, $C[a,b]$ complete, $(C[0,1],\lVert\cdot\rVert_1)$ not, closed-subset criterion (L3)
- [[Contraction Mappings and Fixed Points]] — contraction constant, Banach fixed point theorem, proof skeleton, convergence rate (L4)
- [[Dimension of a Vector Space]] — span, linear independence, finite vs infinite dimension, why $C[0,1]$ is infinite-dimensional
- [[Induced Structures]] — what "induced" means as a piece of mathematical vocabulary

## Concept clarifications

- [[Metric vs Norm]] — in `2_concept_clarification`

## Framework applicability

- [[Fixed Point Theory for Residual and Implicit Networks]] — in `3_framework_applicability`; when the fixed point theorem does and does not describe a deep-learning iteration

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
- L5 inner product & Hilbert spaces — next

## Open threads

- Series terminology (partial sums, absolute vs conditional convergence, why "geometric") — discussed but not yet written up; natural home is a standalone terminology note alongside [[Induced Structures]].
- Neural tangent kernel / RKHS connection — park until L5–L6.
