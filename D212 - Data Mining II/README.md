# D212 – Data Mining II

*Western Governors University, M.S. Data Analytics*

> Data Mining II adds vital tools to data analytics arsenal that incorporates unsupervised models. This course explains when, how, and why to use these tools to best meet organizational needs.
>
> *WGU course description*

## Task 1: Hierarchical Clustering

Groups patients by their initial admission type (emergency, elective or observation) and the services they received (blood work, CT scan, intravenous, MRI) to see how those groups relate to readmission.

- Uses Gower distance to handle the mix of categorical variables.
- **Result:** clusters with a silhouette score of 0.504.

## Task 2: Principal Component Analysis

Reduces the continuous patient variables to a smaller set of principal components that keep most of the variation.

- Standardizes the data, then chooses the number of components from their eigenvalues.
- **Result:** four principal components retained, with the total variance they capture reported in the analysis.

## Task 3: Association Rules and Lift Analysis

Mines a market-basket dataset of patient prescriptions for medications that are commonly prescribed together.

- Applies the Apriori algorithm and ranks the rules by support, confidence and lift.
- **Result:** the strongest rules involve Abilify, with lift values around 1.75, meaning those pairings occur about 75% more often than chance alone would predict.

**Built with:** Python, pandas, scikit-learn, SciPy, gower, mlxtend, matplotlib, seaborn, Jupyter.

## Files

| File | Description |
|---|---|
| [Task 1 - Clustering Techniques/D212PA1.ipynb](Task%201%20-%20Clustering%20Techniques/D212PA1.ipynb) | Clustering notebook (also as [PDF](Task%201%20-%20Clustering%20Techniques/D212PA1.pdf)) |
| [Task 2 - Dimensionality Reduction Methods/D212PA2.ipynb](Task%202%20-%20Dimensionality%20Reduction%20Methods/D212PA2.ipynb) | PCA notebook (also as [PDF](Task%202%20-%20Dimensionality%20Reduction%20Methods/D212PA2.pdf)) |
| [Task 3 - Association Rules and Lift Analysis/D212PA3.ipynb](Task%203%20-%20Association%20Rules%20and%20Lift%20Analysis/D212PA3.ipynb) | Association rules notebook (also as [PDF](Task%203%20-%20Association%20Rules%20and%20Lift%20Analysis/D212PA3.pdf)) |
| Task folders, `*.csv` | Prepared dataset used by each task |
| [Course Materials/](Course%20Materials) | WGU-provided patient and prescription datasets, with data dictionaries |

## Competencies

- **Clustering techniques** (4030.6.4): The graduate applies clustering techniques to accurately predict outcomes of interest.
- **Dimension reduction methods** (4030.6.5): The graduate implements dimension reduction methods to identify significant variables.
- **Pattern prediction** (4030.6.6): The graduate predicts patterns in data using association rules and lift analysis.

---

[← All courses](../README.md)
