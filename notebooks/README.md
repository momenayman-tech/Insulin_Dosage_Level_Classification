# Notebooks

Run order: `01`–`07` (any order; `00` is optional) → `08` → `09`.

| Notebook | What it does | Writes |
|---|---|---|
| `00_Data_Cleaning_EDA_Audit` | Cleaning, EDA, duplicate check, IQR outlier audit | `results/data_quality_audit.csv` |
| `01_Logistic_Regression` | Trains/evaluates Logistic Regression (a classifier) | `results/per_model/logistic_regression_*` |
| `02_Decision_Tree` | Trains/evaluates Decision Tree | `results/per_model/decision_tree_*` |
| `03_Random_Forest` | Trains/evaluates Random Forest | `results/per_model/random_forest_*` |
| `04_Linear_SVM` | Trains/evaluates Linear SVM | `results/per_model/linear_svm_*` |
| `05_Gaussian_Naive_Bayes` | Trains/evaluates Gaussian Naive Bayes | `results/per_model/gaussian_naive_bayes_*` |
| `06_ANN_MLP_Adam` | Trains/evaluates a neural network (Adam) | `results/per_model/ann_mlp_adam_*` |
| `07_ANN_MLP_SGD` | Trains/evaluates a neural network (SGD) | `results/per_model/ann_mlp_sgd_*` |
| `08_Model_Comparison` | Ranks all seven models by Macro F1 (no dataset needed) | `results/all_models_comparison.csv`, `results/all_models_macro_f1.png` |
| `09_Final_Tuning_and_Evaluation` | GridSearchCV (GroupKFold) on the winner, final evaluation, saves the GUI model | `results/final_metrics.csv`, `classification_report.txt`, `confusion_matrix.*`, `models/*.joblib` |

Notebooks `01`–`07` and `09` need the HUPA-UCM ZIP (upload in Colab, or place it in `data/` / set `HUPA_DIR`).
All notebooks are saved with their outputs from a full run on the real HUPA-UCM dataset.
