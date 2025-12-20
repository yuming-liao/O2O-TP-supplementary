# O2O-TP-supplementary
Supplementary materials for the paper "O2O-TP: An Offline-to-Online Transformer-based Reinforcement Learning Approach for Portfolio Management"

This repository provides **supplementary materials** for the paper, including additional details that were requested during the peer review process. It is intended to clarify and provide transparency regarding our methods, experiments, and implementation.

## Parameter Details

We provide a detailed overview of the main parameters used in our experiments. All values correspond to the configurations reported in the paper.

### Model Parameters

| Parameter             | Value / Options        | Description                                 |
| --------------------- | ---------------------- | ------------------------------------------- |
| `embed_dim`           | 128                    | Dimension of token embeddings               |
| `n_layer`             | 5                      | Number of transformer layers                |
| `n_head`              | 1                      | Number of attention heads                   |
| `dropout`             | 0.1                    | Dropout rate                                |
| `activation_function` | relu (`relu` / `tanh`) | Activation function in transformer layers   |
| `u`                   | 40                     | Context length (number of historical steps) |



### Training Parameters

| Parameter              | Value / Options                                                | Description                              |
| ---------------------- | -------------------------------------------------------------- | ---------------------------------------- |
| `dataset`              | hightech (`hightech` / `dow` / `ndx` / `mdax` )                | Dataset used for training                |
| `batch_size`           | 64                                                             | Training batch size                      |
| `learning_rate`        | 1e-4                                                           | Actor learning rate                      |
| `critic_learning_rate` | 1e-4                                                           | Critic learning rate                     |
| `weight_decay`         | 1e-4                                                           | Weight decay for optimizer               |
| `warmup_steps`         | 10000                                                          | Number of warmup steps for learning rate |
| `max_iters`            | 10                                                             | Maximum offline / pretraining iterations |
| `num_steps_per_iter`   | 4000                                                           | Steps per iteration                      |
| `replay_size`          | 1000                                                           | Replay buffer size                       |
| `epsilon`              | 0.1                                                            | Epsilon for exploration / online noise   |



### Dirichlet Actor Parameters
| Parameter          | Value / Options                  | Description                                    |
| ------------------ | -------------------------------- | ---------------------------------------------- |
| `loss_mode`        | dirichlet (`dirichlet` / `mse`)  | Loss function mode for Dirichlet actor         |
| `dirichlet_tau`    | 50                               | Temperature controlling exploration smoothness |
| `dirichlet_beta`   | 1.0                              | Dirichlet beta parameter                       |
| `entropy_coef`     | 0.0                              | Entropy regularization coefficient             |
| `stoch_strategy`   | dirichlet (`none` / `dirichlet`) | Stochastic strategy for action sampling        |
| `dirichlet_alpha`  | 20.0                             | Concentration parameter ((\alpha_\theta))      |
| `dirichlet_mix`    | 0.0                              | Mixing ratio for Dirichlet distribution        |
| `dirichlet_center` | pred (`pred` / `uniform`)        | Centering strategy for Dirichlet               |


### Online Fine-tuning
| Parameter                     | Value / Options | Description                                                                                                                                             |
| ----------------------------- | --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `replay_size`                 | 1000            | Maximum number of samples stored in the replay buffer. Historical state, action, reward, and next-state trajectories are saved here for online updates. |
| `aw_beta`                     | 1.0             | Weighting factor for importance sampling or prioritized updates within the replay buffer.                                                               |
| `num_updates_per_online_iter` | 300             | Number of gradient updates performed per online iteration, sampling from the replay buffer.                                                             |
| `rollout_horizon`             | 40              | Number of steps per rollout window used to collect trajectories into the buffer.                                                                        |
| `trade_stride`                | 20              | Sliding step for moving the rollout window when adding new trajectories to the buffer.                                                                  |



### Evaluation Parameters

| Parameter             | Value / Options             | Description                               |
| --------------------- | --------------------------- | ----------------------------------------- |
| `eval_horizon`        | 40                          | Number of steps to evaluate               |
| `eval_stoch_strategy` | none (`none` / `dirichlet`) | Stochastic strategy during evaluation     |
| `device`              | cuda (`cuda` / `cpu`)       | Device used for evaluation                |
| `log_to_tb`           | True (`True` / `False`)     | Enable TensorBoard logging                |

## Metric Rationale

## Metric Rationale

We evaluate portfolio performance using both return and risk-adjusted measures to provide a comprehensive assessment of strategy effectiveness. These metrics capture different aspects of profitability, risk, and robustness across varying market conditions:

* **Cumulative Wealth (CW):** Measures the overall capital growth from the start to the end of the investment horizon, providing a straightforward view of total gains.

* **Annualized Percentage Yield (APY):** Calculates annualized returns, allowing comparison of performance across strategies or time periods with different lengths.

* **Certainty Equivalent Return (CER):** Quantifies the risk-adjusted return considering investors’ risk preferences, representing the guaranteed return an investor would accept instead of taking on risky assets.

* **Annualized Sharpe Ratio (ASR):** Evaluates returns relative to total portfolio volatility, indicating how well a strategy compensates for the risk taken.

* **Sortino Ratio (SoR):** Focuses specifically on downside risk, measuring return relative to harmful deviations below a target, which is more informative for risk-averse investors.

* **Calmar Ratio (CR):** Compares average annual returns to the maximum drawdown, highlighting strategy performance under extreme market losses.

* **Maximum Drawdown (MD):** Captures the largest peak-to-trough loss, showing the worst-case capital decline and risk exposure.

* **Annualized Volatility (AVO):** Measures the overall variability of portfolio returns, reflecting the general riskiness of the strategy.

Together, these metrics provide a holistic perspective, balancing absolute performance with various dimensions of risk, and helping to understand how strategies perform under normal and stressed market conditions.



