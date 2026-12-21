# 把多个分布合成一个时，并集是正向 Kullback–Leibler（KL）散度的重心，交集是反向 KL 散度的重心

> 类型：连接卡（我的） · 状态：猜想（两个 KL 重心的式子是信息几何的标准结论；「权重平均 ≈ AND」未验证） · 涉及：[Posterior-Weighted Mixture Velocity](../Tools/Posterior-Weighted%20Mixture%20Velocity.md)、问题卡 [Knowledge Distillation as Function-Space Projection](../../Research%20Opportunities/Knowledge%20Distillation%20as%20Function-Space%20Projection.md) §4 · 来源：SuperDiff（ICLR 2025）；Diffusion Soup（ECCV 2024）；2026-12 调研对话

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
| AND（交集） | 反向，e-投影 | 几何平均 | product of experts；Diffusion Soup 声称权重平均近似于此 | mode seeking |

## 在哪里不成立

- 「权重平均 ≈ 几何平均」目前只有 Diffusion Soup 的论证，可能只在微调改动小、近似线性的区域成立
- SuperDiff 的 AND 定义为「在各模型下密度相等」，和乘积式交集不是同一个对象
- 各分布的支撑几乎不重叠时，几何平均接近零，交集为空，AND 没有意义

## 由此能做什么

- 猜想（待验证后可升级为标题）：参数平均更像在取交集，路由更像在取并集；所以合并适合「同时满足」，路由适合「各自覆盖」
- 候选方向：在二维 toy 上训练 2 到 4 个 flow 模型，比较参数平均后的样本更接近混合分布还是几何平均（用 KL 衡量）
- 可证伪预测：如果到 2027 年 1 月底，大多数设置下合并样本并不比混合分布更接近几何平均，猜想不成立
- 若成立，可以统一解释：安全合并、长短推理合并有效（交集型需求），多技能合并失败、路由胜过合并（并集型需求）
