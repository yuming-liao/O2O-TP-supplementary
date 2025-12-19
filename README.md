# O2O-TP-supplementary
Supplementary materials for the paper "O2O-TP: An Offline-to-Online Transformer-based Reinforcement Learning Approach for Portfolio Management"

This repository provides **supplementary materials** for the paper, including additional details that were requested during the peer review process. It is intended to clarify and provide transparency regarding our methods, experiments, and implementation.

## Parameter Details

We provide a detailed overview of the main parameters used in our experiments. All values correspond to the configurations reported in the paper.

### Model Parameters

| Parameter             | Value        | Description                                      |
|-----------------------|-------------|-------------------------------------------------|
| `K`                   | 20          | Context length (number of historical steps)     |
| `embed_dim`           | 128         | Dimension of token embeddings                   |
| `n_layer`             | 5           | Number of transformer layers                    |
| `n_head`              | 1           | Number of attention heads                        |
| `activation`          | ReLU        | Activation function in transformer layers      |
| `dropout`             | 0.1         | Dropout rate                                   |

### Training Parameters

| Parameter             | Value        | Description                                      |
|-----------------------|-------------|-------------------------------------------------|
| `batch_size`          | 128         | Training batch size                             |
| `learning_rate`       | 6e-5        | Initial learning rate                           |
| `weight_decay`        | 1e-4        | Weight decay for optimizer                      |
| `warmup_steps`        | 400         | Number of warmup steps for learning rate       |
| `max_pretrain_iters`  | 1           | Number of pretraining iterations               |
| `num_updates_per_pretrain_iter` | 2000 | Updates per pretraining iteration             |
| `max_online_iters`    | 2           | Number of online fine-tuning iterations        |
| `num_updates_per_online_iter` | 150 | Updates per online iteration                    |
| `replay_size`         | 8000        | Replay buffer size                              |
| `reward_scale`        | 1           | Scaling factor for reward                       |

### Evaluation Parameters

| Parameter             | Value        | Description                                      |
|-----------------------|-------------|-------------------------------------------------|
| `eval_context_length` | 10          | Number of historical steps used in evaluation  |
| `eval_rtg`            | 70          | Target return for evaluation                    |
| `online_rtg`          | 90          | Target return for online fine-tuning           |
| `device`              | CUDA        | Device used for evaluation                       |
| `dataset`             | CSI         | Dataset used for experiments                     |
| `env`                 | stock       | Environment used in experiments                 |

---

## Notes

- The supplementary materials are **not meant to replace the paper**, but to provide transparency and reproducibility for reviewers and readers.  
- This repository focuses solely on **parameter details**; no code is included.  
- For any questions regarding the implementation or datasets, please contact the corresponding author.
