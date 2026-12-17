# SteerWAM: World-Action Model Post-Training and Inference Acceleration for Robotic Manipulation

**English** · [简体中文](README_zh.md) &nbsp;|&nbsp; Interactive Rollout Showcase: **[derrickll.github.io/SteerWAM](https://derrickll.github.io/SteerWAM/)**

![Overview](assets/overview.png)

## Summary

Built on the open-source **WAVE-0** architecture (PaliGemma VLM + latent world model + Flow Matching action expert), **SteerWAM** develops a single-backbone post-training and inference acceleration pipeline for dual-view robotic manipulation. Across 750 paired conditions, SteerWAM achieved **94.40% overall**, **98.67% on source tasks** and **77.33% on transfer tasks**.

- **World-Action Alignment**: Fixes post-action demonstration timestamp offsets via MuJoCo snapshot replay, mixes target/source trajectories (3:1), and injects LoRA into the last 10 PaliGemma layers while unfreezing the last 6 action expert layers under future `t+9` visual-latent and latent-action alignment losses.
- **Closed-Loop Rejection Fine-Tuning (RFT)**: Collects 200 multi-seed closed-loop rollouts to address contact slip in open-loop behavioral cloning; diagnoses why unbounded negative gradients in continuous `Flow-DPO` drift off narrow contact manifolds (42.0% Dev), and selects high-margin closed-loop chunks via RFT (82.0% Dev).
- **2-Step Rectified Flow & Inference Acceleration**: Combines `torch.compile` and 1-Rectified Flow distillation to compress 10-step Euler denoising into 2 straight-line steps (**258.8 ms -> 9.7 ms** flow loop P50; **415.9 ms -> 157.3 ms** full chunk P50), reduces few-step end-effector jerk by **30%** vs. unguided inference via step-adaptive RTC prefix guidance, and cuts resident VRAM from **17.8 GiB to 9.9 GiB** by replacing dual-model routing with single-backbone LoRA semantic routing.

## Expanded LIBERO evaluation · 50 tasks, 750 pairs

With both checkpoints frozen, we added 400 source-task pairs to the original 350 pairs. Each task now has 15 initial states, for 1,500 episodes across both policies. SteerWAM completed one fewer source episode (95% CI for the difference: −1.33 to +1.17 pp). The 150 transfer pairs are unchanged.

| Task | WAVE-0 | SteerWAM | Difference |
| --- | ---: | ---: | ---: |
| Spatial | 100.00% (150/150) | 98.00% (147/150) | -2.00 pp |
| Object | 100.00% (150/150) | 100.00% (150/150) | 0.00 pp |
| Goal | 97.33% (146/150) | 100.00% (150/150) | +2.67 pp |
| Long | 98.00% (147/150) | 96.67% (145/150) | -1.33 pp |
| Source total | 98.83% (593/600) | 98.67% (592/600) | -0.17 pp |
| Transfer | 12.67% (19/150) | 77.33% (116/150) | +64.67 pp |
| Overall | 81.60% (612/750) | 94.40% (708/750) | +12.80 pp |

## Earlier evaluations including development

| Evaluation&nbsp;Track | WAVE&#8209;0&nbsp;Base | SteerWAM | Net&nbsp;Gain&nbsp;[95%&nbsp;CI] | Rescue&nbsp;/&nbsp;Harm | Source&nbsp;Retention |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Development**&nbsp;(90) | 18.0%&nbsp;(9/50) | **76.0%**&nbsp;(38/50) | +58.0&nbsp;pp&nbsp;[+40.0,&nbsp;+76.0] | 29&nbsp;/&nbsp;0 | 100.0%&nbsp;(40/40) |
| **Benchmark**&nbsp;(500) | 12.3%&nbsp;(37/300) | **79.3%**&nbsp;(238/300) | +67.0&nbsp;pp&nbsp;[+45.3,&nbsp;+86.0] | 201&nbsp;/&nbsp;0 | 96.5%&nbsp;(193/200) |
| **Held&#8209;Out&nbsp;Final**&nbsp;(350) | 12.7%&nbsp;(19/150) | **77.3%**&nbsp;(116/150) | +64.67&nbsp;pp&nbsp;[+42.0,&nbsp;+83.3] | 97&nbsp;/&nbsp;0 | 97.5%&nbsp;(195/200) |
| **Combined&nbsp;(940)** | 13.0%&nbsp;(65/500) | **78.4%**&nbsp;(392/500) | +65.4&nbsp;pp | **327&nbsp;/&nbsp;0** | 97.3%&nbsp;(428/440) |

Eight of the ten transfer tasks reached at least 80% success, including three at 100%. Placing the book in the front compartment (`STUDY_SCENE2`) remained the hardest task (2/15).
