# t-SNE: What You Can and Cannot Read

> Scope: correct interpretation of t-SNE maps — objective, perplexity, readable vs unreadable features, UMAP comparison, diagnostics.
> Source: deep-dive of TODO 1.1 (from 2026-08-01 review of [representation learning vs manifold learning](../2_concept_clarification/representation%20learning%20vs%20manifold%20learning.md)).
> Companion notes: [Metric Spaces](Functional%20Analysis/Metric%20Spaces.md), [Cosine Similarity as a Latent-Space Metric](../../../Research%20Opportunities/Cosine%20Similarity%20as%20a%20Latent-Space%20Metric.md).

---

## 0. Symbols

| Symbol | Type | Meaning |
|--------|------|---------|
| $x_i \in \mathbb{R}^D$ | vector | the $i$-th data point in the original high-dimensional space |
| $y_i \in \mathbb{R}^2$ | vector | its embedding coordinate on the 2D map |
| $p_{j\mid i}$ | probability | chance that point $i$ "picks" $j$ as a neighbor, under a Gaussian centered at $x_i$ |
| $\sigma_i$ | number | per-point Gaussian bandwidth; chosen separately for each $i$ |
| $p_{ij}$ | probability | symmetrized high-dim similarity, $p_{ij} = \frac{p_{j\mid i} + p_{i\mid j}}{2n}$ |
| $q_{ij}$ | probability | low-dim similarity, from a Student-t kernel on the map |
| $\mathrm{KL}(P \,\|\, Q)$ | number | the loss t-SNE minimizes |
| $\mathrm{Perp}$ | number | perplexity; the user-set effective neighborhood size |
| $H(P_i)$ | number | Shannon entropy of point $i$'s neighbor distribution |

---

## 1. The Objective: Matching Neighbor Distributions, Not Distances

- Core reframe: t-SNE never compares two distance matrices.
	- It compares two **probability distributions over neighbor choices**.
- Intuition for the high-dim side: stand at $x_i$, throw a Gaussian net of width $\sigma_i$, and ask "with what probability would I call $x_j$ my neighbor?"

$$p_{j\mid i} = \frac{\exp\!\big(-\|x_i - x_j\|^2 / 2\sigma_i^2\big)}{\sum_{k\neq i}\exp\!\big(-\|x_i - x_k\|^2 / 2\sigma_i^2\big)}$$

- Here $\|x_i - x_j\|$ is Euclidean distance in the original space; the denominator normalizes over all candidates $k$, making each row a probability distribution.
- Intuition for the low-dim side: the map answers the same question, using a heavy-tailed kernel instead.

$$q_{ij} = \frac{\big(1 + \|y_i - y_j\|^2\big)^{-1}}{\sum_{k\neq l}\big(1 + \|y_k - y_l\|^2\big)^{-1}}$$

- The Student-t tail $(1+d^2)^{-1}$ decays polynomially, letting moderately-far pairs sit very far apart on the map (the anti-crowding device).
- The loss matches the two distributions:

$$\mathcal{L} = \mathrm{KL}(P \,\|\, Q) = \sum_{i \neq j} p_{ij} \log \frac{p_{ij}}{q_{ij}}$$

- $P = (p_{ij})$ and $Q = (q_{ij})$ are the two neighbor distributions; the sum runs over all ordered pairs.

**Three structural facts that drive everything below:**

- **KL is not a metric.** It is asymmetric and violates the triangle inequality, failing two of the three axioms in [Metric Spaces](Functional%20Analysis/Metric%20Spaces.md) §1.
- **KL's asymmetry sets priorities.** A pair with large $p_{ij}$ but small $q_{ij}$ (true neighbors torn apart) costs a lot; a pair with small $p_{ij}$ but large-ish $q_{ij}$ costs little.
	- Consequence: local neighborhoods are protected; the arrangement of far-apart structure is left nearly unconstrained.
- **Both sides are normalized.** Only *relative* neighbor probabilities survive; absolute distances are destroyed before optimization even starts.

---

## 2. Perplexity Is a Neighborhood-Scale Dial

- Intuition: perplexity converts entropy into an "effective number of neighbors," and each $\sigma_i$ is tuned so every point sees that many.

$$\mathrm{Perp}(P_i) = 2^{H(P_i)}, \qquad H(P_i) = -\sum_j p_{j\mid i} \log_2 p_{j\mid i}$$

- $H(P_i)$ measures how spread-out point $i$'s neighbor distribution is; $2^{H}$ turns that spread into a count.
- The algorithm solves for $\sigma_i$ per point until $\mathrm{Perp}(P_i)$ hits the user's target.

**The consequence people miss — density is deliberately erased:**

- In a dense region, $\sigma_i$ shrinks; in a sparse region, $\sigma_i$ grows.
- Every point ends up with the same effective neighbor count, so dense and sparse clusters render at *similar apparent density* on the map.
- This adaptive bandwidth is exactly why cluster **size** and **spread** on the map carry no information (§4).

**Practical dial-reading:**

- Small perplexity → the map shows fine local fragments; may shatter one cluster into several.
- Large perplexity → more global arrangement enters the loss; may merge fine structure.
- There is no single correct value; run several (e.g., 5 / 30 / 100) and trust only features stable across them.

---

## 3. What You CAN Read

- **Cluster membership** of well-separated groups — if the same grouping survives across perplexities and random seeds.
- **Local neighbor identity**: within a small patch, "these points are each other's nearest neighbors" is the one thing the loss actively protects.
- **Topological motif**: smooth trajectory/loop vs discrete clumps.
	- This is the diagnostic used in [representation learning vs mainfold learning 2](../2_concept_clarification/representation%20learning%20vs%20mainfold%20learning%202.md) §4: smooth trajectories support the manifold assumption; discrete jumps suggest semantic/combinatorial structure.
