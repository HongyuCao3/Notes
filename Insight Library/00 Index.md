# Insight Library — Index

> 规范见 [Notes 高阶 Insight 库：整理规范与执行清单](../Notes%20高阶%20Insight%20库：整理规范与执行清单.md)。每张卡一行；只记一句话的条目和待观察的条目也放在这里。

## 工具卡

| 卡片 | 一句话 | 状态 |
|---|---|---|
| [Decision Calibration](Tools/Decision%20Calibration.md) | 预测不必处处准，只需在它导致的每个决策区域里没有系统偏差 | 待核对（定义已对照原文） |
| [Constrained Objective as Minimax Game](Tools/Constrained%20Objective%20as%20Minimax%20Game.md) | 带约束的学习，可以拆成「乘子罚最违反的约束、模型只做普通训练」的交替博弈 | 待核对（数值已对照原文） |

## 连接卡

| 卡片 | 一句话 | 状态 |
|---|---|---|
| [Simulator as Sender, Decision-maker as Receiver](Bridges/Simulator%20as%20Sender%2C%20Decision-maker%20as%20Receiver.md) | 模拟器给决策者的信息，应该按决策来校准，而不是按逼真程度 | 猜想（Sim2Act 部分已确认） |
| [Uncertainty as Adversary](Bridges/Uncertainty%20as%20Adversary.md) | 一个机制无法从数据里辨识时，不去猜它，而是让模型在它最坏的可能下仍然表现好 | 猜想（起点偏差与 Sim2Act 部分已确认） |

## 一句话条目

推得快、或者只用在一两处的想法，一行一条。

| 条目 | 一句话 | 来源 |
|---|---|---|
| Regret Decomposition | 决策损失只取决于模型对最优行动和所选行动的估计误差，其他行动估得再离谱也不影响结果 | [Idea Note](../Idea%20Notes/Decsion%20Calibration.md) 里的三行推导 |
| Swap Regret from External Regret | 不交换后悔可以由一组只管外部后悔的学习器拼出来：按不同时间尺度排成树，取当前活跃学习器动作的平均；所需轮数只随行动数的对数增长 | [Dagan et al. 2023](https://arxiv.org/abs/2310.19786)。满足三项检验，下游有 Decision Calibration 卡里的 swap regret 保证、Idea Note 里「用反事实找 swap regret」，可升级为工具卡 |

## 待观察

目前只想到一处用途；出现第二处时升级为卡片。

| 条目 | 一句话 | 已知用途 | 等什么出现再升级 | 来源 |
|---|---|---|---|---|
| Causal Action Pruning | 一个行动值不值得保留，看它能不能改变下一状态的分布；作用相近的行动可以合并 | 行动数 $K$ 变小，强版本的决策校准就更便宜 | 第二个需要压缩行动空间的问题，比如给模拟器校准设计更粗的行动划分 | [Liu et al. 2025](https://arxiv.org/abs/2501.14543) |
| Tool Use as Information Acquisition | 只有自己推不出来时才去调用外部工具；多余的调用既浪费资源，也会削弱自身的推理 | 和「只去查会改变决策的证据」是同一个判断 | 工具卡 Decision-informed Information Acquisition 写好后，看能否写成连接卡 | [Wang et al. 2025](https://arxiv.org/abs/2506.00886)（初版标题 Toward a Theory of Agents as Tool-Use Decision-Makers） |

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
