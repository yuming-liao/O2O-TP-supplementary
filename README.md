# O2O-TP-supplementary
Supplementary materials for the paper "O2O-TP: An Offline-to-Online Transformer-based Reinforcement Learning Approach for Portfolio Management"

This repository provides **supplementary materials** for the paper, including additional details that were requested during the peer review process. It is intended to clarify and provide transparency regarding our methods, experiments, and implementation.

## Parameter Details

We provide a detailed overview of the main parameters used in our experiments. All values correspond to the configurations reported in the paper.

### Model Parameters

| Parameter   | Value | Description                                 |
| ----------- | ----- | ------------------------------------------- |
| `embed_dim` | 128   | Dimension of token embeddings               |
| `n_layer`   | 5     | Number of transformer layers                |
| `n_head`    | 1     | Number of attention heads                   |
| `dropout`   | 0.1   | Dropout rate                                |
| `u`         | 40    | Context length (number of historical steps) |


### Training Parameters

| Parameter                     | Value                   | Description                                 |
| ----------------------------- | ----------------------- | ------------------------------------------- |
| `batch_size`                  | 64                      | Training batch size                         |
| `learning_rate`               | 1e-4                    | Actor learning rate                         |
| `critic_learning_rate`        | 1e-4                    | Critic learning rate                        |
| `weight_decay`                | 1e-4                    | Weight decay for optimizer                  |
| `warmup_steps`                | 10000                   | Number of warmup steps for learning rate    |
| `max_iters`                   | 10                      | Maximum offline / pretraining iterations    |
| `num_steps_per_iter`          | 4000                    | Steps per iteration                         |
| `max_online_iters`            | 10                      | Number of online fine-tuning iterations     |
| `num_updates_per_online_iter` | 1000                    | Updates per online iteration                |


### Dirichlet Actor Parameters
| Parameter        | Value     | Description                                    |
| ---------------- | --------- | ---------------------------------------------- |
| `dirichlet_tau`  | 50        | Temperature controlling exploration smoothness |
| `dirichlet_beta` | 1.0       | Dirichlet beta parameter                       |
| `entropy_coef`   | 0.0       | Entropy regularization coefficient             |


### Evaluation Parameters

| Parameter             | Value | Description                               |
| --------------------- | ----- | ----------------------------------------- |
| `eval_horizon`        | 40    | Number of steps to evaluate               |


