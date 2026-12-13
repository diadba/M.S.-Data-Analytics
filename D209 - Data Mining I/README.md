# D209 – Data Mining I

*Western Governors University, M.S. Data Analytics*

> Data Mining I expands predictive modeling into nonlinear dimensions, enhancing the capabilities and effectiveness of the data analytics lifecycle. In this course, learners implement supervised models - specifically classification and prediction data mining models - to unearth relationships among variables that are not apparent with more surface-level techniques. The course provides frameworks for assessing models' sensitivity and specificity.
>
> *WGU course description*

## Task 1: Classification with k-Nearest Neighbors

Predicts **patient readmission** from demographic, medical-condition and hospital-service features.

- Scales the features, splits the data into training and test sets, and tunes the number of neighbors.
- **Result:** 97.65% accuracy and an AUC of 0.9966 on the test set, evaluated with a confusion matrix and an ROC curve.

## Task 2: Prediction with a Random Forest

Uses a random forest to analyze patient demographics, medical history and hospital services, with the aim of both predicting and reducing readmission after discharge.

- Builds a random forest regressor, tunes its hyperparameters with a grid search, and visualizes individual decision trees (`Trees.png`).
- **Result:** a mean squared error of 0.02 on the test set.

**Built with:** Python, pandas, scikit-learn, matplotlib, seaborn, Jupyter.

## Files

| File | Description |
|---|---|
| [Task 1 - Classification Analysis/D209PA1.ipynb](Task%201%20-%20Classification%20Analysis/D209PA1.ipynb) | KNN notebook |
| [Task 1 - Classification Analysis/D209PA1.pdf](Task%201%20-%20Classification%20Analysis/D209PA1.pdf) | KNN notebook as a PDF report |
| [Task 2 - Predictive Analysis/D209PA2.ipynb](Task%202%20-%20Predictive%20Analysis/D209PA2.ipynb) | Random forest notebook |
| [Task 2 - Predictive Analysis/D209PA2.pdf](Task%202%20-%20Predictive%20Analysis/D209PA2.pdf) | Random forest notebook as a PDF report |
| [Task 2 - Predictive Analysis/Trees.png](Task%202%20-%20Predictive%20Analysis/Trees.png) | Decision trees from the random forest |
| Task folders, `*.csv` | Prepared dataset and the training/test splits used by each model |
| [Course Materials/](Course%20Materials) | WGU-provided dataset and data dictionary |

## Competencies

- **Classification data mining models** (4030.6.1): The graduate applies observations to appropriate classes and categories using classification models.
- **Predictive data mining models** (4030.6.2): The graduate implements prediction data mining models to find hard-to-spot relationships among variables.
- **Data mining model performance** (4030.6.3): The graduate evaluates data mining model performance for precision, accuracy, and model comparison.

---

[← All courses](../README.md)
