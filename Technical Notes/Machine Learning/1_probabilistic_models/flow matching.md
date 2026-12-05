# Flow Matching

---

## 1. Motivation

**Goal:**
Learn a generative model by learning *how to move*, rather than *how to denoise*.

**Key Idea:**
Pick in advance a continuous path that carries a simple source distribution (usually Gaussian noise) into the data distribution. Then train a network to regress the **velocity** of that path. At sampling time, integrate an ODE along the learned velocity.

**Analogy:**
Diffusion is like repeatedly wiping dirt off a photo. Flow matching is like a GPS: at every position and every time it tells you which direction to drive and how fast. Following the instructions from start to finish gets you to the destination.

**One-line definition:**

$$
\text{Flow matching: learn a velocity field } v_\theta(x,t) \text{ whose ODE transports } p_0 \text{ into } p_1 .
$$

---

## 2. Setup and Notation

- $x_0 \sim p_0$: a sample from the **source** distribution, usually $\mathcal{N}(0, I)$.
- $x_1 \sim p_1$: a sample from the **target** (data) distribution.
- $t \in [0,1]$: time along the path.
- $x_t$: the intermediate state at time $t$.
- $v_\theta(x,t)$: the learned time-dependent velocity field, $\theta$ = network weights.

**Convention warning.** Whether $t=0$ means noise or means data is a *choice*, not a fact. This note uses $t=0 \to$ noise, $t=1 \to$ data. Some papers use the opposite and integrate backwards. Always re-read the paper's own definition of $x_t$ before comparing losses.

---

## 3. The Probability Path

A **probability path** $p_t$ is a family of distributions interpolating the two endpoints:

$$
p_0 \;\longrightarrow\; p_t \;\longrightarrow\; p_1
$$

The simplest choice is straight-line (optimal-transport / rectified) interpolation between a *paired* sample $(x_0, x_1)$:

$$
x_t = (1-t)\,x_0 + t\,x_1
$$

where:
- $t=0$ gives $x_t = x_0$: pure noise.
- $t=1$ gives $x_t = x_1$: real data.
- intermediate $t$ gives a blend of the two.

**Intuition:** the path is *chosen by the designer*, not learned. This is why training needs no ODE simulation — $x_t$ is available in closed form.

---

## 4. Training Objective

Differentiating the straight-line path gives the ground-truth velocity in closed form:

$$
\frac{d x_t}{dt} = x_1 - x_0
$$

So the network is trained by plain regression:

$$
L_{\mathrm{FM}}
=
\mathbb{E}_{t,\,x_0,\,x_1}
\left[
\left\|\, v_\theta(x_t,t) - (x_1 - x_0) \,\right\|_2^2
\right]
$$

where:
- $v_\theta(x_t,t)$: predicted velocity at the intermediate state.
- $x_1 - x_0$: the target velocity, i.e. the direction from noise to data.
- $\mathbb{E}$: expectation over $t \sim U[0,1]$ and independently drawn $x_0, x_1$.

**Why this is called "conditional" flow matching.** The true marginal velocity field is intractable. The trick of the original paper is that regressing the *per-sample* (conditional) velocity $x_1 - x_0$ has the *same gradient* as regressing the intractable marginal field. Training is therefore **simulation-free**: no ODE is unrolled during training ([Lipman et al., 2022](https://arxiv.org/abs/2210.02747)).

---

## 5. Sampling

Sampling integrates the learned ODE from source to target:

$$
\frac{d x_t}{dt} = v_\theta(x_t, t), \qquad x_0 \sim \mathcal{N}(0,I)
$$

The simplest discretization is the Euler step:

$$
x_{t+\Delta t} \approx x_t + \Delta t \; v_\theta(x_t, t)
$$

where:
- $\Delta t$: step size, $1/\Delta t$ = number of function evaluations (NFE).
- The result at $t=1$ is the generated sample.

**Properties:**
- The base formulation is **deterministic**: same $x_0$ and same condition give the same output.
- Straight-ish paths tolerate large $\Delta t$, which is why flow matching often needs fewer steps than classical diffusion.
- Any off-the-shelf ODE solver can be plugged in.

---

## 6. Conditional Generation

To condition on side information $c$ (a prompt, a question, a class label), simply feed it in:

$$
v_\theta(x_t, c, t)
$$

where:
- $c$: the conditioning variable.

Interpretation: each condition induces **its own velocity field**, so the same starting noise flows to different regions of data space depending on $c$.

---

## 7. What Flow Matching Is *Not*

- It is **not** a model architecture. It is a *training objective* plus a *choice of path*.
- It is **not** disjoint from diffusion. Gaussian diffusion paths are a special case of the paths flow matching can use. See [Flow Matching vs Diffusion vs Blocked Latent](../2_concept_clarification/Flow%20Matching%20vs%20Diffusion%20vs%20Blocked%20Latent.md).
- It is **not** tied to any particular data space. Running it on VAE latents rather than pixels changes nothing in the math.

---

## 8. Self-Test

1. Why does flow matching not need to simulate an ODE during training?
2. Given $x_t=(1-t)x_0+tx_1$, derive the regression target.
3. If a paper writes $z_t=(1-t)z_0+t\varepsilon$, which endpoint is the data?
4. What changes in the loss when you add a condition $c$?
5. Why can flow matching usually use fewer sampling steps than DDPM?

---

## References

- Lipman et al., *Flow Matching for Generative Modeling*, [arXiv:2210.02747](https://arxiv.org/abs/2210.02747)

## Related

- [diffusion model](diffusion%20model.md)
- [Flow Matching vs Diffusion vs Blocked Latent](../2_concept_clarification/Flow%20Matching%20vs%20Diffusion%20vs%20Blocked%20Latent.md)
