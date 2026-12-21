# 把多个分布合成一个时，并集是正向 Kullback–Leibler（KL）散度的重心，交集是反向 KL 散度的重心

> 类型：连接卡（我的） · 状态：已有工作（两个 KL 重心是信息几何的标准结论；「权重平均 ≈ AND」已由 Diffusion Soup 用泰勒展开推出；「score 组合做不出 OR」见 Du et al. 2023） · 涉及：[Posterior-Weighted Mixture Velocity](../Tools/Posterior-Weighted%20Mixture%20Velocity.md)、问题卡 [Knowledge Distillation as Function-Space Projection](../../Research%20Opportunities/Knowledge%20Distillation%20as%20Function-Space%20Projection.md) §4 · 来源：SuperDiff（ICLR 2025）；[Diffusion Soup](https://arxiv.org/abs/2406.08431)（ECCV 2024）；[Du et al., Reduce, Reuse, Recycle](https://arxiv.org/abs/2302.11552)（ICML 2023）；[Golatkar et al., Training Data Protection with Compositional Diffusion Models](https://arxiv.org/abs/2308.01937)（2023）；2026-12 调研对话

## 一句话

把多个分布合成一个时，并集（OR）是正向 Kullback–Leibler（KL）散度的重心，交集（AND）是反向 KL 散度的重心。这里的「重心」指到所有专家分布的加权散度之和最小的那个分布。

两个方向的结果不同，是因为 KL 散度只严厉惩罚一种错误：

- 正向 $\mathrm{KL}(p_k \,\|\, q)$ 按专家 $p_k$ 的样本求平均。专家有样本而 $q$ 不覆盖的地方，代价趋于无穷。所以 $q$ 必须盖住每个专家的全部区域，结果是并集。
- 反向 $\mathrm{KL}(q \,\|\, p_k)$ 按 $q$ 自己的样本求平均。$q$ 生成了专家认为不可能的样本时，代价趋于无穷。所以 $q$ 只能留在每个专家都认可的区域，结果是交集。

打个比方：正向像「谁的客人都不能漏请」，名单只会越拉越长；反向像「请的人必须每位主人都同意」，名单只剩共同认识的人。

## 触发信号

- 要组合多个模型，但没说清目标是「覆盖所有专家的能力」还是「同时满足所有约束」
- 看到合并在一类任务上有效、在另一类任务上失败（例如安全合并有效，多技能 VLA 合并失败）
- 遇到正向 KL 与反向 KL 的选择：蒸馏、变分推断、mode covering 与 mode seeking

## 核心式子

直觉：正向 KL 惩罚「漏掉」任何一个分布的样本，所以结果要把所有分布都盖住；反向 KL 惩罚「生成」任何一个分布不认可的样本，所以结果只留下大家都认可的部分。

$$
\arg\min_q \sum_k \pi_k\, \mathrm{KL}(p_k \,\|\, q) = \sum_k \pi_k\, p_k
\qquad
\arg\min_q \sum_k \pi_k\, \mathrm{KL}(q \,\|\, p_k) \;\propto\; \prod_k p_k^{\pi_k}
$$

- $p_k$：第 $k$ 个专家的分布；$\pi_k$：权重，和为 1；$q$：合并后的分布
- 左边是 m-投影，结果是混合分布（OR）；右边是 e-投影，结果是归一化的几何平均（AND）

## 对应关系

| 组合目标 | KL 方向 | 结果分布 | 已知实现 | 行为 |
| --- | --- | --- | --- | --- |
| OR（并集） | 正向，m-投影 | 混合 | DDM、SuperDiff-OR、路由 | mode covering |
| AND（交集） | 反向，e-投影 | 几何平均 | product of experts；权重平均（Diffusion Soup 用泰勒展开推出） | mode seeking |

## 在哪里不成立

- 「权重平均 ≈ 几何平均」依赖线性化，只在从同一底座微调、改动小的区域成立
- SuperDiff 的 AND 定义为「在各模型下密度相等」，和乘积式交集不是同一个对象
- 各分布的支撑几乎不重叠时，几何平均接近零，交集为空，AND 没有意义

## 已有工作（2026-12-20 新意检索）

两步推理「权重平均 ≈ 输出平均 ≈ 几何平均」已经有人做完，不能作为新贡献：

- Diffusion Soup（ECCV 2024）：用泰勒展开说明，从同一底座微调的模型做权重平均，近似从几何平均中采样；联合训练的单体模型则从算术平均中采样
- Du et al.（ICML 2023）：score 可以相加得到乘积，但不能相加得到混合；混合需要能给出概率的模型
- Golatkar et al.（2023）：混合的 score 需要一个分类器做模型选择；各分量在分布上接近时，可以用 score 的朴素平均代替分类器

所以「合并 ≈ AND、路由 ≈ OR」是两篇已有结果的直接推论，以及「高噪声时平均就够」的直觉也已被用过。

## 由此能做什么

- 作为背景知识：解释合并在交集型需求上有效（安全合并、长短推理），在覆盖型需求上失败（多技能合并、路由胜过合并）
- 剩下较薄的角度：线性化在扩散或 flow 模型的哪个时间步、哪一层先失效（问题价值偏低）

## 常见误读

- 2026-12 曾以为「权重合并 ≈ 取交集、做不出并集」是新观点，并据此规划了一个研究方向；查新后发现 Diffusion Soup（2024）和 Du et al.（2023）已经覆盖。教训：从已有论文的一句「声称」出发的推论，先查原文和它的前作，再估新意
