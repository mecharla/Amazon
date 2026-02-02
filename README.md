# Amazon
End-to-End Machine Learning Project on Amazon Sales Data Using Python 
📌 Project Overview

Machine learning delivers real business value when it transforms raw data into actionable insights.
This project demonstrates a complete end-to-end machine learning workflow using an Amazon-style e-commerce sales dataset.

The objective is to predict the total order amount and analyze the factors that drive revenue, using structured transactional data.

🎯 Business Objectives

This project answers key business questions such as:

Which factors influence the final order amount?

How do discounts, taxes, and shipping costs affect revenue?

Can total transaction value be predicted accurately?

What insights can improve sales and pricing strategies?

📂 Dataset Description

Total Records: 100,000 transactions

Total Features: 20

Data Type: Synthetic but realistic Amazon-style transaction data

Feature Categories
Category	Description
Order Details	Order date, status, and seller information
Customer Information	Customer location and demographics
Product Information	Product category, brand, and quantity
Pricing & Revenue	Unit price, discount, tax, shipping, total amount
Payment Details	Payment method used

The dataset reflects realistic customer behavior and operational processes, making it suitable for machine learning and business analysis.

🧹 Data Preprocessing
Date Feature Engineering

Order dates were decomposed into:

Order Year

Order Month

Order Day

This allows the model to capture seasonal and temporal patterns, such as higher sales during specific months.

Removal of Irrelevant Features

Unique identifiers (such as Order ID and Customer ID) were removed to prevent:

Data leakage

Model memorization

Overfitting

Only features with predictive value were retained.

Missing Value Handling

Although the dataset contained no missing values, safeguards were added:

Numerical values → filled with median

Categorical values → filled with "Unknown"

This ensures robustness for real-world deployment.

📊 Exploratory Data Analysis (EDA)
Numerical Insights

Quantity ranges from 1 to 5, with an average of around 3

Unit price spans low-cost to premium products

Total order amount shows wide variance, reflecting realistic purchasing behavior

Categorical Insights

Limited cardinality across categories, brands, payment methods, and countries

No high-cardinality issues that could negatively impact model performance

Target Variable Distribution

The total transaction amount shows a slight right skew, making tree-based models like Random Forest a strong choice.

⚙️ Feature Engineering

Target variable: Total Order Amount

Input features include pricing, quantity, tax, shipping, location, and temporal attributes

Features were divided into:

Numerical features (scaled)

Categorical features (one-hot encoded)

🔀 Train–Test Split

80% Training Data

20% Testing Data

This ensures unbiased evaluation on unseen data.

🏗️ Model Selection
Why Random Forest Regressor?

Handles non-linear relationships effectively

Resistant to overfitting

Performs well with mixed feature types

Requires minimal hyperparameter tuning

A unified pipeline was used to combine preprocessing and model training into a single workflow.

📈 Model Evaluation

The model was evaluated using standard regression metrics:

Metric	Value
Mean Absolute Error (MAE)	~3.88
Root Mean Squared Error (RMSE)	~6.40
R² Score	~0.9999
Interpretation

Predictions are extremely close to actual values

High R² score indicates almost all variance is explained

Expected due to deterministic pricing logic in synthetic data

📤 Submission Output

The final output file contains:

Order ID

Predicted Total Order Amount

This format is suitable for:

Model evaluation systems

Stakeholder reporting

Downstream analytics workflows

✅ Conclusion

This project demonstrates a production-ready machine learning workflow, covering:

Data preprocessing

Exploratory data analysis

Feature engineering

Model training and evaluation

Business-focused interpretation of results

It prepares practitioners for real-world machine learning applications in e-commerce and analytics.

🚀 Future Enhancements

Hyperparameter optimization

Feature importance analysis

Recommendation system integration

FastAPI / Flask model deployment

Dashboard visualization

