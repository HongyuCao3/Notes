# Notes 高阶 Insight 库：整理规范与执行清单

Dec 5, 2026 · @Hongyu Cao

## 目标与分工

两层分工：Notion 继续按篇记论文，是原料层；Notes 只收能反复调用的思想，是高阶 insight 库。目标不是记得更多，而是在需要灵感或深入理解时，能很快找到一个能重新推出来、能用到别处的想法。

| 层 | 放在哪 | 记什么 | 不记什么 | 多久看一次 |
| --- | --- | --- | --- | --- |
| 原料层 | Notion，一篇论文一页 | 论文的问题、方法、实验、出处，阅读时的随手记录 | 不要求提炼，不要求完整 | 需要查某篇时 |
| Insight 库 | Notes（GitHub 仓库），一个想法一张卡 | 去掉任务名词后仍成立、自己推一遍有门槛、至少能用在两处的思想 | 某篇论文的架构细节、实验设置、一搜就有的分类 | 每周回顾时，加上找选题时 |

打个比方：Notion 像仓库，东西都在，但要按货号去找；insight 库像工具墙，挂着的每件工具都知道用来干什么、什么时候不好用。

两层之间只有一个方向的流动：读完一篇，在 Notion 里过一遍入库检验，通过的才写成卡片进 Notes。卡片里链回 Notion 原页，Notion 页上也标出它产出了哪张卡。

这份规范同时处理两件事：今后怎么记（第 2 到 5 节），以及现有笔记怎么修正和整理（第 6 到 8 节）。

## 入库标准

一个想法要写成卡片，必须同时通过三项检验；只过一两项，就在索引里留一句话；一项都不过，不记。这三项借自 Leverage Principle 的杠杆维度，标准和选题时是同一套。

| 检验 | 问自己 | 通过的例子 | 不通过的例子 |
| --- | --- | --- | --- |
| 去名测试 | 去掉任务名词，这句话还成立吗？ | 「替身模型只需在每个决策区域内无偏」 | 「布朗桥编码器的结构」 |
| 重推成本 | 合上原文，自己从头推一遍，要超过一小时吗？ | 「带约束的目标 → 拉格朗日 → 极小极大 → Hedge 加 ERM」 | 「regret 的三行拆分」：推得快，记一句话加式子即可 |
| 下游数量 | 能说出至少两个会用到它的具体问题吗？ | 「约束写成极小极大」：校准、公平性、鲁棒训练 | 某篇论文特有的实验设置 |

判定顺序：

1. 先做去名测试。不过，就说明它属于那篇论文，留在 Notion。
2. 再估重推成本。成本低但很常用，进索引，写一句话加核心式子，不必写整张卡。
3. 最后数下游。说不出两个，先放进「待观察」，等第二个用处出现再升级为卡片。

两条补充规则：

- **自己的连接优先。** 你自己把两篇论文或两个领域连起来的想法，即使门槛不高，也直接写成连接卡。这类想法最容易丢，也最接近原创。
- **错误也是资产。** 一个曾经理解错、后来改正的地方，在卡片里留一行「常见误读」。下次读到类似内容时，它最能提醒你。

## 卡片类型与模板

只设三种卡片，区别在于它回答什么问题：工具卡回答「这个东西怎么用」，连接卡回答「这两件事为什么是一回事」，问题卡回答「这里还缺什么」。

| 类型 | 回答什么 | 来源 | 例子 |
| --- | --- | --- | --- |
| 工具卡 | 一个可复用的定义、定理、技巧怎么用 | 多半来自别人的论文 | decision calibration；约束写成极小极大 |
| 连接卡 | 两个看似无关的东西为什么是一回事 | 多半是你自己发现的 | 模拟器当发送方、决策者当接收方 |
| 问题卡 | 一个还没人回答、值得调研的问题 | 读论文或做项目时冒出来 | 替身模型要粗到什么程度还够用 |

问题卡沿用 `Research Opportunities/` 已有的约定：开头一个状态行，状态值为 等待调研 → 调研中 → 已立项 或 已否定。

### 工具卡模板

六个字段，结构和 Leverage Principle 原型表一致：每条都要写机制和失效条件。第 4、5 项最关键：没有它们，卡片只是摘抄。

