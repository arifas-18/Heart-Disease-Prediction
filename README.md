# Heart Disease Prediction Using Machine Learning

## Project Overview

Heart disease is one of the leading causes of death worldwide. Early detection can help reduce the risk of severe complications and improve patient outcomes.  
This project focuses on building a **machine learning classification model** to predict whether a person has heart disease based on various medical attributes.

The project demonstrates an **end-to-end machine learning workflow**, including data preprocessing, exploratory data analysis (EDA), feature engineering, model training, and evaluation using multiple classification algorithms.

---

## Problem Statement

To develop a machine learning model that can accurately predict the presence of heart disease using patient health data such as age, cholesterol level, blood pressure, and other clinical features.

---

## Objectives

- Analyze patient health data to identify important patterns
- Perform data preprocessing and feature engineering
- Train multiple machine learning classification models
- Evaluate model performance using standard metrics
- Compare models and identify the best-performing one

---

## Dataset Description

The dataset consists of patient medical records, where each row represents a single individual with various health-related attributes.

### Key Features:
- Age  
- Sex  
- Chest pain type  
- Resting blood pressure  
- Cholesterol level  
- Fasting blood sugar  
- Resting ECG results  
- Maximum heart rate achieved  
- Exercise-induced angina  
- ST depression  
- Slope of ST segment  
- Number of major vessels  
- Thalassemia  

### Target Variable:
- **1** → Presence of heart disease  
- **0** → No heart disease  

---

## Data Preprocessing

The dataset was cleaned and prepared before model training. The following preprocessing steps were performed:

- Handled missing and inconsistent values
- Converted categorical variables into numerical format
- Ensured feature consistency
- Split data into training and testing sets

These steps helped improve data quality and model performance.

---

## Exploratory Data Analysis (EDA)

Exploratory Data Analysis was conducted to understand the structure and characteristics of the dataset.  
EDA included analyzing the distribution of the target variable, studying relationships between key medical features, and examining correlations among numerical attributes.

This analysis helped in identifying important predictors and guided model selection.

---

## Feature Engineering

Feature engineering techniques were applied to improve model performance, including transforming categorical features and preparing numerical variables for machine learning algorithms.

---

## Machine Learning Models Used

The following classification models were implemented and compared:

- **Logistic Regression**
- **Random Forest Classifier**
- **Gradient Boosting Classifier**

Each model was trained on the processed dataset and evaluated on unseen test data.

---

## Model Evaluation

Models were evaluated using the following metrics:

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC Score

These metrics helped assess both overall performance and the ability of the model to correctly identify heart disease cases.

---
## Model Performance

The final selected model was evaluated on the test dataset using standard classification metrics.

| Model Name            | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
|----------------------|----------|-----------|--------|----------|---------|
| Random Forest Classifier | 0.86     | 0.87      | 0.86   | 0.86     | 0.95    |

The model achieved a high ROC-AUC score of 0.95, indicating excellent discrimination between patients with and without heart disease. The high recall for positive cases demonstrates the model’s effectiveness in identifying patients at risk.

---

## Results

Among the models tested, the **Random Forest Classifier** achieved the best overall performance, providing a good balance between precision and recall.  
Ensemble models performed better than linear models, indicating the presence of non-linear relationships in the data.

---

## Tools & Technologies Used

- **Programming Language:** Python  
- **Libraries:**  
  - Pandas  
  - NumPy  
  - Scikit-learn  
  - Matplotlib  
  - Seaborn  
- **Environment:** Jupyter Notebook  
- **Version Control:** Git & GitHub  

---

## Conclusion

This project demonstrates the application of machine learning techniques in the healthcare domain to predict the presence of heart disease.  
It highlights the importance of data preprocessing, exploratory analysis, and model evaluation in building reliable predictive systems.

The project strengthened practical skills in data science, machine learning, and classification modeling.

---

## Future Improvements

- Perform hyperparameter tuning for improved accuracy
- Add more advanced models
- Deploy the model as a web application
- Integrate real-time patient data

---

## Acknowledgements

This project was developed as part of learning and practicing machine learning concepts using real-world healthcare data.



