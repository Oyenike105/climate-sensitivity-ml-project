
# Climate Sensitivity Classification Using Machine Learning

## 1. Project Overview

This project applies machine learning techniques to classify recorded
mortality records into climate-sensitive and non-climate-sensitive
categories using demographic, geographical and climatic variables.

The project focuses on identifying patterns in labelled mortality
records. It does not predict future mortality risk among the general
population or establish causal relationships between climate variables
and mortality.

## 2. Dataset Description

The labelled training dataset contains 3,146 records, while the separate
test dataset contains 1,030 records.

The analysis used the following predictors:

- Zone
- Gender
- Average temperature
- Temperature range
- Precipitation
- Latitude
- Longitude

The target variable is is_climate_sensitive.

The target-label generation procedure should be documented and verified
before interpreting the classifications as scientifically validated
climate-sensitive mortality outcomes.

## 3. Data Preparation

The project involved:

- Data inspection and cleaning.
- Examination of missing values and duplicate records.
- Feature engineering.
- An 80:20 stratified training-validation split.
- Numerical imputation and standardisation.
- Categorical imputation and one-hot encoding.

The training subset contained 2,516 records and the validation subset
contained 630 records.

## 4. Machine Learning Models

Four original classification algorithms were developed:

1. Logistic Regression
2. Random Forest
3. Extra Trees
4. XGBoost

Hyperparameter optimisation was subsequently conducted for:

- Random Forest
- Extra Trees
- XGBoost

A Dummy Classifier was also evaluated as a baseline.

## 5. Model Evaluation

The models were assessed using:

- Accuracy
- Precision
- Recall
- F1-score
- Specificity
- Balanced accuracy
- ROC-AUC
- Matthews Correlation Coefficient (MCC)

The Optimised Random Forest was the leading candidate based on
balanced accuracy and MCC.

Its validation results were:

| Metric | Result |
|---|---:|
| Accuracy | 0.5667 |
| Balanced Accuracy | 0.5386 |
| ROC-AUC | 0.5118 |
| MCC | 0.0752 |

These results indicate weak discriminatory performance. The model
should not be regarded as a reliable predictive system in its current
form.

## 6. Model Interpretation

Feature importance and SHAP methods were used to examine the
contribution of predictors to the Optimised Random Forest.

The leading features by model-reported importance were:

- Average temperature: 0.2577
- Precipitation: 0.2556
- Temperature range: 0.2376
- Latitude: 0.1059
- Longitude: 0.1047

Feature importance and SHAP explanations describe model behaviour;
they do not establish causal relationships.

## 7. Test Dataset Predictions

The selected candidate generated predictions for 1,030 test records:

- Climate Sensitive: 720
- Not Climate Sensitive: 310

These are model-generated classifications. The test dataset does not
contain target labels, so its predictive accuracy cannot be calculated.

## 8. Project Outputs

Important output files include:

- reports/final_model_performance_comparison.csv
- reports/final_test_predictions.csv
- reports/consolidated_project_findings.csv
- reports/final_feature_importance.csv
- saved_models/
- visualizations/model_evaluation/
- visualizations/model_interpretation/

## 9. Limitations

The models demonstrated weak discriminatory performance.

The procedure used to generate the target labels requires further
verification. The validation results should therefore be interpreted
cautiously.

The test dataset has no labelled outcomes, preventing independent
evaluation of its predictions.

Further work should examine target construction, feature quality,
external validation, model calibration and alternative classification
approaches.

## 10. Reproducibility

The project was developed in Python using JupyterLab and the
scikit-learn and XGBoost libraries.

To reproduce the analysis:

1. Activate the project Conda environment.
2. Open the project notebook in JupyterLab.
3. Run the project restoration and data preparation cells.
4. Execute the modelling and evaluation sections in order.

Saved model files are stored in the saved_models directory.
