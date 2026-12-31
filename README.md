<div align="center">

# Student Dropout Prediction

Predicting which students drop out, stay enrolled or graduate, using first-year information

<img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"> <img alt="scikit-learn" src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white"> <img alt="Colab" src="https://img.shields.io/badge/Google_Colab-F9AB00?style=flat-square&logo=googlecolab&logoColor=white"> <img alt="License: MIT" src="https://img.shields.io/badge/License-MIT-2EA44F?style=flat-square">

</div>

## Overview

This project classifies 4,424 students from a public UCI dataset into three outcomes: dropout, enrolled or graduate. The data is split before any preprocessing, models are chosen with 5-fold cross-validation, and the test set is used once.

## Results

| Metric (held-out test set) | Value |
|---|---|
| Accuracy | 0.751 |
| Macro-F1 | 0.702 (majority baseline: 0.222) |
| ROC-AUC | 0.887 |
| PR-AUC for the dropout class | 0.872 |

The final model is a random forest. It predicts graduates best (F1 0.846) and has the most trouble with students who are still enrolled (F1 0.504).

<div align="center">
<img src="Student_Dropout/outputs/fig/fig06_model_comparison.png" alt="Macro-F1 of the baseline, logistic regression and random forest" width="420">
<img src="Student_Dropout/outputs/fig/fig05_feature_importance.png" alt="Ten most important features of the random forest" width="420">
</div>

## Run it

[Open the notebook in Google Colab](https://colab.research.google.com/github/siam1234-Brand/student-dropout-prediction/blob/main/Student_Dropout/Student_Dropout.ipynb) and choose **Runtime > Restart and run all**. The dataset downloads by itself, and a full run takes about 2 to 3 minutes on a free CPU.

## Contents

| Path | What it is |
|---|---|
| `Student_Dropout/Student_Dropout.ipynb` | Full analysis, from data audit to error analysis |
| `Student_Dropout/Student_Dropout_Report 1.pdf` | Project report |
| `Student_Dropout/outputs/` | Figures, metrics and package versions |
| `Student_Dropout/data/students.zip` | Raw data, unchanged |

## Team

| Member | Main contribution |
|---|---|
| Md. Mahabubur Rahaman Siam | Model training, cross-validation, evaluation |
| Soumik Das Dipon | Error analysis, feature importance, report |
| Dipu Roy | Exploratory analysis, visualization, figures |
| Nahidul Hassan | Data loading, data audit, cleaning |

Final-term project for Programming in Python at American International University-Bangladesh (AIUB), Summer 2025-26.

## Data source

Realinho, V., Vieira Martins, M., Machado, J., and Baptista, L. (2021). *Predict Students' Dropout and Academic Success*. UCI Machine Learning Repository. [doi.org/10.24432/C5MC89](https://doi.org/10.24432/C5MC89) (CC BY 4.0)

---

<div align="center">

<a href="https://github.com/siam1234-Brand">Md. Mahabubur Rahaman Siam</a> | <a href="https://www.linkedin.com/in/md-mahabubur-rahaman-siam-47a283380">LinkedIn</a>

</div>
