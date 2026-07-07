Heart Disease Prediction using Gaussian Naïve Bayes

📖 Overview

This project implements a machine learning model to predict the likelihood of heart disease based on patient health attributes. The dataset contains 1025 rows and 14 columns, including features such as age, sex, chest pain type, resting blood pressure, cholesterol, fasting blood sugar, ECG results, maximum heart rate, exercise‑induced angina, ST depression, slope, number of vessels, and thalassemia. The target column (target) indicates whether heart disease is present (1) or absent (0).

The model is trained using Gaussian Naïve Bayes (GNB), a probabilistic classifier well‑suited for medical datasets due to its simplicity and efficiency.

📊 Results

Accuracy: ~77%

Strengths:

Fast training and prediction

Works well with relatively small datasets

Handles continuous features effectively

Limitations:

Assumes independence between features (may not hold true in medical data)

Accuracy could be improved with more advanced models (e.g., Random Forest, Logistic Regression, or Neural Networks)

🖥 User Interface

A Flask web application is integrated with the trained model to provide a clean UI:

Users can input patient health parameters via a form.

The model predicts whether the patient is at risk of heart disease.

Results are displayed in a user‑friendly format:

✅ Unlikely to have heart disease

⚠️ Might have heart disease, please consult a doctor