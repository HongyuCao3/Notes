# Notes

个人研究笔记库，用 GitHub 浏览、配合 AI 复习。逐篇论文笔记记在 Notion（原料层），这里只放能反复调用的想法和方法。整理规则见 [Notes 高阶 Insight 库：整理规范与执行清单](Notes%20高阶%20Insight%20库：整理规范与执行清单.md)。

## 从哪里开始

先看 [Insight Library/00 Index.md](Insight%20Library/00%20Index.md)：每张卡一行，加上一句话条目、待观察条目和删除记录。

## 目录

| 文件夹 | 放什么 |
| --- | --- |
| `Insight Library/` | 高阶想法：`Tools/` 放工具卡（一个可复用的定义、定理或技巧），`Bridges/` 放连接卡（两件看似无关的事为什么是一回事） |
| `Research Opportunities/` | 问题卡：还没人回答、值得调研的问题，每张带状态行 |
| `Idea Notes/` | 成形的研究想法，常由几张卡组合而成 |
| `Technical Notes/` | 数学与机器学习的概念基础 |
| `Research Workflow/` | 研究流程，按 L0 到 L4 分层，`Utils/` 里有选题用的 Leverage Principle |
| `Coding Notes/` | 工程与工具 |
| `Communication/` | 沟通方法 |

`Weekly Review/` 只保存在本地，不同步到 GitHub。

## 约定

- 链接用标准 Markdown 相对链接 `[名字](路径.md)`，不用 `[[双链]]`。
- 公式用 LaTeX：公式前写直觉，公式后逐个解释变量。
- 一张卡不超过一屏；AI 起草的卡片标「待核对」，对过原文后改为「已核对」。
- 旧笔记提炼完直接删除，不建归档文件夹；路径和删除前的 commit 记在 `00 Index.md` 的删除记录里，用 `git show <commit>:<路径>` 找回。
