# Multi-Omics Based Survival Prediction for Kidney Renal Clear Cell Carcinoma (KIRC)

## Project Overview

This project focuses on predicting the survival risk of patients diagnosed with Kidney Renal Clear Cell Carcinoma (KIRC) using clinical and multi-omics data.

The study compares different statistical and machine learning models to understand how effectively they can predict patient survival risk and whether incorporating the group structure of multi-omics data improves model performance.

## Objectives

- To study survival prediction in kidney cancer patients.
- To integrate clinical and molecular information from multiple biological layers.
- To compare different survival analysis and machine learning techniques.
- To evaluate the importance of feature grouping in multi-omics survival prediction.
- To identify the model with the best predictive ranking performance.

## Dataset

**Source:** The Cancer Genome Atlas (TCGA)

**Cancer Type:** Kidney Renal Clear Cell Carcinoma (KIRC)

The study used data from 193 patients, with up to 87,906 molecular features across five biological layers.

The dataset included:

- **Clinical Data:** Age, gender, cancer stage, grade and other clinical variables.
- **mRNA:** Gene expression information.
- **CNV:** Copy Number Variation data.
- **Mutation Data:** Genetic mutations.
- **miRNA:** MicroRNA expression information.

## Methodology

The project followed these major steps:

1. **Data Collection:** Obtained clinical and multi-omics datasets from TCGA-KIRC.
2. **Data Preprocessing:** Handled missing and inconsistent records and prepared survival-related variables.
3. **Data Integration:** Aligned patient records across different datasets using patient identifiers.
4. **Feature Grouping:** Organized variables according to their biological data groups.
5. **Model Building:** Implemented and compared different survival prediction approaches.
6. **Model Evaluation:** Used 5-fold cross-validation and Uno's Concordance Index (C-index) to evaluate model performance.

## Models Implemented

| Model | Purpose |
|---|---|
| Kaplan–Meier | Estimates survival probability over time |
| Clinical Cox | Uses clinical variables to estimate survival risk |
| Lasso Cox | Performs regularization and automatic feature selection |
| CoxBoost | Uses iterative boosting for survival prediction |
| Random Forest | Captures complex relationships using multiple decision trees |
| Block Forest | Incorporates feature-group structure into random forest modelling |

## Results

The models were compared using the mean C-index.

| Model | Mean C-index |
|---|---:|
| Block Forest | **0.825** |
| Clinical Cox | 0.809 |
| Lasso Cox | 0.780 |
| Random Forest | 0.696 |
| CoxBoost | ~0.650 |
| Kaplan–Meier | 0.500 |

**Key Finding:** Block Forest achieved the highest reported mean C-index of 0.825, followed by the Clinical Cox model with 0.809.

This suggests that incorporating the group structure of multi-omics data can be valuable for survival-risk prediction.

## Evaluation Metric

**Concordance Index (C-index)**

The C-index measures how accurately a survival model ranks patients according to their predicted survival risk.

A higher C-index indicates better ranking performance. A score of 0.5 represents random-level ranking, while 1.0 represents perfect ranking.

## Business / Research Impact

The study explores how combining clinical and molecular information can support better patient risk stratification.

Its findings can help researchers compare survival prediction methods and identify promising approaches for future personalized medicine research.

The models require further independent validation before being considered for clinical decision-making.

## Limitations

- High-dimensional molecular data compared with the number of patients.
- Computational complexity of certain models, particularly Block Forest.
- Limited sample size.
- Need for independent external validation.

## Technologies and Methods

- Statistical Survival Analysis
- Machine Learning
- Multi-Omics Data Analysis
- 5-Fold Cross-Validation
- Uno's Concordance Index
- R (including the `blockForest` package)

## Conclusion

The study demonstrates the importance of comparing different modelling approaches for multi-omics survival prediction. Among the evaluated models, Block Forest achieved the highest reported predictive performance, highlighting the potential value of incorporating biological feature-group structure into survival modelling.

---

**Project Type:** Academic Research Project  
**Domain:** Healthcare Analytics | Survival Analysis | Machine Learning | Bioinformatics  
**Dataset Source:** The Cancer Genome Atlas (TCGA)
