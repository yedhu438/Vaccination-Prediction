🧬 Vaccine Prediction Analysis
Predicting H1N1 and Seasonal Flu Vaccination using Machine Learning
📘 Project Overview

This project analyzes vaccination behavior using data from the National 2009 H1N1 Flu Survey.
It predicts whether individuals received H1N1 and Seasonal Flu vaccines through machine learning models.
The system achieves ROC-AUC scores of ~0.84 for both prediction

🧠 Objectives

Predict the likelihood of individuals receiving H1N1 and seasonal flu vaccines.

Identify key behavioral and demographic factors influencing vaccination.

Build interpretable and high-performing predictive models.

🧩 Dataset Information

Source: National 2009 H1N1 Flu Survey

Records: 26,707 respondents

Features: 36 columns (1 ID + 35 attributes)

Targets:

h1n1_vaccine (0/1)

seasonal_vaccine (0/1)

⚙️ Data Preprocessing

Missing Value Imputation:

Numerical → Median

Categorical → Mode

Encoding: Label Encoding for categorical variables

Scaling: StandardScaler (Z-score normalization)

Imbalance Handling: SMOTE for H1N1 dataset

Train-Test Split: 80:20 stratified

🤖 Models Implemented
Model	Dataset	ROC-AUC	Notes
Logistic Regression	H1N1 (SMOTE)	0.8446	Interpretable, efficient
Random Forest	H1N1 (SMOTE)	0.8446	Strong but complex
Random Forest	Seasonal	0.8435	Best performer
Logistic Regression	Seasonal	0.8380	Balanced metrics
🏆 Best Models

H1N1 Vaccine: Logistic Regression with SMOTE

Seasonal Vaccine: Random Forest

📊 Key Insights

Doctor recommendations have the strongest influence on vaccination.

Health insurance and beliefs about vaccine effectiveness are major predictors.

SMOTE effectively handled class imbalance for H1N1 data.

Cross-validation confirmed strong model generalization (±0.003 variance).

🚀 Deployment Plan

Serialize models with pickle or joblib.

Build REST API endpoints for predictions.

Monitor model drift and retrain quarterly.

Integrate results into a web dashboard.

🧩 Technologies Used

Python

pandas, numpy – Data handling

scikit-learn – Modeling and preprocessing

imbalanced-learn – SMOTE implementation

matplotlib, seaborn – Visualization

💡 Future Improvements

Integrate regional vaccination data.

Implement ensemble stacking and deep learning models.

Build an interactive web app for real-time predictions.

📅 Date

October 26, 2025
