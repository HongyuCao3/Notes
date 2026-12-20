# Insight Library — Index

> 规范见 [Notes 高阶 Insight 库：整理规范与执行清单](../Notes%20高阶%20Insight%20库：整理规范与执行清单.md)。每张卡一行；只记一句话的条目和待观察的条目也放在这里。

## 工具卡

| 卡片 | 一句话 | 状态 |
|---|---|---|
| [Decision Calibration](Tools/Decision%20Calibration.md) | 预测不必处处准，只需在它导致的每个决策区域里没有系统偏差 | 待核对（定义已对照原文） |
| [Constrained Objective as Minimax Game](Tools/Constrained%20Objective%20as%20Minimax%20Game.md) | 带约束的学习，可以拆成「乘子罚最违反的约束、模型只做普通训练」的交替博弈 | 素材包，一句话待确认 |

## 连接卡

（待写）

## 一句话条目

（待写）

## 待观察

（待写）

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