```markdown
# <去名的一句话结论>

> 类型：工具卡 · 状态：已核对原文 / 待核对 · 来源：[Notion 原页](链接)

## 1. 一句话
不含任务名词的结论。

## 2. 直觉例子
一个日常例子或类比，先于公式。

## 3. 核心式子
一到两个式子，式子后逐个解释变量。

## 4. 触发信号
遇到什么样的问题时，应该想起它。

## 5. 失效条件
什么前提不成立时，它不能用。

## 6. 和我的问题的连接
它在我的哪个研究问题里用得上；链到相关的连接卡、问题卡。

## 常见误读（可选）
曾经理解错、后来改正的地方。
```

### 连接卡模板

```markdown
# <A> 就是 <B>

> 类型：连接卡 · 状态：猜想 / 已推导 · 涉及：[工具卡1](../Tools/工具卡1.md) [工具卡2](../Tools/工具卡2.md)

## 对应关系
| A 里的 | B 里的 |
| --- | --- |

## 为什么成立
机制，一到三句。

## 在哪里不成立
对应关系断开的地方。

## 由此能做什么
这个连接打开的一个具体问题，链到问题卡。
```

### 填好的示例：decision calibration 工具卡

**1. 一句话：** 预测器不必处处准确，只需在每个它所导致的决策区域内没有系统偏差。

**2. 直觉例子：** 降雨概率报 30% 还是 40%，对「带不带伞」可能没有区别。真正的问题是：在所有「预报让你没带伞」的日子里，预报是否系统性地低估了降雨。

**3. 核心式子：**

```latex
\mathbb{E}\big[\, Y - \hat p(X) \;\big|\; \delta(\hat p(X)) = a \,\big] = 0 \quad \text{for every action } a
```

其中 X 是输入，Y 是真实结果，p̂(X) 是预测，δ 是根据预测选行动的规则，a 是某个具体行动。

**4. 触发信号：** 模型的输出要拿去做选择，而且行动个数有限；或者有人问「模型要准到什么程度才够用」。

**5. 失效条件：** 决策规则本身在变（比如决策者会随预测调整策略），或者行动空间很大、几乎连续，此时按行动分区的检验会失去意义。

**6. 和我的问题的连接：** 证据稀缺时搭模拟器，用它判断替身模型是否已足够指导「先查什么」；见问题卡「替身模型要粗到什么程度还够用」。

## 目录结构与命名

新增一个顶层文件夹 `Insight Library/` 放工具卡和连接卡；问题卡继续放在已有的 `Research Opportunities/`；`Paper Notes/` 冻结，不再新增，逐篇笔记今后只记在 Notion。其余文件夹不动。

```text
Notes/
├── Insight Library/              ← 新增：高阶 insight 库
│   ├── 00 Index.md               ← 总索引：每张卡一行，加上「只记一句话」的条目和「待观察」区
│   ├── Tools/                    ← 工具卡
│   │   ├── Decision Calibration.md
│   │   └── Constrained Objective as Minimax Game.md
│   └── Bridges/                  ← 连接卡
│       └── Simulator as Sender, Decision-maker as Receiver.md
├── Research Opportunities/       ← 问题卡（沿用现有状态约定）
├── Idea Notes/                   ← 成形的研究想法（不变）
├── Technical Notes/              ← 数学与概念基础（不变，从 Index 链接过去）
├── Paper Notes/                  ← 冻结：只做压缩和迁移，不再新增
├── Research Workflow/            ← 不变（Leverage Principle 在这里）
└── Weekly Review/                ← 不变，加一个回顾步骤（见下一节）
```

| 现有文件夹 | 和 insight 库的关系 | 处理 |
| --- | --- | --- |
| `Technical Notes/` | 已经接近工具卡：概念、定理、直觉 | 不搬动；在 `00 Index.md` 里按主题链接过去 |
| `Idea Notes/` | 成形的研究想法，常常由几张卡组合而成 | 不搬动；每个想法底部列出它用到的卡片 |
| `Research Opportunities/` | 就是问题卡 | 不变；新问题卡按它的约定写 |
| `Paper Notes/` | 逐篇笔记，和 Notion 重复 | 冻结；按第 6、8 节压缩，有价值的部分提炼成卡片 |

命名规则：

