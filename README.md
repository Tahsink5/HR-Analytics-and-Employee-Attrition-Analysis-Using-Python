                          HR Analytics & Employee Attrition Analysis Using Python
Project Overview

This project focuses on analyzing employee attrition, workforce trends, and recruitment performance using Python. It combines data analysis, machine learning, and an interactive Streamlit dashboard to provide HR insights.

<img width="1486" height="796" alt="Screenshot 2026-12-21 193327" src="https://github.com/user-attachments/assets/c93b1b57-c1b5-4e62-a066-2132bb709c41" />

Technologies Used

•	Python

•	Pandas & NumPy

•	Matplotlib

•	Scikit-learn

•	Streamlit

Dataset
The project uses two synthetically generated datasets:
•	Employee Dataset: 1,200 records
•	Recruitment Dataset: 850 applications
All data is synthetic, and no real employee information is used.

Project Objectives

•	Analyze employee attrition and workforce trends.

•	Perform exploratory data analysis (EDA).

•	Identify department-wise attrition patterns.

•	Analyze recruitment trends and hiring conversion rates.

•	Develop a machine learning model for attrition classification.

•	Create an interactive HR analytics dashboard.

Key Insights

•	Employee Attrition Prevalence: 9.58%

•	Average Monthly Salary: INR 55,889

•	Average Job Satisfaction: 3.12/5

•	Recruitment Conversion Rate: 12.12%

•	Average Time to Hire: 42.65 days

Machine Learning Model

Developed a Logistic Regression model using Scikit-learn to explore employee attrition patterns.

•	Algorithm: Logistic Regression

•	Accuracy: 63.67%

•	ROC AUC Score: 0.6549

•	Train-Test Split: 75:25
The model is intended for educational purposes and is not suitable for real-world employment decisions.

Streamlit Dashboard

Developed an interactive dashboard featuring:

•	Employee statistics and workforce analysis

•	Department-wise attrition analysis

•	Recruitment funnel visualization

•	Hiring performance metrics

•	Machine learning evaluation results

How to Run the Project

Step 1: Install Dependencies
pip install pandas numpy matplotlib scikit-learn streamlit
 
Step 2: Generate Dataset
python generate_data.py

Step 3: Run Streamlit Dashboard
streamlit run app.py
Replace app.py with the actual dashboard filename if different.

Conclusion
This project demonstrates practical skills in Python programming, data preprocessing, exploratory data analysis, machine learning, and interactive dashboard development.
It provides a hands-on approach to understanding workforce characteristics, employee attrition patterns, and recruitment effectiveness using synthetic HR datasets.
