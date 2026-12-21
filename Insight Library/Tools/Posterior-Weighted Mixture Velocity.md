# 混合分布的速度场，等于各分量的速度场按「后验认领权重」加权平均，而不是按固定比例平均

> 类型：工具卡 · 状态：待核对（AI 起草，2026-12-20；式子是标准推导，经验部分未对照原文） · 来源：[Decentralized Diffusion Models](https://arxiv.org/abs/2501.05450)（CVPR 2025）；[SuperDiff](https://arxiv.org/abs/2412.17762)（ICLR 2025）；2026-12 关于 model merging 的调研对话

## 1. 一句话

混合分布的速度场，等于各分量的速度场按「后验认领权重」加权平均，而不是按固定比例平均。

## 2. 直觉例子

一个模型只会画猫，一个只会画狗。生成走到一半时，如果当前的模糊图像已经更像猫，就应该主要听猫模型的；如果固定各听一半，最后容易画出一个四不像。刚开始全是噪声时，看不出像谁，各听一半也没关系。

## 3. 核心式子

直觉：连续性方程对「通量」（密度乘速度）是线性的，所以混合分布的通量就是各分量通量之和；再除以混合密度，就得到按后验加权的速度。

$$
u_t^{\text{mix}}(x) = \sum_{k=1}^{K} w_k(x,t)\, u_t^{(k)}(x),
\qquad
w_k(x,t) = \frac{\pi_k\, p_t^{(k)}(x)}{\sum_{j} \pi_j\, p_t^{(j)}(x)}
$$

- $u_t^{(k)}(x)$：第 $k$ 个模型在时刻 $t$、位置 $x$ 给出的速度
- $p_t^{(k)}(x)$：第 $k$ 个模型在时刻 $t$ 的边缘密度
- $\pi_k$：第 $k$ 个分量在混合中的先验占比
- $w_k(x,t)$：专家 $k$ 对点 $x$ 的后验「认领权重」，即 $P(k \mid x_t = x)$

## 4. 触发信号

- 要把几个独立训练的扩散 / flow 模型组合起来，覆盖各自的数据
- 设计 MoE 或 router，而路由对象是带噪的中间状态
- 推理时需要知道「当前样本来自哪个子分布」，和 classifier guidance 是同一类问题

## 5. 失效条件

- 目标是交集（AND）而不是并集：这时目标分布是几何平均，速度场不是这个形式，见连接卡 [OR and AND Composition as m- and e-Projections](../Bridges/OR%20and%20AND%20Composition%20as%20m-%20and%20e-Projections.md)
- 各专家的加噪过程不一致（噪声调度、时间约定、预测目标不同）：速度不在同一坐标里，要先换算到同一个速度空间
- 后验 $w_k$ 估不准：高噪声时近似均匀，影响小；低噪声时认错专家会直接走偏
- 学到的速度场本身只是真实边缘速度场的近似，式子随之只是近似

## 6. 和我的问题的连接

- 后验 $w_k$ 有多少信息量，就是 $I(k; x_t)$，它给出路由收益的上界，见 [information_theory_for_routing_mechanisms](../../Technical%20Notes/Machine%20Learning/3_framework_applicability/information_theory_for_routing_mechanisms.md)
- 连接卡 [Expert Router as Noisy-Sample Classifier](../Bridges/Expert%20Router%20as%20Noisy-Sample%20Classifier.md)：DDM 和 SuperDiff 估计的是同一个 $w_k$

## 常见误读

- 把 DDM（训练 router）和 SuperDiff（估计密度）当成两种不同思路。两者逼近的是同一个后验，只是估计方式不同。
