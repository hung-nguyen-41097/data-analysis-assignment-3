# ✈️ Airline Passenger Satisfaction Prediction

## 📌 Project Overview

This project trains and evaluates multiple machine learning classification models to predict airline passenger satisfaction.

## 🧠 Models Used

- Logistic Regression
- Decision Tree
- Random Forest
- XGBoost
- K-Nearest Neighbors
- Gaussian Naive Bayes
- Bagging Classifier
- AdaBoost
- Gradient Boosting

## 🔄 Data Preprocessing

- Remove `id` and `Arrival Delay in Minutes`
- Fill missing numeric values with mean
- Encode categorical features using LabelEncoder
- Encode target variable (`satisfaction`)
- Standardize features using StandardScaler

## ⚙️ Training & Evaluation

- 80/20 stratified train-test split
- 5-fold cross-validation
- ROC-AUC as primary metric
- GridSearchCV for hyperparameter tuning

## 📈 Metrics

- Accuracy
- Error Rate
- Precision
- Recall (Sensitivity)
- Specificity
- F1-score
- ROC-AUC

## 📤 Output

Predictions are saved to:
test_features(out).csv

## ▶️ Run

```bash
pip install numpy pandas matplotlib seaborn scikit-learn scipy xgboost
python main.py
```