- **文件名**：用概念名，英文，和现有 `Technical Notes/` 一致，比如 `Decision Calibration.md`。这样链接稳定，也方便搜索。
- **一级标题**：用去名的一句话结论，中文，比如「预测器只需在每个决策区域内无偏」。打开卡片第一眼看到的就是结论。
- **连接卡的文件名**：写成「A as B」，比如 `Simulator as Sender, Decision-maker as Receiver.md`。
- **顺手修掉的拼写**：现有的 `Decsion Calibration.md`、`Unified Deciision-making Framework.md`、`0_fundations` 都有拼写错误。用 `git mv` 改名，改完用 grep 搜一遍旧名字，把引用它的链接一并改掉。

## 日常流程

读完一篇花 5 分钟分流，每周回顾花 15 分钟维护。分流的顺序就是第 2 节的三项检验。

&#91;embedded content: 入库分流 · 3 项检验，4 种去处\]

大多数论文在第一项就停下，留在 Notion；「待观察」里的条目，等出现第二处用途再升级。

### 读完一篇之后（约 5 分钟）

1. 在 Notion 页底写一句去名的结论。写不出来，就停在这里。
2. 依次问重推成本和下游数量，按上图分流。
3. 要写卡片时，先自己写「一句话」和「触发信号」，再补其余字段。
4. 在 Notion 的「入库结果」字段里记下去处，并链接卡片。

### 周回顾时（约 15 分钟）

1. 看「待观察」区：本周有没有出现第二处用途？有就升级成卡片。
2. 随机翻两张旧卡，只看一级标题，试着说出触发信号和失效条件。说不出来，说明卡片要改。这一步是主动回忆，比重读更能加深理解。
3. 本周有没有两张卡被同一个问题同时用到？有就考虑写一张连接卡，这是新想法最常见的来源。
4. 问题卡：有没有新证据让状态往前走一格？

## 现有笔记的错误与待核实清单

下表来自对 decision calibration 相关五份笔记的通读，共 14 处。标「确定」的是笔记内部就能看出的错误；标「待核实」的需要对照原文 PDF（Zotero 里有）再改。最重要的是第 1 条：它影响你自己的研究表述，不只是笔误。

| # | 文件 | 位置 | 问题 | 建议改法 | 判断 |
| --- | --- | --- | --- | --- | --- |
| 1 | `Idea Notes/Decsion Calibration.md` | Decision-maker Calibration | 把两个行动相减，再拆成「train error + 另一项」。行动通常是离散的，argmax 不能相减，也不能逐项拆开 | 改成效用层面的 regret 拆分，见本节下方的推导 | 确定 |
| 2 | 同上 | Task Definition | 「calibration: minimize loss of conditional estimation」含义不清 | 改为「在每个决策区域内条件无偏」 | 建议 |
| 3 | 同上 | Predictor Calibration | 奖励偏差那一行里，预测器的输入写成了下一步的状态，和第一行的定义对不上 | 统一成用当前状态和行动预测下一步 | 待核实 |
| 4 | `Technical Notes/…/decision calibration and counterfactual.md` | l\_avg 定义 | 写了 Y 服从 p\_y，损失里却用了 Ŷ | 损失里改成 Y | 确定 |
| 5 | 同上 | Preliminary | 小写的 `\mathcal{y}` | 改成 `\mathcal{Y}` | 确定 |
| 6 | 同上 | 红字那一行 | 只写了 sup 表达式「推出」decision calibrated，缺了「小于等于 ε」的条件 | 补全不等式，并注明 softmax 松弛后的界 | 确定 |
| 7 | 同上 | 等价条件那一行 | 期望的下标，以及对哪些 i 和 a\_i 成立，没有写清 | 对照原文补全量词 | 待核实 |
| 8 | 同上 | Counterfactual 定义 | 对 λ 取 max 的方向，和下面三个 λ 的解释对不上；d(x, x') 和 g(x' − x) 像是重复项 | 对照反事实解释的原始文献重写 | 待核实 |
| 9 | `Paper Notes/…/Calibrating Predictions to Decisions.md` | 黄字那一句 | 「不存在线性分类器在不同区域增加损失」不准确 | 改为「找不到一个按行动划分区域的检验函数，能测出某个区域内的系统偏差」 | 建议 |
| 10 | `Paper Notes/…/Persuasive Prediction via Decision Calibration.md` | strict best response | 写成「选效用最小的行动」，式子也是 argmin。通常最优回应是效用最大 | 对照原文：如果论文里 v\_i 是损失，就注明；否则改成 argmax | 待核实，优先 |
| 11 | 同上 | decision calibration 的直觉、DecCE 下的说明 | 「receiver take action to ↓ receiver's utility」「the 3rd max ⇒ b↑ ⇒ v\_i↓」这两处逻辑不清 | 重写为「在接收方会选的每个行动上，预测都无偏」 | 建议 |
| 12 | 同上 | 多处期望下标 | `(x,y) \in D` | 改为 `(x,y) \sim D` | 确定 |
| 13 | `Paper Notes/…/Brownian Bridge … CO2 Storage.md` | Brownian generator 公式；decoder 损失 | 括号位置错，(1 − t/T) 应只乘 z\_0；`B_d(\hat{z})t)` 是笔误 | 改成下方给出的写法 | 确定 |
| 14 | `Paper Notes/…/Unified Deciision-making Framework.md` | 第一行链接；小标题 | 链接写成 `(标题)[url]`，顺序反了；「Adverbial Attack」应为 Adversarial；文件名拼错 | `[标题](url)`；改词；用 `git mv` 重命名 | 确定 |

