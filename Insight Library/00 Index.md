# Insight Library — Index

> 规范见 [Notes 高阶 Insight 库：整理规范与执行清单](../Notes%20高阶%20Insight%20库：整理规范与执行清单.md)。每张卡一行；只记一句话的条目和待观察的条目也放在这里。

## 工具卡

| 卡片 | 一句话 | 状态 |
|---|---|---|
| [Decision Calibration](Tools/Decision%20Calibration.md) | 预测不必处处准，只需在它导致的每个决策区域里没有系统偏差 | 待核对（定义已对照原文） |
| [Constrained Objective as Minimax Game](Tools/Constrained%20Objective%20as%20Minimax%20Game.md) | 带约束的学习，可以拆成「乘子罚最违反的约束、模型只做普通训练」的交替博弈 | 待核对（数值已对照原文） |
| [Posterior-Weighted Mixture Velocity](Tools/Posterior-Weighted%20Mixture%20Velocity.md) | 混合分布的速度场，等于各分量的速度场按「后验认领权重」加权平均，而不是按固定比例平均。 | 待核对（AI 起草 2026-12-20） |

## 连接卡

| 卡片 | 一句话 | 状态 |
|---|---|---|
| [Simulator as Sender, Decision-maker as Receiver](Bridges/Simulator%20as%20Sender%2C%20Decision-maker%20as%20Receiver.md) | 模拟器给决策者的信息，应该按决策来校准，而不是按逼真程度 | 猜想（Sim2Act 部分已确认） |
| [Uncertainty as Adversary](Bridges/Uncertainty%20as%20Adversary.md) | 一个机制无法从数据里辨识时，不去猜它，而是让模型在它最坏的可能下仍然表现好 | 猜想（起点偏差与 Sim2Act 部分已确认） |
| [Expert Router as Noisy-Sample Classifier](Bridges/Expert%20Router%20as%20Noisy-Sample%20Classifier.md) | 组合生成模型时的路由器，就是一个给带噪样本分类的分类器；训练路由器和「估计密度再套贝叶斯」求的是同一个后验。 | 已推导；时间步判据为猜想 |
| [OR and AND Composition as m- and e-Projections](Bridges/OR%20and%20AND%20Composition%20as%20m-%20and%20e-Projections.md) | 把多个分布合成一个时，并集是正向 Kullback–Leibler（KL）散度的重心，交集是反向 KL 散度的重心。权重合并近似交集、做不出并集（Diffusion Soup 2024；Du et al. 2023） | 已有工作 |
| [Merging Criterion as Decision Calibration](Bridges/Merging%20Criterion%20as%20Decision%20Calibration.md) | 参数改动的大小不等于功能上的重要性；合并标准应该按决策来校准，而不是按幅度。 | 猜想 |

## 一句话条目

推得快、或者只用在一两处的想法，一行一条。

