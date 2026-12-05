# Flow Matching vs Diffusion vs Blocked Latent — A Structured Note

---

## 0. The One Mistake This Note Prevents

These three terms are **not alternatives to each other**. They answer different questions, so they sit on different layers:

$$
\boxed{
\text{blocked latent = representation} \quad\mid\quad
\text{diffusion = generative process family} \quad\mid\quad
\text{flow matching = training method}
}
$$

Writing $\text{flow matching} = \text{diffusion} = \text{blocked latent}$ is a category error, the same way "JSON = HTTP = REST" would be.

---

## 1. The Layer Stack

```text
Representation:      what object is being generated?      -> latent, latent block
Generative process:  how does noise become that object?   -> diffusion-style corruption/generation
Training method:     what does the network regress?       -> score / noise / velocity (flow matching)
Sampling dynamics:   how do we integrate at inference?    -> ODE or SDE
```

A single system normally picks **one item from every layer**. This is why a paper can legitimately call itself "latent diffusion" while its loss function is flow matching: the two words describe different layers.

---

## 2. Diffusion: What It Learns

A forward process progressively corrupts data into noise:

$$
x_0 \rightarrow x_1 \rightarrow \cdots \rightarrow x_T
$$

The model learns to invert it. Classical DDPM predicts the injected noise:

$$
L_{\mathrm{DDPM}} = \mathbb{E}\left[\left\| \varepsilon_\theta(x_t,t) - \varepsilon \right\|_2^2 \right]
$$

where:
- $\varepsilon \sim \mathcal{N}(0,I)$: the noise actually added.
- $\varepsilon_\theta$: the network's estimate of it.

The score-based view learns instead:

$$
s_\theta(x,t) \approx \nabla_x \log p_t(x)
$$

where:
- $\nabla_x \log p_t(x)$: the **score**, the direction in which the density $p_t$ grows fastest at $x$.

Slogan: **diffusion learns how to remove noise.** ([Ho et al., 2020](https://arxiv.org/abs/2006.11239))

---

## 3. Flow Matching: What It Learns

Flow matching regresses a velocity instead:

$$
L_{\mathrm{FM}} = \mathbb{E}\left[\left\| v_\theta(x_t,t) - (x_1 - x_0) \right\|_2^2 \right]
$$

where:
- $v_\theta(x_t,t)$: predicted direction and speed of travel at state $x_t$, time $t$.
- $x_1 - x_0$: the ground-truth displacement from noise to data under a straight-line path.

Slogan: **flow matching learns where to move next.** Details in [flow matching](../1_probabilistic_models/flow%20matching.md).

---

## 4. Side-by-Side

| Aspect | Diffusion | Flow Matching |
| --- | --- | --- |
| Regression target | noise $\varepsilon$, or score $\nabla_x \log p_t$ | velocity $v_t$ |
| Typical sampler | reverse SDE, or probability-flow ODE | ODE |
| Stochastic at sampling? | classic DDPM yes; DDIM / PF-ODE no | base form no; can be stochasticized |
| Path used | a Gaussian noising schedule | any designed path (straight line, OT, or a diffusion path) |
| Simulation during training | no | no |
| Typical NFE | high (tens to hundreds) | often lower |

Note the third row: "diffusion must be stochastic" is a **myth** — see [DDPM vs DDIM](DDPM%20vs%20DDIM.md). Determinism is a property of the sampler, not of the training objective.

---

## 5. Why They Are Two Views of One Object

Under a Gaussian probability path, score and velocity are related by a **closed-form linear map**. Knowing one gives the other. So the pair (path, parameterization) fully determines the method:

$$
\text{method} = \underbrace{\text{probability path}}_{\text{how } p_t \text{ moves}} \;+\; \underbrace{\text{parameterization}}_{\text{what the net outputs}} \;+\; \underbrace{\text{sampler}}_{\text{ODE or SDE}}
$$

The original paper states this explicitly: flow matching applied to the probability path *induced by diffusion* recovers diffusion as a special case, and empirically trains more stably than the usual diffusion objective ([Lipman et al., 2022](https://arxiv.org/abs/2210.02747)).

**Correct phrasing:** the difference between diffusion and flow matching is usually **not "a different path", but "a different way of describing and training the same kind of path"**.

---

## 6. Blocked Latent: A Different Layer Entirely

**Status of the term.** "Blocked latent" is *not* a standardized term like "diffusion" or "flow matching". It is descriptive vocabulary for how latents are grouped. Always check a paper's own definition.

Group $B$ consecutive latent tokens into one unit:

$$
Z = [\,z_1, z_2, \ldots, z_B\,], \qquad z_i \in \mathbb{R}^d, \qquad Z \in \mathbb{R}^{B \times d}
$$

where:
- $B$: block size, the number of latent tokens treated as one unit.
- $d$: latent dimension per token.

**What changes:** the representation and the attention pattern, not the generative dynamics.

```text
Token-by-token autoregression:  t1 -> t2 -> t3 -> t4     (each sees only the past)
Blocked latent:                 [z1, z2, ..., zB]        (bidirectional inside the block)
```

Consequences:
- the whole block can be generated or revised in parallel;
- the block can be refined repeatedly as a unit;
- a variable-length piece of text maps to a fixed-length block.

**What does not change:** you still have to choose diffusion or flow matching to generate $Z$, and an ODE or SDE to sample it. That is why "blocked latent" is never a synonym for either.

---

## 7. Quick Reference Table

| Term | Question it answers | Layer |
| --- | --- | --- |
| latent | in what space is the object represented? | representation |
| block | at what granularity are latents grouped? | representation |
| diffusion | how does noise become data? | generative process |
| flow matching | what does the network regress? | training method |
| ODE / SDE | how is the process integrated at inference? | sampling |

---

## 8. Self-Test

1. Why is "this model is flow matching, not diffusion" often an ill-posed statement?
2. What exactly is the score, and how does it differ from a velocity?
3. Which layer does "blocked latent" live on, and what does it leave undecided?
4. Give a concrete reason a paper titled "latent diffusion" can have a flow matching loss.
5. Is determinism a property of the training objective or of the sampler?

---

## References

- Lipman et al., *Flow Matching for Generative Modeling*, [arXiv:2210.02747](https://arxiv.org/abs/2210.02747)
- Ho et al., *Denoising Diffusion Probabilistic Models*, [arXiv:2006.11239](https://arxiv.org/abs/2006.11239)

## Related

- [flow matching](../1_probabilistic_models/flow%20matching.md)
- [diffusion model](../1_probabilistic_models/diffusion%20model.md)
- [DDPM vs DDIM](DDPM%20vs%20DDIM.md)
- [Latent Space Clarification](Latent%20Space%20Clarification.md)