- **Gross outliers** — cautiously, and only after checking they are not low-perplexity artifacts.

---

## 4. What You CANNOT Read

| Tempting reading | Why it is invalid |
|------------------|-------------------|
| "This cluster is bigger / more spread out" | Adaptive $\sigma_i$ equalizes apparent density; size on the map reflects the algorithm, not the data |
| "These two clusters are closer than those two" | Far-field pairs have tiny $p_{ij}$, so KL barely penalizes their placement; inter-cluster distances are nearly unconstrained |
| "The cluster is elongated / round" | Shape is a far-field property, same failure as distances |
| "This region is denser" | Density was erased by per-point bandwidth (§2) |
| "There are $k$ clusters" (at one setting) | t-SNE produces convincing clusters even from pure Gaussian noise at low perplexity |
| "The x-axis means something" | The loss depends only on pairwise $\|y_i - y_j\|$; the map is defined only up to rotation/reflection/translation |

- One-line summary of the whole table: **the map is a neighborhood diagram, not a scale drawing.**
- Category-error link: reading Euclidean distances off a map never trained to preserve them repeats the [Cosine Similarity as a Latent-Space Metric](../../../Research%20Opportunities/Cosine%20Similarity%20as%20a%20Latent-Space%20Metric.md) mistake — trusting a geometric quantity that no objective ever certified.

---

## 5. Comparison with UMAP

| Aspect | t-SNE | UMAP |
|--------|-------|------|
| Objective | $\mathrm{KL}(P \| Q)$ on neighbor distributions | cross-entropy on fuzzy simplicial-set (graph) memberships |
| Kernel / graph | Gaussian → Student-t | smooth kNN graph with local connectivity |
| Scale knob | perplexity | `n_neighbors` (+ `min_dist` for packing) |
| Local structure | protected | protected |
| Cluster size / inter-cluster distance | unreadable | **still unreadable** |
| Global arrangement | weak | somewhat better in practice |
| Speed | slower (Barnes-Hut / FIt-SNE help) | faster |

- The global-structure advantage of UMAP is largely attributable to **initialization**: UMAP defaults to spectral init, historic t-SNE defaulted to random init (Kobak & Linderman, 2021).
	- With PCA/spectral initialization, t-SNE recovers most of the gap.
- Bottom line: switching to UMAP does not license reading cluster sizes or distances; both are neighbor-graph methods, and neither preserves the metric.

---

## 6. Diagnostics: How to Validate a Reading

- **Stability sweep** (cheapest, do always): rerun across perplexities and seeds; report only invariant features.
- **Initialize with PCA** rather than random, so what little global arrangement exists is inherited from a method that does preserve large-scale variance.
- **Quantitative neighborhood metrics** when a claim matters:
	- $k$NN recall / trustworthiness–continuity: fraction of high-dim neighbors preserved on the map.
	- Shepard diagram (map distance vs original distance): reveals exactly where distance-reading breaks down.
- **Never cluster on the 2D map.** Test cluster claims by running the clustering algorithm (k-means, HDBSCAN) in the *original* space, then coloring the map with its labels.
- **Class-separation claims**: back them with a $k$NN classifier accuracy in the original space, not with visual gaps.
- **If a claim needs metric preservation** (relative distances, sizes): use PCA / classical MDS / Isomap for that claim, since their objectives actually optimize distance fidelity.

---

## 7. Correspondence with Earlier Notes

- **[Metric Spaces](Functional%20Analysis/Metric%20Spaces.md)**: "fix the ruler first" — t-SNE's ruler is a neighbor distribution, so only neighbor statements are licensed.
- **[representation learning vs mainfold learning 2](../2_concept_clarification/representation%20learning%20vs%20mainfold%20learning%202.md)**: the trajectory-vs-clump diagnostic (§3 here) is the correct use of t-SNE within that decision rule.
- **[Cosine Similarity as a Latent-Space Metric](../../../Research%20Opportunities/Cosine%20Similarity%20as%20a%20Latent-Space%20Metric.md)**: same unified failure mode — a geometric reading is valid only if some training objective certified that geometry.
- Forward link (TODO 1.2): Gromov–Hausdorff distance formalizes what "two spaces have the same metric structure" would even mean — the property t-SNE never targets.

---

## 8. Key Takeaways

- t-SNE minimizes $\mathrm{KL}(P\|Q)$ between neighbor distributions; it never sees, and never preserves, metric distance.
- Perplexity sets each point's effective neighbor count, which deliberately erases density — hence sizes and spreads on the map are meaningless.
- Readable: stable cluster membership, local neighbor identity, trajectory-vs-clump topology.
- Unreadable: cluster size, inter-cluster distance, shape, density, axis meaning, cluster counts at a single setting.
- UMAP changes the loss but not the license: still a neighborhood diagram.
- Validate with stability sweeps, high-dim clustering, and $k$NN metrics; use PCA/MDS/Isomap when the claim is genuinely metric.

---

## References

- van der Maaten & Hinton (2008). *Visualizing Data using t-SNE.* JMLR.
- Wattenberg, Viégas & Johnson (2016). *How to Use t-SNE Effectively.* Distill.
- Kobak & Berens (2019). *The art of using t-SNE for single-cell transcriptomics.* Nature Communications.
- Kobak & Linderman (2021). *Initialization is critical for preserving global data structure in both t-SNE and UMAP.* Nature Biotechnology.
- McInnes, Healy & Melville (2018). *UMAP: Uniform Manifold Approximation and Projection.*
