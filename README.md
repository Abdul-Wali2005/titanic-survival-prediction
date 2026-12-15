# Titanic Survival Prediction

## Project Overview
This project uses Machine Learning to predict whether a passenger survived the Titanic disaster.

## Dataset
- Dataset: Titanic Dataset
- Total Records: 891
- Total Features: 12
- Target Column: `Survived`

## Data Preprocessing
- Filled missing Age values using the median.
- Converted Sex into numerical values:
  - Male = 0
  - Female = 1
- Selected six features for model training.

## Features Used
- Pclass
- Sex
- Age
- SibSp
- Parch
- Fare

## Models Used

### 1. Logistic Regression
- Test Accuracy: 81.01%
- 5-Fold Cross-Validation Mean: 78.45%

### 2. Decision Tree
Unrestricted Decision Tree:
- Training Accuracy: 98.31%
- Testing Accuracy: 79.33%
- Result: Overfitting

Decision Tree with max_depth=3:
- Training Accuracy: 82.72%
- Testing Accuracy: 83.80%
- Result: Reduced overfitting.

## Confusion Matrix

Logistic Regression:

```text
[[92 13]
 [21 53]]
```

- True Negatives: 92
- False Positives: 13
- False Negatives: 21
- True Positives: 53

The model made more False Negative errors (21) than False Positive errors (13).

## Model Saving
The trained Logistic Regression model was saved using Joblib as:

`titanic_model.pkl`

The saved model was successfully loaded and tested.

## Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Joblib
- VS Code

## Learning Outcomes
- Data preprocessing
- Train-test splitting
- Logistic Regression
- Decision Trees
- Overfitting
- Confusion Matrix
- Classification Report
- Cross-Validation
- Model Saving and Loading