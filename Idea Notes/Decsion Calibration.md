# Decision Calibration

## Task Definition
 - predictor as environment: $\hat{x}_{t+1}, \hat{r}_t = p(x_t, a_t; w_p)$
 - decision maker: $a_{t+1} = d(x_t; w_d) = arg\max_a \pi(a, x_t; w_d)$
 - utility function $v_i$
 - persuasion: maximize sender's utility function
 - calibration: minimize loss of conditional **estimation**

## Predictor Calibration
 - state bias: $x_{t+1} - \hat{x_{t+1}}$ 
 - reward bias: $\hat{r}_{t} - r_t$
 - $\hat{r}_{t+1} - r_{t+1} = p(\hat{x}_{t+1}, a_t;w_p) - r_{t+1}$

## Decision-maker Calibration
 - 直觉：用不完美的模型选行动，损失只来自两处：模型对真正最优行动估错了多少，以及对实际所选行动估错了多少。其他行动估得再离谱也不影响结果。（行动是离散的，argmax 不能相减，所以在效用层面拆分，而不是在行动层面相减。）
 - regret 拆分：
   $$U(a^*) - U(\hat a) = \big[U(a^*) - \hat U(a^*)\big] + \big[\hat U(a^*) - \hat U(\hat a)\big] + \big[\hat U(\hat a) - U(\hat a)\big]$$
   $$U(a^*) - U(\hat a) \le \big|U(a^*) - \hat U(a^*)\big| + \big|\hat U(\hat a) - U(\hat a)\big|$$
   - $U(a)$：行动 $a$ 的真实效用；序列决策中 $U(a) = \mathbb{E}[\sum_{k=t}^{T}\gamma^{k-t} r_{k+1} \mid s_t, a]$
   - $\hat U(a)$：模型（预测器 + 决策者）估计的效用，即把 $r, s$ 换成 $\hat r, \hat s$
   - $a^* = \arg\max_a U(a)$，$\hat a = \arg\max_a \hat U(a)$
   - 中间项 $\le 0$，因为按定义 $\hat a$ 是模型眼中最好的行动，所以可以丢掉


## Predictor Counterfactual
 - same action, slightly different feature, cause a different state or reward

## Decision-maker Counterfactual
 - same state, slightly different feature, cause a different action

## Combine with counterfactual
 - the decision-maker only explore limited scenarios (subset of worlds), we require in any possible worlds, the decision-maker do best
 - counterfactual to find swap regret
   - as perturbation