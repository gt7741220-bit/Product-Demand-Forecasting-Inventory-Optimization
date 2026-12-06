# **Product Demand Forecasting & Inventory Optimization System**

## 📌 Project Overview

This project focuses on analyzing historical product demand and developing a Machine Learning-based forecasting system to support better inventory planning and decision-making.

The system uses historical demand patterns, product information, inventory levels, and other relevant factors to predict product demand and generate useful business insights.

## 🎯 Project Objectives

- Analyze historical product demand.
- Perform data cleaning and preprocessing.
- Conduct Exploratory Data Analysis (EDA).
- Identify demand trends and patterns.
- Perform statistical analysis.
- Develop Machine Learning models for demand forecasting.
- Evaluate and compare model performance.
- Identify important features influencing product demand.
- Build an interactive Power BI dashboard.

## 🛠️ Technologies Used

| Category                | Technologies                  |
| ----------------------- | ----------------------------- |
| Programming Language    | Python                        |
| Data Analysis           | Pandas, NumPy                 |
| Data Visualization      | Matplotlib, Seaborn           |
| Statistics              | Descriptive Statistics, ANOVA |
| Machine Learning        | Scikit-learn                  |
| Dashboard               | Power BI                      |
| Development Environment | Google Colab                  |

## 📊 Project Workflow

1. Data Collection
2. Data Cleaning and Preprocessing
3. Exploratory Data Analysis (EDA)
4. Statistical Analysis
5. Feature Engineering
6. Machine Learning Model Development
7. Model Evaluation
8. Feature Importance Analysis
9. Power BI Dashboard Development

## 🤖 Machine Learning Models

The following Machine Learning algorithms were implemented and evaluated:

- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor

Random Forest was selected as the best-performing model based on the evaluation results.

## 📈 Model Performance

The Random Forest model achieved the following evaluation results:

| Evaluation Metric | Result |
| ----------------- | -----: |
| R² Score          |  0.866 |
| MAE               |  13.32 |
| RMSE              |  17.73 |

### Model Evaluation

- R² Score measures how much variation in demand is explained by the model.
- MAE measures the average absolute prediction error.
- RMSE measures prediction error while giving greater weight to larger errors.

The Random Forest model achieved an R² score of approximately 0.866 on the evaluated data.

## 📉 Power BI Dashboard

An interactive Power BI dashboard was developed to present important findings and insights.

The dashboard includes:

- Monthly Demand Trends
- Category-wise Demand Analysis
- Region-wise Demand Analysis
- Seasonal Demand Patterns
- Actual vs Predicted Demand
- Model Performance
- Inventory-related Insights

 ## 📊 Power BI Dashboard Preview
The following dashboard provides an interactive overview of product demand patterns and inventory analysis.
![Power BI Dashboard](dashboard_overview.png)

## 🎯 Project Outcomes

The project successfully demonstrates the application of Data Science and Machine Learning techniques to product demand forecasting.

Key outcomes include:

- Identified historical demand patterns across different product categories and regions.
- Analyzed the relationship between demand and various influencing factors.
- Developed and compared three Machine Learning models.
- Achieved an R² Score of 0.866 using Random Forest.
- Identified important demand-related features through feature importance analysis.
- Developed an interactive dashboard for presenting business insights.
- Demonstrated how predictive analytics can support inventory-related planning.

## ⚠️ Project Limitations

Despite providing useful insights, the project has certain limitations:

1. **Dataset Dependency:** Forecasting performance depends on the quality and completeness of the available historical dataset.

2. **Limited Historical Information:** Changes in future market conditions may not be fully represented by historical patterns.

3. **Feature Availability:** Prediction performance depends on the features available in the dataset.

4. **External Factors:** Sudden changes in customer behavior, market conditions, promotional activities, pricing, and unexpected events may affect actual demand.

5. **Model Limitations:** Random Forest performance may vary when applied to different datasets or substantially different demand conditions.

6. **Inventory Decision Dependency:** The model provides forecasting and analytical support but does not replace actual business inventory decisions.

## 🚀 Future Scope

The project can be further improved through the following developments:

1. **Additional Features:** Incorporate price changes, promotions, holidays, discounts, customer behavior, and market conditions.

2. **Advanced Forecasting Models:** Explore Gradient Boosting, XBoost, and other suitable time-series forecasting techniques.

3. **Hyperparameter Optimization:** Apply systematic hyperparameter tuning and cross-validation to improve model performance.

4. **Real-Time Forecasting:** Integrate regularly updated sales and inventory data to generate continuous demand predictions.

5. **Inventory Optimization:** Implement reorder-point analysis, safety-stock estimation, and stock-level monitoring.

6. **Enhanced Dashboard:** Add interactive forecasting views, additional filters, alerts, and inventory-related indicators.

7. **Application Deployment:** Develop a web-based application that allows users to upload updated datasets and generate demand predictions automatically.

## 💡 Key Learnings

Through this project, I gained practical experience in:

- Data Cleaning and Preprocessing
- Exploratory Data Analysis
- Statistical Analysis
- Feature Engineering
- Machine Learning Model Development
- Model Evaluation
- Feature Importance Analysis
- Data Visualization
- Power BI Dashboard Development
- Business Insights and Inventory Analysis

## 📂 Dataset

The project uses a historical inventory demand dataset
containing 76,000 records and 16 features.

Dataset File: Inventory GN.xlsx

Download the dataset directly from this repository.



