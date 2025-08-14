# AI-ML-Internship-Tasks-DevelopersHub
This repository contains my work for Task 1, Task 2, and Task 3 completed during the AI/ML Engineering Internship at DevelopersHub Corporation.  Intern Name: Uzair Bashir
🌸 Task 1: Exploring and Visualizing the Iris Dataset

Goal: Explore the Iris flower dataset by analyzing its structure and creating simple visualizations.

Dataset:

Comes bundled with the Seaborn library

Columns: Sepal length, Sepal width, Petal length, Petal width, Species

Steps Taken:

Loaded the dataset using Pandas

Checked shape, column names, and sample rows

Reviewed basic statistics

Created visualizations:

Scatter plots

Histograms

Box plots

Tools Used: Python, Pandas, Seaborn, Matplotlib

📈 Task 2: Predicting Future Stock Prices

Goal: Predict the next day’s closing price for a stock.

Dataset:

Source: Yahoo Finance (yfinance)

Stock: Apple (AAPL) — Last 2 years

Features: Open, High, Low, Volume

Target: Next day’s Close price

Steps Taken:

Downloaded stock data

Added a column for the next day’s closing price

Trained a Random Forest Regressor

Compared predicted vs. actual prices

Calculated Mean Squared Error (MSE)

Tools Used: Python, Pandas, Matplotlib, yfinance, Scikit-learn

❤️ Task 3: Heart Disease Prediction

Goal: Predict whether a person has heart disease based on health indicators.

Dataset:

Source: Kaggle — Heart Disease UCI Dataset

Target:

1 = Heart disease

0 = No heart disease

Steps Taken:

Loaded dataset

Split into training (80%) and testing (20%) sets

Trained two models:

Logistic Regression

Decision Tree

Evaluated using:

Accuracy

Classification Report

Confusion Matrix

ROC Curve & AUC

Identified important features using Decision Tree

Results:

Model	Accuracy	AUC
Logistic Regression	XX%	X.XX
Decision Tree	XX%	X.XX

(Replace XX% and X.XX with your results)

Tools Used: Python, Pandas, Matplotlib, Scikit-learn

📂 Files

Task1_Iris_Exploration.ipynb

Task2_StockPrediction.ipynb

Task3_HeartDisease.ipynb

heart.csv (for Task 3)
