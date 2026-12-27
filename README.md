# 🐚 Abalone Age Prediction Using Machine Learning

## 📌 About the Project
A machine learning project that predicts abalone shell-ring counts using physical characteristics. Since shell rings are used to estimate age, the predicted age is calculated as:

**Age = Predicted Rings + 1.5 years**

## 📊 Dataset
- **Records:** 4,177
- **Features:** 8 input features
- **Target:** `Rings`
- **File:** `abalone_correct.csv`

## 🤖 Algorithms Used
1. Linear Regression
2. Polynomial Regression
3. Decision Tree Regression
4. Random Forest Regression
5. KNN Regression
6. Gradient Boosting Regression

## ⚙️ Methodology
- Data preprocessing and feature encoding
- Numerical feature scaling
- 80:20 train-test split
- Model training and comparison
- 5-fold GridSearchCV hyperparameter tuning for five models

## 🏆 Results

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Polynomial Regression | 1.538 | 2.198 | 0.554 |
| Random Forest | 1.552 | 2.222 | 0.544 |
| Gradient Boosting | 1.573 | 2.251 | 0.532 |
| KNN | 1.584 | 2.271 | 0.524 |
| Decision Tree | 1.625 | 2.316 | 0.505 |

**Best Model:** Polynomial Regression (R² = 0.554).

## 🛠️ Technologies
Python • Pandas • NumPy • Matplotlib • Seaborn • Scikit-learn

## 🌊 SDG Alignment
**SDG 14 – Life Below Water:** Potential application in understanding abalone growth and supporting sustainable marine population research.

## 🔮 Future Scope
Explore additional models, improve prediction performance, and develop an interactive prediction application.
