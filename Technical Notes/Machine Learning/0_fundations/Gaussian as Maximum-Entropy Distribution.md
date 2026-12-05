# Gaussian as the Maximum-Entropy Distribution (Fixed Variance)

> Companion fact to [lagrange multiplier](lagrange%20multiplier.md). Used to justify "push the (projected) representation distribution toward Gaussian" as an information-maximizing, anti-collapse regularizer (e.g. SIGReg in JEPA-style world models).

---

## 0. Claim

Among **all** continuous distributions with a given variance $\sigma^2$, the Gaussian $\mathcal N(0,\sigma^2)$ has the **strictly largest differential entropy**. Intuition: entropy measures "how spread out / unpredictable" a distribution is; for a fixed "spread budget" ($\sigma^2$), the Gaussian is the shape that uses that budget most efficiently to maximize unpredictability. Any other shape with the same variance (uniform, bimodal, heavy-tailed, ...) wastes some of that budget and has lower entropy.

---

## 1. Setup

Differential entropy of a density $p(x)$:

$$h(p) = -\int_{-\infty}^{\infty} p(x)\ln p(x)\,dx$$

- $p(x)$: probability density of the random variable.
- $\ln$: natural log (entropy in **nats**; using $\log_2$ gives bits — doesn't change the conclusion).

Question: which $p$ (centered at $0$ WLOG — entropy is shift-invariant) maximizes $h(p)$ subject to:

$$\int p(x)\,dx = 1 \quad\text{(valid density)}, \qquad \int x^2 p(x)\,dx = \sigma^2 \quad\text{(fixed variance)}$$

---

## 2. Lagrangian → candidate shape

Build the constrained objective with multipliers $\lambda_0$ (normalization) and $\lambda_1$ (variance):

$$\mathcal L[p] = -\int p\ln p\,dx \;-\; \lambda_0\Big(\int p\,dx-1\Big) \;-\; \lambda_1\Big(\int x^2p\,dx-\sigma^2\Big)$$

Setting the functional derivative w.r.t. $p(x)$ to zero, for every $x$:

$$-\ln p(x) - 1 - \lambda_0 - \lambda_1 x^2 = 0 \;\;\Longrightarrow\;\; p(x) = C\,e^{-\lambda_1 x^2}, \quad C := e^{-(1+\lambda_0)}$$

**Takeaway:** any stationary point of entropy under a variance constraint *must* have this exponential-quadratic ("bell curve") shape. $C$ (height) and $\lambda_1$ (width) are still unknown — pinned down next using the two constraints.

---

## 3. Solving for $C$ and $\lambda_1$ (and $\lambda_0$)

Two standard Gaussian integrals (the second follows from the first by differentiating under the integral sign w.r.t. $a$):

$$\int_{-\infty}^{\infty} e^{-ax^2}\,dx = \sqrt{\frac{\pi}{a}}, \qquad \int_{-\infty}^{\infty} x^2 e^{-ax^2}\,dx = \frac{1}{2a}\sqrt{\frac{\pi}{a}}$$

- **Normalization** ($a=\lambda_1$): $\;C\sqrt{\pi/\lambda_1} = 1 \;\Rightarrow\; C = \sqrt{\lambda_1/\pi}$ — (1)
- **Variance**: $\;C\cdot\dfrac{1}{2\lambda_1}\sqrt{\pi/\lambda_1} = \sigma^2$ — (2)

Substitute (1) into (2); the two square-root terms multiply to exactly $1$, leaving:

$$\frac{1}{2\lambda_1} = \sigma^2 \;\;\Longrightarrow\;\; \lambda_1 = \frac{1}{2\sigma^2}, \qquad C = \sqrt{\frac{\lambda_1}{\pi}} = \frac{1}{\sqrt{2\pi\sigma^2}}$$

(and $\lambda_0 = \tfrac12\ln(2\pi\sigma^2) - 1$, from $C = e^{-(1+\lambda_0)}$ — not needed further, just closes the loop.)

Plugging back in:

$$p(x) = \frac{1}{\sqrt{2\pi\sigma^2}}\exp\!\left(-\frac{x^2}{2\sigma^2}\right) = \mathcal N(0,\sigma^2)$$

---

## 4. Proving it's the *global* max, not just a stationary point

Calculus of variations only certifies a stationary point. Global optimality follows cleanly from non-negativity of KL divergence (Gibbs' inequality): for **any** density $p$ with variance $\sigma^2$, and $g := \mathcal N(0,\sigma^2)$,

$$0 \le D_{KL}(p\|g) = \int p\ln\frac{p}{g}\,dx = -h(p) - \int p(x)\ln g(x)\,dx$$

- $D_{KL}(p\|g)\ge 0$: standard fact, holds for any two densities.
- $\ln g(x) = -\tfrac12\ln(2\pi\sigma^2) - x^2/(2\sigma^2)$ is **quadratic in $x$**, so $\int p(x)\ln g(x)\,dx$ depends only on $p$'s mean and variance — not its shape. Since $p$ and $g$ share mean $0$ and variance $\sigma^2$:

$$-\int p\ln g\,dx = \tfrac12\ln(2\pi\sigma^2) + \tfrac{\sigma^2}{2\sigma^2} = \tfrac12\ln(2\pi e\sigma^2) = h(g)$$

So the inequality above becomes $h(p) \le h(g)$, **for every** $p$ of variance $\sigma^2$, with equality iff $p=g$ a.e. $\blacksquare$

---

## 5. Result

$$h(g) = \frac12\ln(2\pi e\,\sigma^2)$$

- $\sigma^2$: the fixed variance (the "information budget").
- Larger $\sigma^2$ → larger entropy, but only logarithmically.

---

## Why it matters

This is the reason "make the (projected) representation distribution look Gaussian" is a valid proxy for "maximize information content / prevent collapse": under a fixed second moment, Gaussian is the *unique* shape achieving max entropy, so pushing toward it (while normalizing scale) pushes toward the max-information configuration for that scale.

Contrast with [variational autoencoder](../1_probabilistic_models/variational%20autoencoder.md): VAE's Gaussian target is a **per-sample** latent posterior, matched to a fixed prior so that sampling + decoding can generate new data — it's tied to a reconstruction/generation objective. The max-entropy Gaussian here is a **population-level**, generation-free fact: no decoder, no sampling, just "don't throw away information at a given scale."
