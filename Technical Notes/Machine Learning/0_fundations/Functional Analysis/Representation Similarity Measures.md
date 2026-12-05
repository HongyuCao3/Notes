# Representation Similarity Measures — CKA, CCA, and the Functional Alternatives

> **Status: 待学习 / not yet studied.** This is a **post-course extension**, parked until the functional analysis series is finished. What follows is a map with enough anchors to start from, not a worked note.
> Prerequisites already in place: [Inner Product and Hilbert Spaces](Inner%20Product%20and%20Hilbert%20Spaces.md) (Frobenius inner product, Cauchy–Schwarz, angles), [The Projection Theorem](The%20Projection%20Theorem.md) (subspaces, projections). Principal angles are the one genuinely new ingredient.
> Motivated by [Cosine Similarity as a Latent-Space Metric](../../../../Research%20Opportunities/Cosine%20Similarity%20as%20a%20Latent-Space%20Metric.md) — these are the measures built to avoid its failure modes.

---

## Why this belongs to this course

Both mainstream families turn out to be the L5 material applied one level up:

| Measure | What it is, in L5 language |
|---|---|
| **CKA** | cosine similarity between two **Gram matrices** under the Frobenius inner product |
| **CCA / SVCCA** | cosines of the **principal angles** between two subspaces |

Neither is a new idea about similarity. They are the same $\cos\theta$, applied to a better-chosen object — which is exactly the lesson of [Cosine Similarity as a Latent-Space Metric](../../../../Research%20Opportunities/Cosine%20Similarity%20as%20a%20Latent-Space%20Metric.md): **if the geometry is wrong, change the object you take the angle between.**

---

## CKA (Centered Kernel Alignment)

For centred activation matrices $X\in\mathbb{R}^{n\times d_1}$, $Y\in\mathbb{R}^{n\times d_2}$ ($n$ = number of examples):

$$\mathrm{CKA}(X,Y)=\frac{\lVert Y^{\mathsf T}X\rVert_F^2}{\lVert X^{\mathsf T}X\rVert_F\,\lVert Y^{\mathsf T}Y\rVert_F} =\frac{\big\langle XX^{\mathsf T},\,YY^{\mathsf T}\big\rangle_F}{\lVert XX^{\mathsf T}\rVert_F\,\lVert YY^{\mathsf T}\rVert_F}$$

The second form is the point: it is $\cos\theta$ between the two **Gram matrices** $XX^{\mathsf T}$ and $YY^{\mathsf T}$, which record *example-to-example* relations rather than coordinates. Permuting or rotating hidden units leaves the Gram matrix untouched, so the coordinate-choice problem is sidestepped.

Kernel version, with centring matrix $H=I-\tfrac1n\mathbb{1}\mathbb{1}^{\mathsf T}$:

$$\mathrm{CKA}(K,L)=\frac{\mathrm{Tr}(KHLH)}{\sqrt{\mathrm{Tr}(KHKH)\,\mathrm{Tr}(LHLH)}}$$

— a normalised **HSIC** (Hilbert–Schmidt Independence Criterion).

**Invariances**: orthogonal transforms ✅, isotropic scaling ✅, general invertible linear maps ❌. The last one is a deliberate design choice — Kornblith et al. argue that measures invariant to all invertible linear maps (such as CCA) call clearly different representations identical.

---

## CCA / SVCCA

Canonical correlations **are** the cosines of the principal angles between the two subspaces spanned by the activations. This is the case flagged at the end of the L5 angle discussion: two subspaces of dimension $>1$ need a *sequence* of angles, not one number.

SVCCA = SVD first (discard low-variance directions, which in neural activations are mostly noise), then CCA.

---

## The distinction that matters most

| Family | Compares | Examples |
|---|---|---|
| **Representational** | intermediate **activations** | CKA, CCA/SVCCA, RSA, Procrustes |
| **Functional** | model **outputs / behaviour** | output agreement, disagreement rate, churn, model stitching |

Treating a network as a *function* — the framing of [Knowledge Distillation as Function-Space Projection](../../../../Research%20Opportunities/Knowledge%20Distillation%20as%20Function-Space%20Projection.md) — means the functional family is the right one. CKA answers "do the internals look alike", which is a **weaker and different** question; the two families can disagree.

**Model stitching** is the closest thing to a functional-equivalence test: splice network A's first half onto B's second half with a trainable alignment layer; if accuracy survives, the representations are interchangeable *in use*.

---

## What to read, when the course is done

- Kornblith, Norouzi, Lee, Hinton (2019), *Similarity of Neural Network Representations Revisited* — [PMLR v97](http://proceedings.mlr.press/v97/kornblith19a/kornblith19a.pdf)
- Raghu et al. (2017), *SVCCA* — [arXiv:1706.05806](https://arxiv.org/abs/1706.05806)
- Klabunde et al., *Similarity of Neural Network Models: A Survey of Functional and Representational Measures* — [arXiv:2305.06329](https://arxiv.org/abs/2305.06329)
- Bansal, Nakkiran, Barak (2021), *Revisiting Model Stitching to Compare Neural Representations* — [NeurIPS](https://proceedings.neurips.cc/paper/2021/file/01ded4259d101feb739b06c399e9cd9c-Paper.pdf)
- A walkthrough of the CKA algebra: [Neha Verma's post](https://nverma1.github.io/post/cka_walkthrough/)

## Open items for when this is picked up

- [ ] Principal angles: definition, computation via SVD, and the relation to CCA — the one prerequisite the course does not cover.
- [ ] Why exactly does invariance to all invertible linear maps break CCA as a similarity measure? Reconstruct Kornblith's argument.
- [ ] HSIC: what independence statement is it making, and why does the normalised version deserve the name "alignment"?
- [ ] Do any of these measures have the anisotropy problem of raw cosine similarity, or does the Gram-matrix/subspace move genuinely remove it?
