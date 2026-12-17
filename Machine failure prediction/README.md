# SIGAI_M01 – Machine Failure Prediction

## About the Project

This project focuses on predicting machine failures using the AI4I 2020 Predictive Maintenance Dataset. The main objective is to build a machine learning model that can predict whether a machine is likely to fail based on its operating conditions. This is a binary classification problem where the target variable is `Machine failure`, with 0 representing no failure and 1 representing machine failure.

The dataset contains 10,000 records and 14 columns, including information about machine type, air temperature, process temperature, rotational speed, torque and tool wear. The project involves understanding the data, performing exploratory data analysis, preparing useful features, training different classification models and evaluating their performance.

## Q1 – Compare and Choose

In this question, I worked on building and comparing different machine learning models to predict machine failures. First, I separated the input features and the target variable. I also avoided using columns such as `UDI`, `Product ID`, `TWF`, `HDF`, `PWF`, `OSF` and `RNF` as predictors. The first two were identifiers, while the remaining columns directly indicated specific failure modes and could cause data leakage.

Since machine failures represented only a small percentage of the dataset, I handled the class imbalance using class weighting during model training. I trained three classification models: Logistic Regression, Decision Tree and Random Forest. I used RandomizedSearchCV to tune the model hyperparameters and improve their performance. The models were compared using accuracy, precision, recall, F1-score, ROC-AUC, PR-AUC and confusion matrices.

After comparing the results, Random Forest was selected as the best-performing model. I used validation data to select a classification threshold of approximately 0.411 by maximising the F1-score. I then evaluated the selected model on the untouched test dataset to check its generalization performance.

## Q2 – Understand and Prepare

In this question, I explored the dataset to understand its structure, features and data quality. I checked the number of records and columns, missing values, duplicate records, data types and unusual values. The dataset contained 10,000 records and 14 columns, with no missing values or duplicate records.

I also studied the target variable, `Machine failure`, to understand the distribution of failed and non-failed machines. Only around 3.39% of the records represented machine failures, showing that the dataset was highly imbalanced. I examined the available features and identified which columns were useful for predicting machine failure. Identifier columns and failure-mode indicator columns were excluded from the model inputs to avoid misleading predictions and data leakage.

This preparation helped me understand the dataset better and ensured that only suitable input features were used during model development.

## Q3 – Explore and Build

In this question, I performed exploratory data analysis to understand the relationships between different machine operating conditions and machine failures. I created six visualizations: machine failure distribution, failure rate by machine type, torque distribution, rotational speed versus torque, tool wear versus machine failure and a correlation heatmap.

From these visualizations, I explored how machine type, torque, rotational speed, tool wear and other operating conditions were related to machine failure. I also identified patterns and relationships between the numerical features to better understand the dataset.

Apart from the original features, I created three additional features: Temperature Difference, Mechanical Power and Tool Wear Torque. These features were introduced to represent relationships between existing machine measurements that might be useful for failure prediction.

To check whether these engineered features improved the model, I compared the original and engineered feature sets using cross-validation with PR-AUC as the evaluation metric. The original features achieved a PR-AUC of approximately 0.767, while the engineered features achieved approximately 0.900. This showed that the additional features provided useful information for identifying machine failures.

I also used a Scikit-learn Pipeline with a ColumnTransformer to perform preprocessing. Numerical features were scaled using StandardScaler, while the categorical machine type feature was encoded using OneHotEncoder. Using a pipeline helped keep preprocessing consistent and prevented data leakage between training and evaluation data.

## Final Model Performance

After model selection and threshold tuning, the final Random Forest model was evaluated on the test dataset.

The model achieved approximately 99% accuracy, 95% precision, 82% recall and 88% F1-score. It also achieved a ROC-AUC of approximately 0.981 and a PR-AUC of approximately 0.898.

The final confusion matrix was:

- True Negatives: 1929
- False Positives: 3
- False Negatives: 12
- True Positives: 56

The model correctly identified 56 out of 68 actual machine failures, while missing 12 failures and producing 3 false alarms. These results show that the model performed well on unseen data, although identifying every actual failure remains a challenge.

## Conclusion

Through this project, I learned the complete process of developing a machine learning classification model, starting from understanding and preparing the dataset to training, tuning and evaluating different models. I understood the importance of handling imbalanced datasets, selecting suitable evaluation metrics, avoiding data leakage and using validation data for model selection.

I also learned how feature engineering can improve model performance and how Scikit-learn Pipelines help organise preprocessing and model training. Overall, this project helped me gain practical experience in applying machine learning techniques to a predictive maintenance problem.
