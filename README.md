Telco Customer Churn Prediction

 1. Project Overview
This project focuses on predicting customer churn in a telecommunications company using Machine Learning.

The project uses the Telco Customer Churn dataset to analyze customer information and predict whether a customer will leave the company or continue using its services.

 2. Problem Statement
Customer churn is a major challenge for telecommunication companies. Losing customers can affect business growth and revenue.

This project aims to analyze customer data and predict customer churn using Logistic Regression. It helps identify customers who are likely to leave the company.

 3. Project Features
- Load and explore the Telco Customer Churn dataset.
- Display the first five rows of the dataset.
- Select important customer features.
- Handle missing values.
- Convert TotalCharges into numeric format.
- Split data into training and testing sets.
- Build a Logistic Regression model.
- Predict customer churn.
- Calculate model accuracy.
- Display the confusion matrix.
- Visualize actual results and the sigmoid curve.

 4. Dataset Description
**Dataset Name:** Telco Customer Churn

**Dataset Size:** 7,043 rows and 21 columns.

Important features used in this project:

- Tenure
- MonthlyCharges
- TotalCharges
- Contract
- InternetService
- Churn (Target Variable)

 5. Tech Stack
- **Programming Language:** Python
- **Platform:** Google Colab
- **Libraries:**
  - NumPy
  - Pandas
  - Matplotlib
  - Scikit-learn
- **Machine Learning Algorithm:** Logistic Regression

 6. Data Preprocessing
- Missing numerical values are filled using the median.
- Missing categorical values are filled using the mode.
- TotalCharges is converted into numeric format.
- The dataset is divided into training and testing data.

 7. Model Building
Logistic Regression is used to predict whether a customer will leave the company or stay.

The dataset is divided into:
- 80% Training Data
- 20% Testing Data

 8. Model Evaluation
The model performance is evaluated using:

- Accuracy Score
- Confusion Matrix
- Actual and Predicted Results

 9. Visualization

A scatter plot is used to display actual churn results, and a sigmoid curve is plotted to visualize predicted churn probability.

10. Expected Outcome

The project helps predict customer churn and understand customer behavior using Machine Learning techniques.

11. Conclusion

This project demonstrates how Logistic Regression can be applied to customer churn prediction. It provides an understanding of data preprocessing, model training, prediction, evaluation, and visualization.

12. Project Status

Week 2 - Data Preprocessing and Logistic Regression Model Development
