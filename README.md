# MedScan — Group 66 MIA Pipeline
## COMP3850 PACE Computing Industry Project — Macquarie University

### Project Overview
This repository contains the complete Membership Inference Attack (MIA) evaluation pipeline developed by Group 66 (MedScan) to assess the privacy posture of Dr. Dinusha Vatsalan's Siamese Neural Network (SNN) record linkage model at MQSOC, Macquarie University.

The pipeline evaluates whether a black-box adversary can determine which patient records were used to train the SNN — a direct test of privacy leakage in a clinical healthcare context.

**Core Finding:** The SNN model is privacy-preserving under all tested black-box attack conditions. No attack exceeded the AUC 0.6 risk threshold across 10 configurations and 6 independent runs.

---

### Repository Contents

| File | Description |
|---|---|
| `MIA_Attack_Pipeline_Final_1.ipynb` | Main pipeline — all 7 primary attacks, fully commented |
| `MIA_Experiments_AB_Sponsor_Feedback.ipynb` | Sponsor-requested experiments — dataset imbalance (A) and loss function comparison (B) |
| `MIA_Experiment_C_Bottleneck_Sensitivity.ipynb` | Bottleneck size sensitivity analysis (50, 100, 200, 500 dimensions) |
| `requirements.txt` | Python package dependencies |
| `mia_results_all_runs.png` | ROC curves, confusion matrix, AUC stability across 3 runs |
| `mia_optional_experiments.png` | Loss distribution, DP sensitivity curve |
| `mia_advanced_attacks.png` | All 7 attacks AUC comparison, RF feature importance |
| `mia_sponsor_feedback_experiments.png` | Experiment A and B results |
| `mia_experiment_c_bottleneck.png` | Experiment C bottleneck sensitivity charts |
| `Group66_Del4 (https://drive.google.com/file/d/1Q678TVzvxBPs8Y3hYSyWdrWn8Er6o100/view?usp=drive_link).pdf` | Final project report |

---

### Dataset Split
The pipeline uses pre-computed Bio_ClinicalBERT embeddings provided by MQSOC. The dataset was split as follows:

**Shadow dataset:**
- `x1_shadow_train.npy` / `x2_shadow_train.npy` / `y_shadow_train.npy` — 32,000 training pairs (members)
- `x1_shadow_test.npy` / `x2_shadow_test.npy` / `y_shadow_test.npy` — 8,000 test pairs (non-members)

**Target dataset:**
- `x1_target_train.npy` / `x2_target_train.npy` / `y_target_train.npy` — 32,000 training pairs (members)
- `x1_target_test.npy` / `x2_target_test.npy` / `y_target_test.npy` — 8,000 test pairs (non-members)

Each .npy file contains 768-dimensional Bio_ClinicalBERT CLS token embeddings. The .npy files are not included in this repository as they contain sensitive clinical data. Place all 12 .npy files in the same directory as the notebooks before execution.

---

### Installation

**Requirements:** Python 3.11 (TensorFlow 2.13.1 is incompatible with Python 3.12+)

```bash
conda create -n medscan_mia python=3.11
conda activate medscan_mia
pip install -r requirements.txt
```

---

### Execution Order

Run `MIA_Attack_Pipeline_Final_1.ipynb` cell by cell in order:

| Cell | Purpose |
|---|---|
| Cell 0 | Install dependencies |
| Cell 1 | Load and verify shadow embedding files |
| Cell 2 | Define SNN architecture and loss function |
| Cell 3 | Train shadow model (30 epochs) |
| Cell 4 | Extract MIA features |
| Cell 5 | Train MIA classifier — TC-01 raw embeddings |
| Cell 6 | Engineer 6-feature vectors |
| Cell 7 | TC-02 six-feature MIA attack on target model |
| Cell 8 | Multi-run stability test (3 independent runs) |
| Cell 9 | TC-03 loss-threshold + TC-04 DP sensitivity analysis |
| Cell 10 | TC-05 confidence, TC-06 combined, TC-07 Random Forest + final summary |

Then run `MIA_Experiments_AB_Sponsor_Feedback.ipynb` for Experiments A and B.
Then run `MIA_Experiment_C_Bottleneck_Sensitivity.ipynb` for Experiment C.

---

### Results Summary

| Attack | AUC | Verdict |
|---|---|---|
| TC-01 Raw 768d Embedding | ~0.50 | SAFE |
| TC-02 6-Feature Engineered | 0.5516 | SAFE |
| TC-03 Loss Threshold | 0.4905 | SAFE |
| TC-04 DP Noise σ=0.05 | 0.4860 | SAFE |
| TC-05 Confidence-Based | 0.5269 | SAFE |
| TC-06 Combined Signal | 0.5395 | SAFE |
| TC-07 Random Forest | 0.5435 | SAFE |
| Experiment A (90/10 imbalance) | 0.4995 | SAFE |
| Experiment B (Reconstruction Only) | 0.4693 | SAFE |
| Experiment C (Bottleneck 500) | 0.5656 | SAFE |

**Risk threshold: AUC > 0.6 = VULNERABLE. All configurations: SAFE.**

---

### Team
Group 66 — MedScan, Macquarie University, Semester 1 2026

- Connor Welgemoed (47661569)
- Geeth Arjun Konka (47854472)
- Marco Puntillo (48506583)
- Alexander Kaelin (47423463)
- Khristian Dagasdas (47700785)

**Sponsor:** Dr. Dinusha Vatsalan — MQSOC, Macquarie University
