# SIGAI_M03 – Steel Defect Classification

## About the Project

This project focuses on classifying different types of defects found in steel plates using machine learning. I used the Steel Plates Faults Dataset from the UCI Machine Learning Repository. The main aim was to build models that can identify the type of defect present in a steel plate based on its numerical features.

This is a multi-class classification problem involving seven different defect categories: Pastry, Z-Scratch, K-Scratch, Stains, Dirtiness, Bumps and Other Faults. I used Decision Tree and Random Forest classifiers to understand and compare their performance in identifying these defects.

## Dataset

The dataset used for this project is the Steel Plates Faults Dataset.

- Number of records: 1,941
- Number of input features: 27
- Number of defect categories: 7
- Target: Steel plate defect type

The dataset contains numerical information about steel plates, including pixel area, perimeter, luminosity, steel type, plate thickness and other measurements related to the defects.

## Q1 – Compare and Choose

In this question, I trained and compared two machine learning models: Decision Tree and Random Forest. I first separated the 27 input features from the seven target columns and converted the one-hot encoded target columns into a single categorical target variable containing the defect names. I divided the dataset into training, validation and testing sets using stratified splitting to maintain the distribution of defect categories. Both models were trained using the training data and evaluated on the validation data. I compared their performance using accuracy, macro precision, macro recall, macro F1-score and confusion matrices. I also examined the classification reports to understand how well each model performed for individual defect categories, especially the less frequent ones. Based on the validation macro F1-score, I selected the better-performing model and evaluated it on the separate test dataset to check its generalization performance.

## Q2 – Understand and Prepare

In this question, I explored the dataset to understand its structure, features and data quality. I checked the dataset dimensions, column information, statistical summary, missing values, duplicate records, data types, infinite values and unusual negative values. I also examined the seven target columns to verify that each record belonged to exactly one defect category. I converted these target columns into a single categorical target variable and counted the number of steel plates belonging to each defect type. I used the defect distribution to understand whether some categories were underrepresented compared to others. Finally, I separated the input features and target variable and prepared the dataset for model training. I also considered the need for class balancing and decided to use balanced class weights in both classifiers.

## Q3 – Explore and Build

In this question, I performed exploratory data analysis to understand the relationships between different steel plate features and defect categories. I created visualizations such as the defect distribution plot, feature distribution histograms, correlation heatmap, scatter plot of pixel area versus sum of luminosity and boxplot of steel plate thickness across defect categories. I also explored feature importance using a preliminary Random Forest model. These visualizations helped me understand the distribution of defect types, relationships between numerical features and differences across defect categories.

After exploring the data, I experimented with different configurations of Decision Tree and Random Forest models by changing parameters such as maximum tree depth, minimum samples per leaf and number of estimators. I compared the different configurations using validation accuracy and macro F1-score to understand how model settings affected performance. Finally, I examined the feature importance scores from the Random Forest model and identified the features that contributed most to its predictions.

## Conclusion

Through this project, I learned how to work with a multi-class classification problem and understand how different machine learning models perform on the same dataset. I gained practical experience in preparing one-hot encoded target variables, checking data quality, handling class imbalance, creating visualizations, training Decision Tree and Random Forest models and comparing their performance.

I also understood the importance of using separate training, validation and testing datasets, experimenting with model parameters and analysing feature importance. Overall, this project helped me gain a better understanding of classification techniques and how machine learning can be applied to identify defects in steel plates.
