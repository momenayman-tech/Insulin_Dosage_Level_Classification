# Insulin Dosage Level Classification Using Machine Learning

## Project Overview

This project presents a machine-learning approach for analyzing historical insulin bolus delivery records and classifying them into four experimental categories: **None, Low, Medium, and High**.

The implementation is based on the HUPA-UCM Diabetes Dataset and explores multiple classification algorithms to compare their predictive performance and identify the best-performing model.

This project was developed for academic and educational purposes as part of a Machine Learning course.

> **Important Safety Notice:** The classification categories are generated using statistical percentiles and do not represent medical or clinical dosage recommendations. The model has not been clinically validated and must not be used to determine, recommend, or modify insulin doses.

## Team Members

The project was developed by the following team:

1. Momen Ayman Mohamed
2. Mostafa Mohamed Abdelhamid
3. Youssef Ahmed Abdelfattah
4. Mohannad Wael Omran
5. Mansour Mohamed Mansour

## Project Structure

```text
Insulin-Dosage-Level-Classification/
├── app.py
├── requirements.txt
├── README.md
├── CONTRIBUTIONS_TEMPLATE.csv
├── GITHUB_TEAMWORK.md
├── notebooks/
│   ├── 00_Data_Cleaning_EDA_Audit.ipynb
│   ├── 01_Logistic_Regression.ipynb
│   ├── 02_Decision_Tree.ipynb
│   ├── 03_Random_Forest.ipynb
│   ├── 04_Linear_SVM.ipynb
│   ├── 05_Gaussian_Naive_Bayes.ipynb
│   ├── 06_ANN_MLP_Adam.ipynb
│   ├── 07_ANN_MLP_SGD.ipynb
│   ├── 08_Model_Comparison.ipynb
│   └── 09_Final_Tuning_and_Evaluation.ipynb
├── models/
│   ├── best_insulin_classifier.joblib
│   ├── model_metadata.joblib
│   └── ARTIFACT_NOTE.md
├── results/
│   ├── all_models_comparison.csv
│   ├── all_models_macro_f1.png
│   ├── final_metrics.csv
│   ├── classification_report.txt
│   ├── confusion_matrix.png
│   ├── data_quality_audit.csv
│   └── per_model/
├── docs/
│   ├── Project_Report.pdf
│   └── Project_Report.md
└── data/
    └── DATASET_DOWNLOAD.md
```

## Dataset Information

The project utilizes the **HUPA-UCM Diabetes Dataset**, obtained from Mendeley Data.

