# Life-Expectancy Analysis

Project Overview

This project analyzes global life expectancy trends using data from the World Health Organization (WHO) and the United Nations. It explores economic, health, demographic, and social factors influencing lifespan, and builds machine learning models to predict life expectancy.

---

Goals

-Understand factors affecting life expectancy across countries
-Perform Exploratory Data Analysis (EDA) and visualize trends
-Preprocess and clean real-world health and economic data
-Build and evaluate predictive ML models
-Identify most influential variables for lifespan improvement
-Provide actionable insights for policy makers & researchers.

---

Dataset

Rows: 2,938,
Columns: 22,
Countries: 193,
Years: 2000–2015,

Key Features:

Life expectancy (target),
GDP per capita,
Adult & infant mortality,
Schooling (years),
HIV/AIDS prevalence,
Vaccination coverage,
BMI, Alcohol consumption,
Healthcare expenditure,
Country development status,
Income composition index.

---

Project Workflow

-Load and inspect dataset, 
-Handle missing values & outliers, 
-Encode categorical features,
-Feature scaling, 
-Exploratory Data Analysis (EDA):
Trend analysis,
Correlation heatmaps,
Relationship visualizations,
-Train/test split, 
-Model training & evaluation, 
-Feature importance ranking.

---

Exploratory Data Analysis

-Higher schooling, GDP, and income index → higher life expectancy
-Higher adult & infant mortality → lower life expectancy
-Developed countries show significantly longer lifespans
-Immunization programs strongly influence population health
-Global life expectancy improved steadily from 2000–2015

---

Machine Learning Models

-Random Forest Regressor
-Extra Trees Regressor
-Gradient Boosting
-XGBoost

---

Results

-R² Score: ~0.96
-RMSE: ~1.9
-Excellent predictive accuracy

---

Technologies Used

-Language: Python
-Libraries: Pandas, NumPy, Matplotlib, Seaborn, Scikit-Learn, XGBoost
-Tools: Jupyter Notebook / VS Code / Kaggle
-ML Techniques: Regression, Model tuning, Feature importance
