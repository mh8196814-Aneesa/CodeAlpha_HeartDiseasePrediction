&nbsp;**CodeAlpha\_HeartDiseasePrediction:**



Heart Disease Prediction using Machine Learning:  

Task 1 – Machine Learning Internship at CodeAlpha



&nbsp;Project Overview:



This project develops a supervised machine learning pipeline to predict the presence of heart disease in patients using clinical and demographic features. It fulfills Task 1: Disease Prediction from Medical Data in the CodeAlpha Machine Learning Internship.



The primary objective is to create reliable, interpretable classification models for early heart disease detection, emphasizing high recall (to minimize false negatives/missed cases) and strong discriminative power (measured by ROC-AUC).



&nbsp;Dataset:

&nbsp;Name: Heart Disease Cleveland UCI (processed version)

&nbsp;Source: \[Kaggle – cherngs/heart-disease-cleveland-uci](https://www.kaggle.com/datasets/cherngs/heart-disease-cleveland-uci)

&nbsp;Samples: 303 patients

&nbsp;Features: 13 input features (age, sex, chest pain type, cholesterol, etc.)

&nbsp;Target: Binary classification (0 = No heart disease, 1 = Heart disease present)



&nbsp;Key Features \& Methodology:



&nbsp;Preprocessing:

&nbsp;  Imputation of missing values (median/mode)

&nbsp;  One-hot encoding for categorical variables

&nbsp;  Standardization of numerical features

&nbsp;  Stratified 80/20 train-test split



&nbsp;Exploratory Data Analysis (EDA):

&nbsp;  Distribution plots, correlation heatmap

&nbsp;  Insights into key risk factors (age, chest pain, exercise angina, etc.)



&nbsp;Models Evaluated:

&nbsp;  Logistic Regression (interpretable baseline)

&nbsp;  Support Vector Machine (SVM)

&nbsp;  Random Forest (ensemble, non-linear)

&nbsp;  XGBoost (gradient boosting – frequently the top performer)



&nbsp;Advanced Pipeline:

&nbsp; - Scikit-learn Pipeline + ColumnTransformer

&nbsp; - 5-fold cross-validation

&nbsp; - Feature importance visualization



\- Evaluation Metrics:

&nbsp; - Accuracy, Precision, Recall, F1-Score, ROC-AUC

&nbsp; - Confusion Matrix \& ROC Curve



&nbsp;Results Summary



The models were trained and evaluated on the test set. XGBoost consistently delivered the best balance of performance.



Logistic Regression Classification Report:





Model Comparison Table:



| Model              | Test Accuracy | ROC-AUC | Precision (Class 1) | Recall (Class 1) | F1-Score (Class 1) |



| Logistic Regression| 92.00%        | 0.91    | 1.00                | 0.82             | 0.90               |

| SVM                | 90.00%        | 0.90    | 0.96                | 0.86             | 0.91               |

| Random Forest      | 91.67%        | 0.92    | 0.96                | 0.89             | 0.93               |

| XGBoost (Best)     | 93.33%        | 0.93    | 0.97                | 0.89             | 0.93               |



Top Features by Importance:



1\. ca – Number of major vessels colored by fluoroscopy  

2\. thal – Thalassemia status  

3\. cp – Chest pain type  

4\. oldpeak – ST depression induced by exercise  

5\. exang – Exercise-induced angina  

6\. thalach – Maximum heart rate achieved  







