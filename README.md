Loan Approval Prediction System


Project Overview

Built a Machine Learning classification model to predict whether a loan application will be approved or rejected based on applicant CIBIL score, annual income, loan amount, and asset values (4,269 applicant records).

Tech Stack

• Language: Python
• Libraries: Pandas, NumPy, Matplotlib, Seaborn, Scikit-Learn

Key Highlights & Workflow

• Data Cleaning: Stripped whitespace from column names/labels and handled negative asset values in residential_assets_value.
• Feature Engineering: Created total_assets (sum of residential, commercial, luxury, and bank assets) and loan_to_income_ratio to strengthen predictive power.
• Exploratory Data Analysis (EDA): Visualized approval distribution, CIBIL score thresholds, and income-to-loan relationships.
• Model Training & Evaluation: Trained and compared Logistic Regression, Decision Tree, and Random Forest classifiers using accuracy score and confusion matrix metrics.