| 条目 | 一句话 | 来源 |
|---|---|---|
| Regret Decomposition | 决策损失只取决于模型对最优行动和所选行动的估计误差，其他行动估得再离谱也不影响结果 | [Idea Note](../Idea%20Notes/Decsion%20Calibration.md) 里的三行推导 |
| Swap Regret from External Regret | 不交换后悔可以由一组只管外部后悔的学习器拼出来：按不同时间尺度排成树，取当前活跃学习器动作的平均；所需轮数只随行动数的对数增长 | [Dagan et al. 2023](https://arxiv.org/abs/2310.19786)。满足三项检验，下游有 Decision Calibration 卡里的 swap regret 保证、Idea Note 里「用反事实找 swap regret」，可升级为工具卡 |
| When to Merge | 合并的独特价值只有「推理成本等于单个模型」和「不需要原始数据」；数据能汇集、能部署多个模型时，路由通常更好。判断看四个约束：数据不能汇集、只能部署单模型、能力分阶段训练、需要事后增删能力 | 2026-12 调研对话；[Lotfi et al. 2026](https://arxiv.org/abs/2603.03535) |
| Train Separately, Merge Later | 联合训练会让不同奖励或数据互相冲突时，分领域训练专家再合并（工业界多用线性平均或 SLERP） | [Command A](https://arxiv.org/abs/2504.00698)；[Production Traffic to Post-Training](https://arxiv.org/abs/2609.01572) |
| RL Experts Merge Differently | RL 专家整体冲突更少（on-policy 数据使更新幅度小），但信号不在头部奇异方向，所以按幅度挑方向的合并方法会挑错 | [Ren et al., ICLR 2026](https://openreview.net/pdf/f1458d4f40c360f31107b8b2db70745659256d7f.pdf)；[ResMerge, EMNLP 2026](https://aclanthology.org/2026.emnlp-main.987/) |
| Checkpoint Averaging Predicts Annealing | 用恒定学习率训练的 checkpoint 做平均，能提前预测退火后的效果，省下退火算力 | [PMA, NeurIPS 2025](https://arxiv.org/abs/2505.12082) |

## 待观察

目前只想到一处用途；出现第二处时升级为卡片。

| 条目 | 一句话 | 已知用途 | 等什么出现再升级 | 来源 |
|---|---|---|---|---|
| Causal Action Pruning | 一个行动值不值得保留，看它能不能改变下一状态的分布；作用相近的行动可以合并 | 行动数 $K$ 变小，强版本的决策校准就更便宜 | 第二个需要压缩行动空间的问题，比如给模拟器校准设计更粗的行动划分 | [Liu et al. 2025](https://arxiv.org/abs/2501.14543) |
| Tool Use as Information Acquisition | 只有自己推不出来时才去调用外部工具；多余的调用既浪费资源，也会削弱自身的推理 | 和「只去查会改变决策的证据」是同一个判断 | 工具卡 Decision-informed Information Acquisition 写好后，看能否写成连接卡 | [Wang et al. 2025](https://arxiv.org/abs/2506.00886)（初版标题 Toward a Theory of Agents as Tool-Use Decision-Makers） |
| Timestep Division of Labor | 扩散模型早期时间步定结构、后期补细节，所以模型间的干扰随时间步变化 | 解释合并或 LoRA 融合为何要按时间步分配权重 | flow 合并 toy 实验里观察到时间步依赖 | [DeMe, CVPR 2025](https://arxiv.org/abs/2410.06664)；[K-LoRA, CVPR 2025](https://arxiv.org/abs/2502.18461) |
| Fine-tuning Transfer Across Base Versions | 微调增量能跨底座版本迁移，前提是 $m'_s - m_s \approx m'_t - m_t$；参数空间没对齐时失效 | 底座升级后免重训 | 第二个需要跨版本复用的问题 | [Param Δ, ICLR 2025](https://arxiv.org/abs/2504.21023)；[Lin et al., EMNLP 2025](https://arxiv.org/abs/2503.20110) |
| Heterogeneous Pooling Causes Negative Transfer | 动作空间、本体不同的数据直接混合训练，常导致负迁移而不是收益 | 解释为何机器人跨本体训练困难 | 真正进入机器人方向，或在别的领域看到同样现象 | [VLA scaling study](https://arxiv.org/abs/2602.09722)；[MergeVLA](https://arxiv.org/abs/2511.18810) |

## 删除记录

删除的笔记都能从 git 找回：`git show <commit>:"<路径>"`。

### 2026-12-05 · Paper Notes 第一步清理 · 删除前 commit `d2a288b`

| 原路径（`Paper Notes/` 下） | 去向 |
|---|---|
| `By Research Field/New Fields Start Up.md` | 移到 [Research Workflow/L0/New Fields Start Up](../Research%20Workflow/L0%20Knowledge%20Archiving%20%26%20External%20Contract%20Extraction%20Layer/New%20Fields%20Start%20Up.md) |
| `By Research Field/issue driven introduction.md` | 删除；已被 `Paper Writing Structure.md` 的 Introduction 部分取代 |
| `Reports Template.md` | 删除；四个部分并入 `Research Workflow/Utils/collaboration.md` 的「Presenting an Idea to Others」 |
| `By Research Field/Human AI Interaction/research theme.md` | 删除；研究方向列表，不是想法 |
| `By Technology/Large Language Model/SImulation & Digital Twin Research Gaps.md` | 删除；只有一个链接 |
| `By Research Field/Network/Large Language Models in Cybersecurity state-of-art.md` | 删除；「按标准框架分类计数找空白」并入 `Literature Selection Strategy.md` |
| `By Technology/.../Perceive, Reflect, and Plan ... without Instructions.md` | 删除；「先证明任务难」并入 `Paper Writing Structure.md` 的 Experiments |
| `By Technology/.../HoneyLLM.md` | 删除；写作方法已被 `Paper Writing Structure.md` 覆盖 |
| `By Technology/.../Large Language Models for Supply Chain Optimization.md` | 删除；未通过入库检验 |
| `By Technology/.../Finetuning/Mobile-LLaMa.md` | 删除；未通过入库检验，笔记未完成 |
| `By Technology/.../Finetuning/NEXT-MOL (ICLR 24 best paper).md` | 删除；未通过入库检验，笔记未完成 |
| `By Research Field/Human AI Interaction/Towards Dataset-scale ... Prompts.md` | 删除；未通过入库检验，笔记未完成 |
| `By Research Field/Counterfactual/Explainable Artificial Intelligence-Counterfactual ... Construction.md` | 删除；笔记只有骨架 |

### 2026-12-08 · 卡片 Decision Calibration 定稿 · 删除前 commit `d2a288b`

| 原路径 | 去向 |
|---|---|
| `Paper Notes/By Research Field/Decision Calibration/Calibrating Predictions to Decisions.md` | 删除；并入工具卡 Decision Calibration |
| `Technical Notes/Machine Learning/decision calibration and counterfactual.md` 的 Decision Calibration 一节 | 换成指向工具卡的链接；该节在 `d2a288b` 中是改正第 7 条之前的版本，改正后的内容已在卡片里 |

### 2026-12-19 · 卡片 Constrained Objective as Minimax Game 定稿 · 删除前 commit `011b4de`

| 原路径 | 去向 |
|---|---|
| `Paper Notes/By Research Field/Counterfactual/Achieving counterfactual fairness with imperfect structural causal model.md` | 删除；作为反例写进工具卡的「常见误读」 |

### 2026-12-19 · 连接卡 Simulator as Sender 定稿 · 删除前 commit `011b4de`

| 原路径 | 去向 |
|---|---|
| `Paper Notes/By Research Field/Decision Calibration/Brownian Bridge Augmented Surrogate Simulation and Injection Planning for Geological CO2 Storage.md` | 删除；Key Insights 和 Research Questions 并入连接卡；第 13 条的公式修正在 `011b4de` 中 |
| `Paper Notes/By Research Field/Decision Calibration/Persuasive Prediction via Decision Calibration.md` | 删除；定义并入工具卡 Decision Calibration，求解方法并入 Constrained Objective as Minimax Game，Key Insights 并入本连接卡 |

### 2026-12-19 · 连接卡 Uncertainty as Adversary 定稿 · 删除前 commit `011b4de`

| 原路径 | 去向 |
|---|---|
| `Paper Notes/By Research Field/Counterfactual/Adversarial Counterfactual Learning and Evaluation for Recommender System.md` | 删除；Key Insights 并入连接卡 |
| `Paper Notes/By Research Field/Unified Decision-making Framework.md` | 删除；鲁棒目标与扰动划分并入连接卡；综述的分类一搜就有，不单独保留 |

### 2026-12-19 · Paper Notes 清空 · 删除前 commit `011b4de`

| 原路径（`Paper Notes/By Research Field/Agent/` 下） | 去向 |
|---|---|
| `Action Space Reduction/From External to Swap Regret 2.0 An Efficient Reduction for Large Action Spaces.md` | 删除；写成一句话条目。原笔记 Key Insights 里「每个学习器的行动空间为 1」一句未经核实，没有采用 |
| `Action Space Reduction/Reducing Action Space for Deep Reinforcement Learning via Causal Effect Estimation.md` | 删除；写成待观察条目 |
| `Toward a Theory of Agents as Tool-Use Decision-Makers.md` | 删除；写成待观察条目 |

至此 `Paper Notes/` 已全部提炼完毕并移除。
