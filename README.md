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

We evaluate performance using both return and risk-adjusted measures to comprehensively assess portfolio strategies:

  Cumulative Wealth (CW): measures overall capital growth over the investment horizon.
  
  Annualized Percentage Yield (APY): captures annualized returns.
  
  Certainty Equivalent Return (CER): quantifies risk-adjusted return based on investors’ risk preferences.
  
  Annualized Sharpe Ratio (ASR): evaluates return relative to volatility, reflecting risk-adjusted performance.
  
  Sortino Ratio (SoR): assesses downside-risk-adjusted return, focusing on negative deviations.
  
  Calmar Ratio (CR): compares returns relative to maximum drawdown, highlighting performance under extreme losses.
  
  Maximum Drawdown (MD): measures peak-to-trough loss, indicating potential worst-case capital decline.
  
  Annualized Volatility (AVO): captures overall risk exposure of the portfolio.

Together, these metrics provide a holistic view of profitability, risk management, and strategy robustness across different market conditions.


