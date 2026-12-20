# Decision Calibration and Counterfactual

## Decision Calibration

定义、定理和失效条件已提炼为工具卡 [Decision Calibration](../../Insight%20Library/Tools/Decision%20Calibration.md)。原推导见删除记录。


## Counterfactual

### Defination
 - $arg\min_{x' \in \mathcal{X}_a} \max_{\lambda_1, \lambda_2,\lambda_3} \lambda_1(f(x')- y')^2 + \lambda_2 g(x'-x) + \lambda_3 l(x'; \mathcal{X})+d(x, x')$
   - $\lambda_1$: should have target prediction value
   - $\lambda_2$ data points should be sparse
   - $\lambda_3$ generated data should be in 

## Solution

### Current Decision Bias
 - state abstraction bias: loss of information
   - from dataset bias
   - predictor may filter important feature in original state
   - representation misalignment (embedding not for decision)
 - evaluation bias: reward based benchmark, change to fairness risk-awareness, causal coherence
 - start state bias:
   - current method, the train and test trajectory start state is a fixed set
   - given a decision maker, we expect it to perform well what ever the start point is
   - use counterfactual to find the smallest change of start state to vary the action to minimize the reward to simulate uncertain real-world scenarios, the decision-maker to maximize under the smallest effect to maintain robustness.
   - or just select the $\delta$ neighbor in manifold space to check the robustness

### Method
 - counterfactual can be used to find trajectory that minimize the decision maker's utility, the decision maker try to increase average utility
 - counterfactual as perspective? under any perspective the decision will not regret
 - counterfactual swap any step will not generate better results?
 - $\sum_{a'\in \mathcal{A}}max(v(a') - v(\delta(\hat{x})), 0)$
 - $max_{\mathcal{D}}min_{a'} 2v(D) - v(a')$