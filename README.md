# 📊 Task 2: Credit Risk Prediction
# 📌 Internship

DevelopersHub Corporation
Data Science & Analytics Internship

# 🎯 Objective

The objective of this task is to build a machine learning classification model that predicts whether a loan applicant is likely to default on a loan based on personal and financial information.

This helps financial institutions assess risk and make better lending decisions.

# 📂 Dataset

The dataset used for this task is the Loan Prediction Dataset available on Kaggle:

Loan Prediction Dataset

It contains applicant details such as:

Gender
Married status
Education
Income
Loan amount
Credit history
Loan status (Target variable)

# 🛠️ Tools & Libraries Used
Python
Pandas
NumPy
Matplotlib
Seaborn
Scikit-learn

# 📊 Project Workflow
1. Data Loading
Dataset loaded using Pandas (read_csv)
Basic structure explored using .head(), .shape, and .info()
2. Data Cleaning
Missing values were identified and handled using:
Mode for categorical columns
Median for numerical columns
Dataset was cleaned for consistent analysis
3. Exploratory Data Analysis (EDA)

The following visualizations were performed:

📌 Loan Amount Distribution

To understand how loan amounts are distributed among applicants.

📌 Education vs Loan Status

To analyze the impact of education on loan approval.

📌 Income Distribution

To understand applicant income patterns.

4. Data Preprocessing
Label encoding was applied to convert categorical variables into numerical format
Feature scaling was applied using StandardScaler to normalize data
5. Model Training

A Logistic Regression model was trained on the dataset:

Training set: 80%
Testing set: 20%
6. Model Evaluation

The model was evaluated using:

Accuracy Score
Confusion Matrix
Classification Report
# 📈 Results
The model achieved good accuracy in predicting loan status.
Confusion matrix showed correct classification of most cases.
Feature scaling improved model convergence and performance.
# 📊 Key Insights
Credit history plays a major role in loan approval.
Applicant income and loan amount influence risk prediction.
Education and marital status also impact loan decisions.
Logistic Regression is effective for baseline classification tasks.
# 🚀 Conclusion

This task successfully demonstrates the application of machine learning for credit risk prediction. Data preprocessing, visualization, and classification techniques were used to build a predictive model for loan default risk.

# Author

DevelopersHub Data Science Intern
Faiza Memon
(Replace with your name if required)
