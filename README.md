# US-365K BioMedCLIP ICTA2026 Experiments

This repository contains the code and experimental outputs for the ICTA2026 paper:

**Data-Efficient Fine-Tuning of BioMedCLIP for Ultrasound Image-Text Retrieval and Representation Evaluation Using US-365K**

## Public resources

- Dataset: https://huggingface.co/datasets/JJY-0823/US-365K
- Pretrained model: https://huggingface.co/microsoft/BiomedCLIP-PubMedBERT_256-vit_base_patch16_224

The raw US-365K images and model checkpoints are **not included** in this repository because of file size. The repository only contains scripts, metrics, reports, and reproducibility information.

## Repository contents

```text
scripts/
  prepare_us365k.py
  train_biomedclip_us365k.py
  run_extended_evaluations.py

results/
  retrieval/
    retrieval_summary.csv
  extended_eval/
    extended_evaluation_summary.csv
    *_metrics.json
    *_classification_report.csv
    *_confusion_matrix.csv
    *_confusion_matrix.png

run_info/
  nvidia_smi_after_extended_eval.txt
  software_versions_after_extended_eval.txt
```

## Main retrieval results

| model               |   train_size |   i2t_R@1 |   i2t_R@5 |   i2t_R@10 |   t2i_R@1 |   t2i_R@5 |   t2i_R@10 |
|:--------------------|-------------:|----------:|----------:|-----------:|----------:|----------:|-----------:|
| BioMedCLIP baseline |            0 |    0.0042 |    0.0216 |     0.0388 |    0.0062 |    0.026  |     0.0446 |
| Fine-tune 1k        |         1000 |    0.0028 |    0.0162 |     0.0294 |    0.0048 |    0.027  |     0.0482 |
| Fine-tune 5k        |         5000 |    0.0048 |    0.0224 |     0.0468 |    0.0074 |    0.0302 |     0.055  |
| Fine-tune 10k       |        10000 |    0.0062 |    0.0302 |     0.0516 |    0.0082 |    0.0386 |     0.0662 |
| Fine-tune 50k       |        50000 |    0.0076 |    0.0386 |     0.076  |    0.0092 |    0.044  |     0.079  |

## Extended representation evaluation

| variant   | task        | mode         |   accuracy |   macro_f1 |   weighted_f1 |   num_classes |   num_test_samples |
|:----------|:------------|:-------------|-----------:|-----------:|--------------:|--------------:|-------------------:|
| baseline  | body_system | zero_shot    |   0.475837 |   0.364096 |      0.479916 |             9 |               4987 |
| baseline  | body_system | linear_probe |   0.601163 |   0.556966 |      0.606174 |             9 |               4987 |
| baseline  | organ       | zero_shot    |   0.432157 |   0.393752 |      0.427394 |            20 |               3626 |
| baseline  | organ       | linear_probe |   0.529233 |   0.488969 |      0.52895  |            20 |               3626 |
| ft50k     | body_system | zero_shot    |   0.501303 |   0.391361 |      0.510354 |             9 |               4987 |
| ft50k     | body_system | linear_probe |   0.633246 |   0.58856  |      0.637471 |             9 |               4987 |
| ft50k     | organ       | zero_shot    |   0.485935 |   0.453647 |      0.483739 |            20 |               3626 |
| ft50k     | organ       | linear_probe |   0.545505 |   0.510309 |      0.547589 |            20 |               3626 |

## Reproducibility notes

Experiments were run on a single NVIDIA RTX 4090 GPU. The extended evaluation includes zero-shot classification and linear probing for body-system and top-20 organ-level labels.

## Citation note

Please cite the US-365K dataset and BioMedCLIP model when using this repository.
