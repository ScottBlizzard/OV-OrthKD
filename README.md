# OV-OrthKD

Official repository for:

> **If You Hear It, Help Find It: Orthogonal Knowledge Distillation for Open-Vocabulary Audio-Visual Event Localization**  
> Yi Xu\*, Cheng Chen\*, and Wenzhuo Lei†  
> *Proceedings of the 34th ACM International Conference on Multimedia (ACM MM 2026)*

\* Equal contribution. † Corresponding author.

[[ACM DL / DOI](https://doi.org/10.1145/3767308.3835302)]

## News

- **July 2026:** The paper was accepted by ACM Multimedia 2026.
- The training code, evaluation code, pretrained models, and preparation instructions are being organized for public release.

## Overview

Open-vocabulary audio-visual event localization (OV-AVEL) grounds a text-queried event in time using video, audio, and language. The supervision sources available to this task can differ in temporal-boundary reliability. We formulate this challenge as **supervision placement**: which teacher signals may shape the localization decision, and which should remain auxiliary.

**OV-OrthKD** is a reliability-aware asymmetric knowledge-distillation framework:

- visual feature transfer shapes a decision-aligned representation for temporal localization;
- audio feature transfer enriches a complementary auxiliary subspace without directly supervising segment logits;
- a text prototype anchors seen and unseen category semantics;
- an orthogonality objective limits directional overlap between teacher-specific projections.

The student still uses both visual and audio inputs through query-aware fusion at inference time, while all teachers are discarded after training.

## Main Results

On OV-AVEBench, OV-OrthKD achieves:

- **0.816 segment AP**;
- a **2.7-point overall improvement in F1@0.5** over the official fine-tuning baseline;
- a **3.4-point improvement in unseen-category F1@0.5**.

Path-assignment, role-swap, audio-corruption, and cross-dataset transfer experiments consistently support supervision placement as a task-specific design axis for OV-AVEL.

## Repository Status

The implementation is currently being cleaned and documented. The public release is planned to include:

- training and evaluation code;
- model configurations;
- dataset and feature-preparation instructions;
- pretrained checkpoints;
- commands for reproducing the main experiments.

Please watch this repository for updates.

## Citation

If you find this work useful, please cite:

```bibtex
@inproceedings{xu2026ovorthkd,
  title     = {If You Hear It, Help Find It: Orthogonal Knowledge Distillation for Open-Vocabulary Audio-Visual Event Localization},
  author    = {Xu, Yi and Chen, Cheng and Lei, Wenzhuo},
  booktitle = {Proceedings of the 34th ACM International Conference on Multimedia},
  year      = {2026},
  doi       = {10.1145/3767308.3835302}
}
```

## Contact

For questions, please contact:

- Yi Xu: 2351441@tongji.edu.cn
- Cheng Chen: 2351445@tongji.edu.cn
- Wenzhuo Lei: 2452002@tongji.edu.cn