**第 1 条的改法。** 直觉：用一个不完美的模型选行动，损失只来自两处：模型对真正最优行动估错了多少，以及对实际所选行动估错了多少。其他行动估得再离谱，也不影响结果。

```latex
U(a^*) - U(\hat a) = \big[U(a^*) - \hat U(a^*)\big] + \big[\hat U(a^*) - \hat U(\hat a)\big] + \big[\hat U(\hat a) - U(\hat a)\big]
```

```latex
U(a^*) - U(\hat a) \le \big|U(a^*) - \hat U(a^*)\big| + \big|\hat U(\hat a) - U(\hat a)\big|
```

其中 U(a) 是行动 a 的真实效用，Û(a) 是模型估计的效用，a\* 使 U 最大，â 使 Û 最大。中间那项不大于 0，因为按定义 â 是模型眼中最好的行动。序列决策的版本，把 U 换成从当前状态出发的期望累计回报即可。

**第 13 条的改法：**

```latex
\hat z_t = \Big(1 - \frac{t}{T}\Big) z_0 + \frac{t}{T} z_T, \qquad z_t \sim \mathcal{N}\!\Big(\hat z_t,\ \frac{t(T-t)}{T}\Big)
```

## 首批种子卡片

先写 10 张，其中 3 张高优先，它们直接支撑你当前的研究分支。标「你的」的是你自己发现的连接，是 insight 库里最接近原创的部分。