- Dataset: HUPA-UCM Diabetes Dataset
- Source: Mendeley Data
- DOI: [10.17632/3hbcscwz44.1](https://doi.org/10.17632/3hbcscwz44.1)
- Selected data: 25 participant CSV files.

The original dataset archive is not included in the GitHub repository because of its size. Users should download it from the official source and follow the instructions in `data/DATASET_DOWNLOAD.md`.

## Machine Learning Methodology

Seven classification algorithms were implemented and evaluated independently using separate Jupyter notebooks.

| Model | Algorithm |
|---|---|
| Logistic Regression | Linear classification |
| Decision Tree | Tree-based classification |
| Random Forest | Ensemble learning |
| Linear SVM | Support Vector Machine |
| Gaussian Naive Bayes | Probabilistic classification |
| ANN (MLP + Adam) | Artificial Neural Network |
| ANN (MLP + SGD) | Artificial Neural Network |

### Notebook Organization

| Notebook | Main Objective |
|---|---|
| 00 | Data preparation, exploratory analysis, and quality auditing |
| 01 | Logistic Regression implementation |
| 02 | Decision Tree implementation |
| 03 | Random Forest implementation |
| 04 | Linear SVM implementation |
| 05 | Gaussian Naive Bayes implementation |
| 06 | ANN using Adam optimizer |
| 07 | ANN using SGD optimizer |
| 08 | Model performance comparison and winner selection |
| 09 | Hyperparameter optimization and final evaluation |

Each model notebook performs the required preprocessing, uses the same participant-based data split, trains its corresponding classifier, evaluates its performance, and exports the generated metrics.

## Execution Workflow

To reproduce the experiments:

1. Open the notebooks using Google Colab or Jupyter Notebook.
2. Execute notebooks `01` through `07` in any order.
3. Run notebook `00` if you want to inspect the data cleaning and exploratory analysis.
4. Execute notebook `08` to compare all seven classifiers.
5. Execute notebook `09` to optimize and evaluate the selected model.

For Google Colab, upload the HUPA-UCM ZIP archive when requested. For local execution, place the archive inside the `data/` directory or configure the `HUPA_DIR` environment variable.

The notebooks were executed using the real dataset with Python 3.12, scikit-learn 1.9.1, and imbalanced-learn 0.14.2. Their execution outputs and generated artifacts are included in the project package.

## Data Preparation and Target Classification

The combined dataset initially contained **309,392 records and 9 columns**.

After removing four records containing negative delivered bolus values, the remaining dataset contained **309,388 records**.

### Dataset Splitting

To prevent participant overlap between training and testing data, `GroupShuffleSplit` was applied using:

- Random state: `42`
- Training participants: 20
- Testing participants: 5

### Target Categories

Historical delivered bolus values were transformed into four experimental classes:

| Category | Classification Rule |
|---|---|
| None | Delivered bolus = 0 |
| Low | Positive bolus up to the 33rd percentile |
| Medium | Above the 33rd percentile and up to the 67th percentile |
| High | Above the 67th percentile |

The calculated training thresholds were:

- 33rd percentile: 2.333333
- 67th percentile: 5.6

These thresholds were calculated exclusively from the training participants to avoid information leakage from the test dataset.

They are statistical classification boundaries, not clinical insulin dosage ranges.

## Model Performance Comparison

The seven classifiers were evaluated on five previously unseen participants. Macro F1 was used as the primary metric for ranking the models.

| Model | Accuracy | Macro F1 | ROC-AUC |
|---|---:|---:|---:|
| Decision Tree | 95.73% | 0.3197 | 0.5921 |
| Random Forest | 98.45% | 0.3062 | 0.7343 |
| ANN (MLP Adam) | 98.36% | 0.2817 | 0.7777 |
| Gaussian Naive Bayes | 98.38% | 0.2718 | 0.7065 |
| ANN (MLP SGD) | 98.66% | 0.2695 | 0.7535 |
| Linear SVM | 94.57% | 0.2525 | 0.6590 |
| Logistic Regression | 77.36% | 0.2265 | 0.6839 |

**Selected Model: Decision Tree**

The Decision Tree achieved the highest Macro F1 score among the seven baseline classifiers, making it the selected model for the final optimization stage.

Detailed performance measurements, including Macro Precision and Macro Recall, are available in `results/all_models_comparison.csv`.

## Final Model Optimization and Evaluation

After comparing the baseline classifiers, Decision Tree was selected for further optimization using GridSearchCV with GroupKFold cross-validation.

### Best Hyperparameters

| Parameter | Selected Value |
|---|---|
| Model | Decision Tree |
| max_depth | None |
| min_samples_leaf | 5 |
| Grouped CV Macro F1 | 0.3516 |

### Final Test Results

| Evaluation Metric | Result |
|---|---:|
| Accuracy | 97.40% |
| Macro Precision | 0.3597 |
| Macro Recall | 0.3396 |
| Macro F1 | 0.3355 |
| ROC-AUC (OvR Macro) | 0.5825 |

Although the final model achieved high accuracy, the dataset contains a significant imbalance between classes. Approximately 98.84% of the cleaned records belong to the None category.

Consequently, Accuracy alone does not provide a complete evaluation of model performance. Macro F1, Macro Precision, Macro Recall, and class-level evaluation are also important when interpreting the results.

The model continues to show limited recall for the Low and Medium categories.

## Running the Application

The project includes a Streamlit graphical interface that allows users to interact with the trained classification model.

### Requirements

- Python 3.11 or newer
- Required packages listed in `requirements.txt`

### Installation

Create and activate a virtual environment:

```bash
python -m venv .venv
```

For Windows:

```bash
.venv\Scripts\activate
```

For macOS/Linux:

```bash
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Start the application:

```bash
streamlit run app.py
```

The application will open in a browser and allow users to enter historical-record features and view the predicted experimental category along with the model's class scores.

The interface does not calculate or recommend insulin quantities.

## Reproducibility

To support consistent experimental results, fixed random seeds and a common participant-based splitting strategy were used throughout the notebooks.

The principal configuration includes:

- `GroupShuffleSplit` with random state 42.
- Training-only percentile calculations.
- Consistent preprocessing across classifiers.
- GroupKFold for final hyperparameter optimization.

Minor variations may occur when executing the notebooks under different software versions.

An earlier Google Colab execution produced a baseline Decision Tree Macro F1 of 0.3214 and a final test Macro F1 of 0.3360, compared with 0.3197 and 0.3355 in the current package. The model ranking and selected hyperparameters remained unchanged.

The `requirements.txt` file specifies the library versions used for the saved model and experiment outputs.

## GitHub Collaboration

The repository is organized to support collaborative development and transparent contribution tracking.

Each team member is expected to:

- Use their own GitHub account.
- Make genuine commits for their assigned work.
- Maintain a clear contribution history.
- Follow the workflow documented in `GITHUB_TEAMWORK.md`.
- Complete the contribution information in `CONTRIBUTIONS_TEMPLATE.csv`.

Commits must accurately represent the work performed by each contributor.

## Data Quality Assessment

A dedicated data quality audit was performed as part of the preprocessing stage.

The audit identified:

- No exact duplicate records in the source files.
- Extreme observations in several skewed features through IQR analysis.
- Four records with negative delivered bolus values, which were excluded.

The IQR-flagged observations were reviewed and retained because they could represent genuine physiological or activity-related measurements.

Detailed audit information is available in `results/data_quality_audit.csv`.

## Project Limitations

The experimental results should be interpreted in light of the following limitations:

1. Significant class imbalance, with approximately 98.84% of records belonging to the None category.
2. The dataset contains only 25 participants.
3. Final testing was performed on five held-out participants.
4. The available preprocessed files do not provide sleep duration, stress levels, or insulin type.
5. Oversampling duplicates minority-class examples and does not introduce new information.
6. Low and Medium categories still have weak recall.
7. The classification system has not undergone clinical validation.

## Conclusion

This project demonstrates the application of several machine-learning classification techniques to historical insulin bolus delivery records.

Seven algorithms were implemented and compared using a consistent experimental methodology. Decision Tree achieved the highest baseline Macro F1 score and was subsequently selected for hyperparameter optimization.

The final results highlight the importance of evaluating classification models using multiple metrics, particularly when working with highly imbalanced datasets.

The developed Streamlit interface provides a simple way to explore the model's experimental classifications.

**This system is intended exclusively for academic research and machine-learning education, not for medical decision-making.**
