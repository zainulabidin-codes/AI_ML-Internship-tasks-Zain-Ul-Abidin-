# Task 3: Heart Disease Prediction

## Objective
Build a binary classifier to predict the presence of heart disease from clinical patient data.

## Dataset
UCI Heart Disease dataset (Cleveland subset) — 303 patient records, 13 clinical features (age, sex, chest pain type, blood pressure, cholesterol, max heart rate, etc.), binary target (0 = no disease, 1 = disease present).

## Approach
- Checked for missing values and class balance
- EDA: age distribution by disease status, correlation heatmap, boxplots of key clinical features by outcome
- **Train/test split:** 80/20, stratified to preserve class ratio
- **Feature scaling:** `StandardScaler`, fit on training data only (no leakage into test set)
- **Models:**
  - Logistic Regression (scaled features)
  - Decision Tree Classifier, max depth 5 (unscaled features — tree splits are scale-invariant)
- **Evaluation:** accuracy, classification report, confusion matrices, ROC curves with AUC
- Feature importance: Logistic Regression coefficients and Decision Tree Gini-based importance

## Key Findings
- Both models provide reasonable discrimination between disease/no-disease (see notebook output for exact accuracy/AUC values).
- False negatives (missed disease cases) are flagged as the highest-risk error type in a medical context, and confusion matrices were used specifically to surface this.
- Logistic Regression coefficients and Decision Tree feature importances broadly agree on which clinical features matter most (e.g., chest pain type, max heart rate, ST depression).

## Tools
`pandas`, `numpy`, `scikit-learn`, `matplotlib`, `seaborn`
