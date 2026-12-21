# Cosine Similarity as a Latent-Space Metric — What It Actually Measures

> **Status: 等待调研 / awaiting investigation.** Nothing here has been verified beyond the cited papers; the unifying framing in §2 and the open questions in §5 are conjecture.
> Opened 2026-08-08, out of the L5 discussion on angles ([Inner Product and Hilbert Spaces](../Technical%20Notes/Machine%20Learning/0_fundations/Functional%20Analysis/Inner%20Product%20and%20Hilbert%20Spaces.md) §6).
> Related: [Representation Similarity Measures](../Technical%20Notes/Machine%20Learning/0_fundations/Functional%20Analysis/Representation%20Similarity%20Measures.md) (the measures that try to fix this), [Knowledge Distillation as Function-Space Projection](Knowledge%20Distillation%20as%20Function-Space%20Projection.md).

---

## 1. The Observation

Cosine similarity is the default evaluation metric for latent/embedding spaces across retrieval, RAG, sentence similarity and representation analysis. Four documented failure modes:

| # | Defect | Established by |
|---|---|---|
| **D1** | Values depend on the **regularisation** used to train the embeddings; in regularised linear matrix-factorisation models they are provably non-unique and can be arbitrary | Steck et al. 2024 |
| **D2** | The random baseline is **not 0**. Contextual embeddings are **anisotropic** — they occupy a narrow cone. GPT-2: mean cosine between random words ≈ 0.6 in layers 2–8, rising to near-1 in the last layer | Ethayarajh 2019 |
| **D3** | Invariance mismatch: invariant to global scaling and orthogonal maps, **not** invariant to per-coordinate scaling — yet per-coordinate scale is a free parameter of any normalised network layer | standard |
| **D4** | Normalising discards $\lVert x\rVert$, which often carries signal (frequency, confidence, "how much information this token has") | standard |

---

## 2. The Unifying Framing (this is the conjecture worth testing)

All four follow from one fact established in [Inner Product and Hilbert Spaces](../Technical%20Notes/Machine%20Learning/0_fundations/Functional%20Analysis/Inner%20Product%20and%20Hilbert%20Spaces.md):

$$\cos\theta=\frac{\langle x,y\rangle}{\lVert x\rVert\lVert y\rVert}\quad\text{is a function of the \emph{chosen} inner product.}$$

Using $\cos\theta$ on a latent space silently asserts that the standard Euclidean inner product $\sum_i x_iy_i$ is the right one — i.e. that **the learned coordinates are orthonormal and equally weighted**. No training objective enforces that.

The course already has the exact analogue: $f\equiv1$ and $g(t)=t$ subtend $30^\circ$ in $L^2[0,1]$ and $11^\circ$ in $L^2[1,2]$. Same two objects, different inner product, different angle. **Latent cosine similarity is reporting the angle in a coordinate system nobody chose deliberately.**

Under this reading:

- **D1** = the inner product is not identifiable from the training objective
- **D2** = the empirical measure on the sphere is not the uniform one, so the theoretical baseline $\mathbb{E}[\cos\theta]=0$, $\mathrm{sd}=1/\sqrt n$ does not apply
- **D3** = the metric has the invariance group of the Euclidean inner product, not of the representation
- **D4** = the projection to the sphere is a modelling choice, not a normalisation

---

## 3. What Is Already Known

- **Steck, Ekanadham, Kallus (2024)**, *Is Cosine-Similarity of Embeddings Really About Similarity?* — closed-form analysis of regularised linear MF; cosine similarity depends on the regularisation scheme and can be non-unique. [arXiv:2403.05440](https://arxiv.org/abs/2403.05440)
- **Ethayarajh (2019)**, *How Contextual are Contextualized Word Representations?* — the anisotropy measurements above; proposes subtracting a **per-layer anisotropy baseline** before interpreting any cosine number. [arXiv:1909.00512](https://arxiv.org/abs/1909.00512)
- Whitening / isotropisation post-processing (BERT-flow, BERT-whitening and successors) improves retrieval — which under §2 is exactly **changing the inner product**, not changing the embeddings.

---

## 4. Why It Might Matter Here

Almost all of the above is measured on **NLP sentence/word embeddings**. The generative-model side uses cosine similarity just as freely — on diffusion VAE latents, on CLIP embeddings for guidance and evaluation, on flow-matching intermediate states — and I have not found the equivalent anisotropy audit for those spaces. If the anisotropy profile there is different (it plausibly is: a VAE latent is trained with a KL term pushing towards an isotropic Gaussian, which is an explicit isotropy pressure that language models lack), then **the correction needed is different too**, and importing the NLP folklore would be wrong in both directions.

---

## 5. Open Questions

- [ ] **Is there a deep-network analogue of Steck's non-identifiability?** His proof is for regularised linear MF with closed-form solutions. Does the "cosine similarity depends on the regulariser" phenomenon persist, weaken, or vanish under SGD-trained deep encoders? A clean negative result would be as useful as a positive one.
- [ ] **Anisotropy audit for generative latents.** Measure the random-pair cosine baseline layer-by-layer for: SD/VAE latents, CLIP image and text towers, diffusion U-Net intermediate features, flow-matching states. Does the KL term in a VAE actually buy isotropy?
- [ ] **Is the anisotropy baseline predictable?** It is currently an empirical per-layer constant. Is there a theory (from the training objective, the softmax bottleneck, or token-frequency structure) that predicts it?
- [ ] **Which inner product *should* one use?** Whitening = using the Mahalanobis inner product $\langle x,y\rangle_{\Sigma^{-1}}$. Is there a principled choice, or is metric learning the honest answer — i.e. the geometry must be **learned**, not assumed?
- [ ] **Does any of this change conclusions already published?** Papers that report cosine similarities without a baseline correction may be reporting the anisotropy profile rather than the effect they claim. Worth spot-checking a few in the generative-model literature.
- [ ] **Parameter space has the same problem (added 2026-12-20).** Model-merging papers measure task-vector conflict with cosine similarity in weight space (e.g. DeMe, CVPR 2025), which assumes the Euclidean inner product on parameters. The function-relevant inner product is closer to the Fisher metric (as in Fisher merging). Do conflict conclusions change under the Fisher inner product? See [Merging Criterion as Decision Calibration](../Insight%20Library/Bridges/Merging%20Criterion%20as%20Decision%20Calibration.md).

---

## 6. What Would Count as a Result

1. A measured anisotropy table for generative latents, of the same form as Ethayarajh's for language models — publishable as an audit even with no new method.
2. A demonstration that some reported cosine-similarity effect in the diffusion literature disappears after baseline correction (or robustly survives it).
3. A statement of the identifiability question for deep encoders, with either a proof or a controlled experiment.

---

## 7. Next Actions

- [ ] Read Steck et al. in full — specifically whether the non-uniqueness is an artefact of the linear closed form.
- [ ] Search for existing anisotropy work on CLIP / diffusion latents before running anything (this may already exist).
- [ ] Small experiment: random-pair cosine baseline on a public SD VAE latent set, a few hundred images. Cheap, and settles §4 either way.
