# SIGAI_M02 – Hospital Stay and Readmission Prediction

## About the Project

This project focuses on predicting the number of days a patient stays in a hospital and whether the patient will be readmitted within 30 days. I used the Diabetes 130-US Hospitals dataset, which contains information about diabetic patients admitted to hospitals between 1999 and 2008.

The project involves two different machine learning problems: regression and classification. I used Linear Regression to predict the number of days a patient stays in the hospital and Logistic Regression to predict whether a patient will be readmitted within 30 days.

## Dataset

The dataset used for this project is the Diabetes 130-US Hospitals Dataset, and the main file is `diabetic_data.csv`.

The two target variables are:
- `time_in_hospital` – Number of days a patient stays in the hospital.
- `readmitted` – Used to identify whether a patient was readmitted within 30 days.

I selected seven numerical features related to laboratory procedures, medical procedures, medications, outpatient visits, emergency visits, inpatient visits and diagnoses. For the classification task, I also included `time_in_hospital` as an additional feature.

## Q1 – Compare and Generalize

In this question, I worked with both Linear Regression and Logistic Regression to understand how they perform on different prediction problems. Linear Regression was used to predict the number of days a patient stays in the hospital, while Logistic Regression was used to predict whether a patient would be readmitted within 30 days. I created separate training and testing datasets for both tasks and used a fixed random state to make the results reproducible. I also used stratified splitting for the classification problem to maintain the distribution of the target classes. I compared the models using suitable evaluation metrics and analysed their performance on unseen data to understand how well they generalize.

## Q2 – Understand Targets and Model Choice

In this question, I explored the dataset and understood the two target variables used for prediction. The first target, `time_in_hospital`, represents the number of days a patient stays in the hospital and is a numerical value. The second target was created from the original `readmitted` column to identify readmissions within 30 days. I converted it into a binary variable, where `<30` was represented as 1 and the remaining categories were represented as 0. I also explored the selected features and their relationships with the target variables using statistical analysis, correlation and visualizations. Based on the type of prediction required, I selected Linear Regression for predicting hospital stay duration and Logistic Regression for predicting readmission.

## Q3 – Linear Regression

In this question, I developed a Linear Regression model to predict the number of days a patient stays in the hospital. I used seven numerical input features related to laboratory procedures, medical procedures, medications, outpatient visits, emergency visits, inpatient visits and diagnoses. First, I created a baseline model using DummyRegressor to understand how a simple prediction approach performs. Then, I trained the Linear Regression model and evaluated it using Mean Absolute Error (MAE), Mean Squared Error (MSE), Root Mean Squared Error (RMSE) and R-squared. I also examined the model coefficients and intercept to understand how different features influenced the predictions. To study the prediction errors, I created actual-versus-predicted plots and residual plots. Finally, I manually calculated the MSE for five sample predictions to understand how the evaluation metric works.

## Q4 – Logistic Regression

In this question, I developed a Logistic Regression model to predict whether a patient would be readmitted within 30 days. I used the seven selected numerical features along with `time_in_hospital` as an additional input feature. I converted the original readmission column into a binary target, where 1 represented readmission within 30 days and 0 represented the remaining categories. Since the target classes were imbalanced, I used class weighting to help the model learn from the less frequent positive class. I also applied StandardScaler for feature scaling and used a Scikit-learn Pipeline to combine preprocessing and model training. I compared the model with a DummyClassifier baseline and evaluated its performance using accuracy, precision, recall, F1-score, ROC-AUC and a confusion matrix. I selected a suitable classification threshold using validation data and examined the coefficients and odds ratios to understand the influence of different features. I also manually calculated the readmission probability for a sample patient to understand how the model makes predictions.

## Important Dataset Note

The original dataset contains three readmission categories: `<30`, `>30` and `NO`. In this project, I used `<30` to identify readmissions within 30 days and grouped the other two categories as 0. The dataset does not provide a separate label specifically for readmission within one week.

## Conclusion

Through this project, I learned how regression and classification are used for different prediction problems. I gained practical experience in exploring and preparing a dataset, selecting useful features, building baseline models, training Linear and Logistic Regression models and evaluating their performance. I also understood the importance of handling imbalanced data, scaling numerical features, selecting suitable classification thresholds and testing models on unseen data.

Overall, this project helped me understand how machine learning techniques can be applied to healthcare-related data to study hospital stay duration and patient readmission.