| 优先 | 卡片（文件名） | 类型 | 去名的一句话 | 来源 |
| --- | --- | --- | --- | --- |
| 高 | Decision Calibration | 工具卡 | 预测器只需在每个决策区域内无偏 | Calibrating Predictions to Decisions；第 3 节示例已写好 |
| 高 | Decision-informed Information Acquisition | 工具卡 | 只去查可能改变决策、且价值高于代价的证据 | [DIVA](https://arxiv.org/abs/2610.32181)；[CVD](https://arxiv.org/abs/2611.05814) |
| 高 | Simulator as Sender, Decision-maker as Receiver | 连接卡（你的） | 模拟器给决策者的信息，应该按决策来校准，而不是按逼真程度 | 你在 Brownian Bridge 笔记 Key Insights 里的观察；[Persuasive Prediction](https://arxiv.org/abs/2505.16141) |
| 中 | Constrained Objective as Minimax Game | 工具卡 | 带约束的学习目标，可以写成拉格朗日极小极大，再用 Hedge 对乘子、用 ERM 对模型交替求解 | Persuasive Prediction 的求解部分 |
| 中 | Three Sources of Decision Bias | 连接卡（你的） | 决策偏差来自状态抽象、评价方式和起始状态三处 | `Technical Notes/…/decision calibration and counterfactual.md` 后半部分 |
| 中 | Tipping Points as Cheap Value of Information | 连接卡（你的） | 敏感性分析里「哪个参数会翻转结论」，就是信息价值的粗略近似 | 你的项目经验；写成通用形式，不含项目细节 |
| 中 | 替身模型要粗到什么程度还够用 | 问题卡 | 替身只需决策校准，但「够用」的界还没人给出 | 放 `Research Opportunities/` |
| 中 | 模型在建时的信息价值 | 问题卡 | 要知道该查什么得先有模型，要有模型又得先查：怎么打破这个循环 | 放 `Research Opportunities/` |
| 低 | Regret Decomposition | 索引一句话 | 决策损失只取决于对最优行动和所选行动的估计误差 | 第 6 节的三行推导；推得快，不必写整张卡 |
| 低 | Objective Mismatch and Value-aware Model Learning | 索引一句话 | 模型越准不等于决策越好；按误差对价值的影响给误差加权 | [Wei and Lambert 综述](https://arxiv.org/abs/2310.06253)；Farahmand et al. 2017 |

相关的背景文献，写卡片时可以引用：

- [Robust Decision Making with Partially Calibrated Forecasts](https://arxiv.org/abs/2510.23471)（Kiyani、Hassani、Pappas、Roth）：理论侧的最新进展。
- [Sim2Act](https://arxiv.org/abs/2603.09053)：按决策影响对模拟器误差重新加权，和你 Idea Note 的方向最接近；作者待核实。
- Calibrating Predictions to Decisions（Zhao et al., NeurIPS 2021）：链接请从 Zotero 取，这里不凭记忆给出。

## 执行清单与边界规则

按顺序做，每步都能单独停下。前三步大约一个下午；第 4 步压缩旧笔记可以分散到之后几次周回顾里。

### 执行清单

- [ ] **0. 准备。** 先 `git pull` 拉取最新版本；在改动前提交一次，方便回退。
- [ ] **1. 建目录和索引。** 建 `Insight Library/Tools/`、`Insight Library/Bridges/` 和 `Insight Library/00 Index.md`。索引分四区：工具卡、连接卡、一句话条目、待观察；末尾按主题链接 `Technical Notes/`。
- [ ] **2. 修正错误。** 按第 6 节的清单：「确定」类直接改；「待核实」类先在 Zotero 里打开原文对照，再改。第 10 条优先。每改一处有启发的，在对应卡片的「常见误读」里记一行。
- [ ] **3. 写三张高优先卡片。** Decision Calibration、Decision-informed Information Acquisition、Simulator as Sender, Decision-maker as Receiver。第一张可以直接用第 3 节的示例。
- [ ] **4. 压缩 `Paper Notes/`。** 每篇过一遍入库检验：通过的部分写成卡片或一句话条目；提炼完的原笔记直接删除，在 `Insight Library/00 Index.md` 的「删除记录」里记下路径和删除前的 commit。
- [ ] **5. 重写 Idea Note。** 把 `Idea Notes/Decsion Calibration.md` 重命名并重写：用 regret 拆分替换行动相减，底部列出它用到的卡片。
- [ ] **6. 写剩下的种子卡片。** 第 7 节的中、低优先条目，两张问题卡按 `Research Opportunities/` 的约定写。
- [ ] **7. 接入回顾。** 在 `Weekly Review/` 的模板里加入第 5 节的周回顾步骤。
- [ ] **8. 改 Notion。** 在论文数据库里加两个字段：「入库结果」（卡片 / 一句话 / 待观察 / 不入库）和「产出卡片」（链接）。

### 边界规则

- **先核对，再修改。** 待核实的条目不凭 AI 的判断直接改；对照原文后再动。
- **删除靠 git 兜底。** 旧笔记提炼完直接删除，不建 `_archive/`：归档文件夹会一直出现在 AI 和 GitHub 浏览的范围里，而 git 历史本来就能找回。每次删除在 `00 Index.md` 的「删除记录」里记下路径和删除前的 commit，找回时用 `git show <commit>:<路径>`。改名用 `git mv`，改完检查链接。
- **AI 起草要标状态。** Claude 写的卡片状态标「待核对」，你对过原文后改为「已核对」。
- **先自己写，再让 AI 补。** 写卡前先自己写出「一句话」和「触发信号」，再让 AI 补其余字段。顺序反了，卡片会变成 AI 的理解，而不是你的；这和 Quick Card「先直觉、后 AI」是同一条规则。
- **一张卡不超过一屏。** 写不下说明它包含了不止一个想法，应拆成两张。
- **链接用标准 Markdown。** 写 `[名字](相对路径.md)`，不用 `[[双链]]`：GitHub 不渲染双链。
- **公式用 LaTeX。** 公式前写直觉，公式后逐个解释变量，不用 Unicode 拼公式。
- **不写合作项目的内容。** 合作项目要求出结果前不在项目外讨论；卡片里只写从中抽出的通用想法，不写作物、数字或人名。如果 Notes 仓库同步到公开的 GitHub，这一条尤其要紧。
