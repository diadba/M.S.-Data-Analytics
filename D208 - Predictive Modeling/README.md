# D208 – Predictive Modeling

*Western Governors University, M.S. Data Analytics*

> Predictive Modeling builds on initial data preparation, cleaning, and analysis, enabling students to make assertions vital to organizational needs. In this course, students conduct logistic regression and multiple regression to model the phenomena revealed by data. The course covers normality, homoscedasticity, and significance, preparing students to communicate findings and the limitations of those findings accurately to organizational leaders.
>
> *WGU course description*

## Task 1: Multiple Linear Regression

Models what drives a patient's **total charges** using demographic, medical-condition and hospital-service variables.

- Builds an initial model, then reduces it to the statistically significant predictors.
- **Result:** R² and adjusted R² of 0.995 for both the initial and the reduced model, with residual analysis to check the regression assumptions.

## Task 2: Logistic Regression

Models which factors drive **patient readmission**, a yes/no outcome.

- Builds an initial model and a reduced model, checking for multicollinearity and evaluating each with a confusion matrix.
- **Result:** the reduced model has a pseudo R² of 0.5491 and is statistically significant (p < 0.001).

**Built with:** Python, pandas, statsmodels, scikit-learn, matplotlib, seaborn, Jupyter.

## Files

| File | Description |
|---|---|
| [Task 1 - Linear Regression Modeling/D208PA1.ipynb](Task%201%20-%20Linear%20Regression%20Modeling/D208PA1.ipynb) | Linear regression notebook |
| [Task 1 - Linear Regression Modeling/model_ready_medical_clean.csv](Task%201%20-%20Linear%20Regression%20Modeling/model_ready_medical_clean.csv) | Prepared dataset used for modeling (also exported as `medical_export.csv`) |
| [Task 2 - Logisitic Regression Modeling/D208PA2.ipynb](Task%202%20-%20Logisitic%20Regression%20Modeling/D208PA2.ipynb) | Logistic regression notebook |
| [Task 2 - Logisitic Regression Modeling/D208PA2.pdf](Task%202%20-%20Logisitic%20Regression%20Modeling/D208PA2.pdf) | Logistic regression notebook as a PDF report |
| [Course Materials/](Course%20Materials) | WGU-provided dataset and data dictionary |

## Competencies

- **Logistic regression** (4030.5.1): The graduate employs logistic regression algorithms in describing phenomena.
- **Multiple regression** (4030.5.2): The graduate employs multiple regression algorithms with categorical and numerical predictors in describing phenomena.
- **Regression implications** (4030.5.3): The graduate makes assertions based on regression modeling.

---

[← All courses](../README.md)
