# Experiment Reading Protocol (Compression Method)

> Goal: compress every experiment into one sentence with fixed grammar, and the whole paper into one evidence tally.
> Used with the 🔬 Experiments section of [Paper Reading](../Paper%20Reading.md).

---

## 1. Sentence Grammar

**[Exp] varies [IV] and measures [DV]; result [direction/magnitude]; supports [sub-claim] as [evidence level]; alternative not ruled out: [X].**

| Slot | What to fill | Where to find it |
|---|---|---|
| Exp | Figure/table number or subsection title | Figures / tables |
| IV (independent variable) | What the authors changed (remove module / swap dataset / add perturbation) | Plot x-axis / table rows |
| DV (dependent variable) | What the authors measured | Plot y-axis / table columns |
| Direction/magnitude | One number or one trend — never the full table | Caption, first sentence of results paragraph |
| Sub-claim | Which part of the Central Claim this experiment serves | First sentence of results paragraph |
| Evidence level | Verified / Indirect / Untested / Needs-extra | My judgment |
| Alternative | The single most likely other cause; write "none obvious" if none | My judgment |

Example:
> Table 3 varies presence of module A and measures ImageNet-C accuracy; result −2.1% without A; supports "A is useful" as Indirect; alternative not ruled out: reduced parameter count.

---

## 2. Three Steps to Fill the Sentence

1. **Scan figures/tables, skip prose** (~10 min): fill the first half (Exp, IV, DV) for every figure/table.
2. **Read captions and the first sentence of each results paragraph**: fill direction/magnitude and sub-claim. What the authors say in that first sentence is the sub-claim they want you to believe.
3. **Only for experiments relevant to my question, go back to setup and appendix**: fill evidence level and alternative. Leave unrelated experiments blank and mark "not read closely".

---

## 3. Evidence Level Criteria

| Level | Condition |
|---|---|
| Verified | Fair comparison, metric matches claim, ablation changes one factor, stable across seeds or datasets |
| Indirect | Direction is consistent, but any item above is missing, or the result shows correlation rather than mechanism |
| Untested | Claimed by the authors, but no corresponding experiment |
| Needs-extra | To support this sub-claim, one would still need to run ___ (write it down) |

Five checks when deciding (flag only, do not elaborate):
- **Fairness**: same data split, same pretrained model, same training budget; is the baseline strong enough?
- **Metric–claim match**: "safer" measured only by accuracy, or "faster" measured only by parameter count, is insufficient.
- **Ablation isolation**: does removing the module also change parameter count, depth, or training procedure?
- **Stability**: multiple seeds, error bars, multiple datasets; is only the best run reported?
- **Alternative explanation**: besides the authors' interpretation, what else could produce the same result?

---

## 4. Self-Check

- Cannot fill "supports [sub-claim]" → the experiment's role in the argument is unclear; return to Central Claim and re-align.
- One experiment yields two sub-claims → the authors packed two arguments into one table; split into two sentences.
- After reading, fill the Evidence tally: ___ sub-claims → ___ Verified · ___ Indirect · ___ Untested · ___ Needs-extra.
  **The Untested column is the research gap.**

---

## 5. Depth by Purpose

| Purpose | Stop at |
|---|---|
| Quick grasp of contribution | Steps 1–2, leave evidence level blank |
| Judge credibility | All three steps + five checks |
| Reproduce | Three steps, plus appendix hyperparameters and training budget |
| Borrow experimental design | Record only the IV–DV–sub-claim triple |
| Find research gaps | Watch only the Untested / Needs-extra columns |
