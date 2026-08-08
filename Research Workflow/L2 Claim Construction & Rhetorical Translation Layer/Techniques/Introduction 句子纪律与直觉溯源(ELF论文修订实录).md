# Introduction 句子纪律与直觉溯源（ELF 论文修订实录, 2026-07）

来源：ELF 长程生成论文 introduction 逐段修订会话。每条规则都附当场被采纳的改前/改后实例，比抽象规则更可复用。对应 skill：`claude-skill/neurips-write/references/sentence_discipline.md`。

## 规则一：每句最多一个逻辑动作

一句话只允许一个转折（however/yet）或一个推进（therefore/新声明）。"证据→排除路线""让步→缺失→后果"这类链条必须断句。并列列举（"closed off on two fronts: A, and B"）不算多动作。

> 改前：They are strong single-shot block generators, yet nothing in the base model distinguishes a committed past from an open future or reaches past the fixed training window, so it is confined to short outputs.
>
> 改后：They are strong single-shot block generators. Yet nothing in the base model distinguishes a committed past from an open future, and nothing reaches past the fixed training window. Both gaps confine it to short outputs.

诊断方法：修订时逐句数动作。原第一段六句携带九个动作，改后九句各一个动作。

## 规则二：引言零前向引用

引言不得引用实验节与附录——文献批驳段落里指向自有实验的引用也不行，指向紧邻章节的"formalized in Section 2.1"路标也不行。依赖自有实验的经验声明降格为概念直觉，证据由实验节自己承担。同页 teaser 图的引用允许。

> 改前：However, at a matched budget such digests leave the long-horizon degeneration uncured or make it worse (Section 4.3).
>
> 改后：However, such a digest is judged by how well it preserves the lost content, while nothing guarantees that the frozen model can act on what it preserves.

## 规则三：研究问句去脚手架

删除 "This issue seeks to answer:" / "The X challenge seeks to answer:"，问句直接独立成句。问句只能使用此前已引入的概念——"不训练""无质量损失"这类验收标准若尚未讨论过训练与质量，不得出现在问句里。

## 规则四：方案自然登场

禁止 "We reconcile / We propose" 冷启动。两个被采纳的引出模式：其一，任务内生式——"Continuation itself suggests the remedy: ... A sliding window realizes this intuition: ..."；其二，先例迁移式（第四段职能）——真实文献先例（带引文）→ 为何适用于本设定 → "This yields <概念名>: ..."。实例引文：Transformer-XL（分段递归）、StreamingLLM（冻结模型免训练滑窗流式生成）。

## 规则五：指代纪律

"the two""such methods" 的先行词必须在本句或紧邻前句内，否则显式点名。（案例：第二段 the two 的先行词隔了三句，直接重写消灭指代。）

## 规则六：元话语黑名单

"our first design concept"（改为 This yields X）、图注开头 "The pathology this paper addresses."、"This issue seeks to answer:"。

## 规则七：缩写首现展开

照原论文自己的惯例：正文首现写全称加括注缩写（Embedded Language Flows (ELF)），此后全文用缩写。查证方法：直接读原论文摘要的自称句式。

## 规则八：术语与学界语义审核

对每个占用学界定义的词（案例：autoregressive）逐处分类：指称真实对象（他人工作、缺失的接口）保留；自我声称模型类别的替换为过程级描述（block-autoregressive → block-sequential）。替换用精确匹配加唯一性断言执行，并扫表格行标签、节标题、图注、checklist。

## 规则九：图注只述现象

Teaser 图注不载数值（重复率、位置、参数量、窗口长度都归正文），不用元话语开场。另注意 AAAI 双栏下引言开头声明的 [t] 浮动图会浮到摘要上方——把声明移到首次引用它的段落之后。

## 规则十：贡献列表校准

不设 problem formulation 贡献条目（问题命名与病理量化由引言正文承担）；声明落到具体骨干（the frozen ELF、three ELF scales）避免过度泛化；每条"是什么"一句、"达成什么"一句。

## 摘要压缩配方（120 词）

删减顺序：宣告句（Two issues stand in the way）→ 二级结果细节（halving repetition、no quality collapse 保一个最强声明即可）→ 探针细节并入结论句。不可删：概念名（术语链锚点）、核心能力词（block-sequential）、"唯一"声明的校准限定词（budget-matched）、机制收束句。摘要术语必须与引言、贡献列表同链，不造摘要专用同义词。
