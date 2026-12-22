### Project Overview

This project uses linear regression to estimate a student’s chance of graduate admission from their academic profile, as a decision-support tool for counselling at Jamboree.

Inputs: GRE score, TOEFL score, university rating, SOP, LOR, CGPA and research experience.
Target: Chance of Admit.

### Analytical Approach

Data preparation: cleaned column names, removed the ID column and checked for missing values, duplicates and outliers.

Exploratory data analysis: univariate and bivariate plots, plus a correlation heatmap.

Modelling: used an 80/20 train-test split and built OLS, Ridge and Lasso regression models, with cross-validation to tune Ridge and Lasso.

Diagnostics: checked multicollinearity (VIF), residual mean, linearity, homoscedasticity (Breusch-Pagan) and residual normality.

Evaluation: measured the OLS model using MAE, RMSE, R² and adjusted R².

### Skills Demonstrated

Data cleaning and exploratory data analysis
Data visualisation
Regression modelling and regularisation
Feature scaling and cross-validation
Statistical diagnostics and model evaluation
Translating results into business recommendations

### Tools and Resources Used
Language and environment: Python, Jupyter Notebook
Libraries: pandas, NumPy, Matplotlib, Seaborn, statsmodels, SciPy, scikit-learn
