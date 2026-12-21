# Knowledge Distillation as Function-Space Projection

> **Status: 等待调研 / awaiting investigation.** The framing is a direct reading of the projection theorem; whether it buys anything is exactly what needs checking. §4 is the part I believe is genuinely underused.
> Opened 2026-08-08, out of the L5 discussion on what squared-$L^2$ objectives optimise.
> Related: [The Projection Theorem](../Technical%20Notes/Machine%20Learning/0_fundations/Functional%20Analysis/The%20Projection%20Theorem.md), [Banach Spaces and Completeness](../Technical%20Notes/Machine%20Learning/0_fundations/Functional%20Analysis/Banach%20Spaces%20and%20Completeness.md) §9, [Cosine Similarity as a Latent-Space Metric](Cosine%20Similarity%20as%20a%20Latent-Space%20Metric.md).

---

## 1. The Observation

Treat a network as an element of $L^2(p)$, $p$ the input distribution, with $\langle f,g\rangle=\mathbb{E}_{x\sim p}[f(x)^{\mathsf T}g(x)]$. Then the MSE-on-logits form of distillation

$$\mathcal L=\mathbb{E}_{x\sim p}\big\lVert f_T(x)-f_S(x)\big\rVert^2=\lVert f_T-f_S\rVert^2_{L^2(p)}$$

is **literally** the best-approximation problem of [The Projection Theorem](../Technical%20Notes/Machine%20Learning/0_fundations/Functional%20Analysis/The%20Projection%20Theorem.md): minimise the distance from a fixed point $f_T$ to a set $\mathcal F_S$ (the student's function class).

So distillation *is* a projection problem — the question is whether the theorem's hypotheses hold.

---

## 2. Where the Hypotheses Fail

The theorem needs $\mathcal F_S$ **non-empty, closed and convex** in a complete space. For a fixed neural architecture:

| Hypothesis | Status for a neural function class |
|---|---|
| non-empty | ✅ |
| **convex** | ❌ — the average of two networks of the same architecture is generally **not** realisable by that architecture |
| **closed** | ❌ — Petersen–Raslan–Voigtlaender: fixed-architecture network classes are generally **not closed** in $L^p$ ([Banach Spaces and Completeness](../Technical%20Notes/Machine%20Learning/0_fundations/Functional%20Analysis/Banach%20Spaces%20and%20Completeness.md) §9) |
| ambient complete | ✅ ($L^2$ is Hilbert) |

**Both** of the two hypotheses that concern the target set fail. So the projection theorem gives **nothing** here — no existence, no uniqueness, no orthogonality characterisation. Distillation is an approximate projection onto a set that is neither convex nor closed.

This is not a defect of distillation; it is a precise statement of what makes it hard, and it is the same structural fact that makes training itself hard.

---

## 3. Two Places Where the Theorem Does Apply

- **Linear / kernel students.** If $\mathcal F_S$ is a closed subspace — the span of fixed features, or a ball in an RKHS — the theorem applies with the full conclusion, including the orthogonality condition $\langle f_T-f_S^\ast,\,g\rangle=0$ for all $g\in\mathcal F_S$, and a closed-form solution. This gives an **analysable baseline**: the best a "convexified" student could do.
- **Convex hulls / ensembles.** Distilling into a convex combination of fixed experts is a projection onto a closed convex set — existence and uniqueness hold, no orthogonality equation but still a well-posed problem.

Quantifying the gap between the real (non-convex) student optimum and this convexified reference is a concrete, well-posed question.

---

## 4. The Part I Think Is Underused: KL Is a Different Geometry

Standard distillation uses $\mathrm{KL}(f_T\Vert f_S)$ on softmax outputs, not MSE on logits. And:

- KL is **not** induced by an inner product — it is asymmetric, so it fails symmetry before one even gets to the parallelogram law. **The Hilbert projection theorem does not apply to it at all.**
- But KL is a **Bregman divergence**, and Bregman divergences carry *their own* projection theory: projection onto a convex set exists and is unique, with a **generalised Pythagorean theorem** (Csiszár's I-projection).

So there are **two parallel projection theories** in play — the Hilbert one (MSE) and the Bregman/information-geometric one (KL) — and distillation papers routinely swap between the two losses as if they were interchangeable tuning knobs.

**Open question**: do the two projections coincide, differ by a controllable amount, or select structurally different students? The temperature parameter is suspicious here — high-temperature KL is often said to behave like logit matching, which would be a statement that the Bregman projection degenerates to the Hilbert one in some limit. Is that exact, approximate, or folklore?

---

## 5. Open Questions

- [ ] Verify the claimed high-temperature limit "KL distillation → MSE on logits" as a precise statement about the two projections, not just the two gradients.
- [ ] Is the **generalised Pythagorean theorem** for the KL case ever used in the distillation literature? If not, is it because it is vacuous here (the student set is not convex, same as §2) or because nobody looked?
- [ ] Convexified reference: compute the exact $L^2$ projection of a teacher onto (a) the span of the student's penultimate features, (b) an RKHS ball, and compare with the trained student. How much of the gap is optimisation and how much is the non-convexity of $\mathcal F_S$?
- [ ] Does the distillation loss work as a **functional similarity measure** (see [Representation Similarity Measures](../Technical%20Notes/Machine%20Learning/0_fundations/Functional%20Analysis/Representation%20Similarity%20Measures.md))? It is an $L^2$ or KL distance between outputs, which is exactly the functional family — but it is asymmetric and unnormalised. Is there a normalised version, i.e. a "cosine similarity between two networks as functions"?
- [ ] **Diffusion-specific**: consistency models and progressive distillation distil a *trajectory*, not a single function. What is the right space, and is there still a projection reading?
- [ ] **Merging is the same question (added 2026-12-20).** Combining several models into one is a projection too: forward-KL barycentre = mixture (OR), reverse-KL barycentre = normalised geometric mean (AND). Distillation-based merging (DMM) is literally a projection of the experts onto the student class. Does the §4 Hilbert-vs-Bregman split explain when weight averaging behaves like AND and routing like OR? See [OR and AND Composition as m- and e-Projections](../Insight%20Library/Bridges/OR%20and%20AND%20Composition%20as%20m-%20and%20e-Projections.md).

---

## 6. What Would Count as a Result

1. A clean statement of which distillation objective corresponds to which projection theory, with the temperature limit made precise.
2. An empirical decomposition of the teacher–student gap into "non-convexity of the architecture" vs "optimisation shortfall", using the convexified reference of §3.
3. Either a use for the Bregman Pythagorean identity in distillation, or a clear argument that the non-convex student class makes it unusable.

---

## 7. Next Actions

- [ ] Check whether the Hinton et al. temperature argument is stated at the level of gradients or of optima.
- [ ] Read up on Csiszár I-projection and the generalised Pythagorean theorem (this is L10 territory — Radon–Nikodym and $f$-divergences — so it may be cheaper to wait for that lecture).
- [ ] Toy experiment: teacher = small MLP, student = linear model on fixed random features. Here the projection is closed-form, so the "how far from optimal is SGD" question is directly measurable.
