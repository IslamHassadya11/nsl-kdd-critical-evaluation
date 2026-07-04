# Critical Evaluation of an NSL-KDD Intrusion-Detection Tutorial

**Course:** Data Science in Cyber - Final Project  
**Student:** Islam Hassadya  
**Topic:** Intrusion Detection Systems (IDS)

## Project description

This project critically reproduces the evaluation in the tutorial **"NSL-KDD Network Intrusion Detection"** by Mert Eroglu and Muslum Sezgin and examines whether its approximately 98-99% accuracy results demonstrate detection on unseen data.

The analysis identifies three central problems:

1. Ten-fold cross-validation is performed within the designated NSL-KDD test set, so that split is used for model fitting instead of remaining an untouched final evaluation set.
2. Preprocessing is fitted separately on test data, and separate train/test encoding can misalign feature positions.
3. Accuracy is emphasized on highly imbalanced normal-versus-attack subsets, where a majority-class prediction can appear nearly perfect while detecting few attacks.

The evaluation in this project fits all transformations on the official training split, evaluates on the official test split, and reports per-class recall, macro-F1, balanced accuracy, macro-F2, MCC, ROC-AUC, threshold-specific error rates, and confusion matrices.

## Main findings

### Source-style binary Random Forest check

| Attack | Source accuracy (CV on test) | Held-out recall (train to test) | Held-out accuracy | Predict-all-normal baseline |
|---|---:|---:|---:|---:|
| DoS | 99.80% | 76.88% | 89.47% | 56.55% |
| Probe | 99.66% | 60.26% | 90.22% | 80.04% |
| R2L | 98.08% | 8.80% | 79.11% | 77.10% |
| U2R | 99.77% | 7.46% | 99.36% | 99.31% |

The source-reported values are not equal to the majority-class baseline; they are measurements from a CV-on-test protocol that does not evaluate generalization from the official training split. Under a train-to-test Random Forest evaluation, R2L and U2R recall is very low even though binary accuracy remains high.

### Five-class comparison

| Model | Accuracy | Balanced accuracy | Macro-F1 | Macro-F2 | MCC | R2L recall | U2R recall |
|---|---:|---:|---:|---:|---:|---:|---:|
| Logistic Regression (class-weighted) | 0.758 | 0.667 | 0.594 | 0.605 | 0.644 | 0.254 | 0.597 |
| SGD log-loss (class-weighted) | 0.752 | 0.639 | 0.556 | 0.571 | 0.636 | 0.114 | 0.642 |
| Decision Tree | 0.765 | 0.534 | 0.556 | 0.537 | 0.661 | 0.045 | 0.194 |
| Decision Tree (class-weighted) | 0.754 | 0.530 | 0.531 | 0.526 | 0.643 | 0.046 | 0.149 |

The ordinary Decision Tree has the highest raw accuracy, while class-weighted Logistic Regression has the highest balanced accuracy and macro-F1. This metric-dependent ranking shows why accuracy should not be used alone.

For the Logistic Regression attack score `1 - P(normal)`, ROC-AUC is **0.9066**. At threshold **0.50**, attack recall is **73.69%**, precision is **89.03%**, the false-negative rate is **26.31%**, and the false-positive rate is **12.00%**.

A feature-creation experiment (log1p transforms plus a bytes-ratio feature) was evaluated with stratified 5-fold cross-validation on a training-only sample: macro-F1 showed no consistent gain (0.6491 vs 0.6464 mean), so the created features were not added to the final benchmark.

Error analysis also shows a generalization gap: the attack-detection rate is **80.79%** for attack types represented in training and **44.72%** for attack types that appear only in the test set.

## Files

- `Report_Islam_Hassadya.pdf` - report submitted for grading.
- `Report_Islam_Hassadya.docx` - editable version of the report.
- `NID_critical_evaluation.ipynb` - complete executed notebook containing the data analysis, model training, evaluation, figures, and error analysis.
- `requirements.txt` - Python dependencies.

## Source under review

- Tutorial and repository: https://github.com/Mamcose/NSL-KDD-Network-Intrusion-Detection

## Dataset

The notebook loads local CSV files when available and otherwise downloads the two files from the source repository:

- Training data: https://raw.githubusercontent.com/Mamcose/NSL-KDD-Network-Intrusion-Detection/master/NSL_KDD_Train.csv
- Test data: https://raw.githubusercontent.com/Mamcose/NSL-KDD-Network-Intrusion-Detection/master/NSL_KDD_Test.csv
- Canonical NSL-KDD page: https://www.unb.ca/cic/datasets/nsl.html

## Execution

```bash
pip install -r requirements.txt
jupyter notebook NID_critical_evaluation.ipynb
```

Use **Kernel -> Restart Kernel and Run All Cells**. The notebook uses `RANDOM_STATE = 42` and can run from either local CSV files or the published raw-data URLs.

## Reproducibility

All tables and figures in the report correspond to outputs in the executed notebook. Preprocessing, feature-engineering decisions, and the operating threshold are determined without using the official test labels; those labels are used only for the final evaluation and error analysis.
