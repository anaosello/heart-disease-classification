# Heart Disease Classification using Machine Learning

This project applies multiple supervised machine learning algorithms to predict the presence of heart disease using the **Cleveland Heart Disease dataset** from the UCI Machine Learning Repository.

The workflow includes:

* Data cleaning and preprocessing
* Feature scaling
* Model training and hyperparameter optimization
* Model evaluation using multiple performance metrics
* ROC curve visualization

---

## Dataset

**Source:**
UCI Machine Learning Repository – Cleveland Heart Disease Dataset
[https://archive.ics.uci.edu/ml/machine-learning-databases/heart-disease/processed.cleveland.data](https://archive.ics.uci.edu/ml/machine-learning-databases/heart-disease/processed.cleveland.data)

### Features

The dataset contains the following attributes:

* age
* sex
* cp (chest pain type)
* trestbps (resting blood pressure)
* chol (serum cholesterol)
* fbs (fasting blood sugar)
* restecg (resting ECG results)
* thalach (maximum heart rate achieved)
* exang (exercise-induced angina)
* oldpeak (ST depression)
* slope
* ca (number of major vessels)
* thal
* target (heart disease presence)

The target variable was converted to binary classification:

* `0` → No heart disease
* `1` → Presence of heart disease


---

## Implemented Models

The following classification algorithms were implemented and optimized using **GridSearchCV (3-fold cross-validation)**:

1️. Logistic Regression

2️. K-Nearest Neighbors (KNN)

3️. Support Vector Classifier (SVC)

4️. Decision Tree

---

## Results

  | Model                     | Accuracy | Sensitivity | Specificity | AUC    |
  | ------------------------- | -------- | ----------- | ----------- | ------ |
  | Logistic Regression       | 0.8500   | 0.7857      | 0.9063      | 0.9509 |
  | K-Nearest Neighbors (KNN) | 0.8333   | 0.7857      | 0.8750      | 0.9369 |
  | Support Vector Classifier | 0.8500   | 0.7857      | 0.9063      | 0.9554 |
  | Decision Tree             | 0.7167   | 0.6429      | 0.7813      | 0.7277 |
  
* The Support Vector Classifier (SVC) achieved the best overall performance, with the highest AUC (0.9554) and strong accuracy and specificity, making it the most reliable model for this task.
* Logistic Regression showed very similar results, while KNN performed competitively and the Decision Tree demonstrated weaker generalization.

---

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib

---

##  Requirements

1. Install dependencies:

```bash
pip install pandas numpy scikit-learn matplotlib
```
