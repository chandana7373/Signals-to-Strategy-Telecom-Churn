# Signals-to-Strategy-Telecom-Churn
An end-to-end analytics project leveraging exploratory data analysis and predictive modeling in R to uncover key drivers of telecom customer churn and translate data signals into actionable business strategies.

# Signals to Strategy: Telecom Customer Churn Analysis

## Overview
This project focuses on analyzing and predicting customer churn in the telecom industry using real-world customer and demographic data. The objective is to identify key factors influencing churn and build predictive models that support data-driven customer retention strategies.

## Business Problem
Customer churn directly impacts revenue and growth in subscription-based industries. By understanding churn drivers and predicting at-risk customers, telecom companies can proactively design targeted retention initiatives.

## Dataset
- Telecom Customer Churn Dataset (7,043 customers, 38 features)
- Zip Code Population Dataset for demographic enrichment  
Source: Kaggle (Maven Analytics)

## Methodology
- Data cleaning and preprocessing
- Exploratory Data Analysis (EDA)
- Statistical analysis of customer behavior
- Predictive modeling using:
  - Logistic Regression
  - LASSO Regression
  - Ridge Regression
- Model evaluation using ROC curve and AUC

## Key Insights
- Month-to-month contracts show significantly higher churn rates
- Longer customer tenure strongly correlates with retention
- Younger customers and high-density urban areas exhibit higher churn
- Payment methods and service usage patterns influence churn behavior

## Tools & Technologies
- R
- tidyverse, ggplot2
- glm, glmnet
- pROC

## Outcomes
The logistic regression model achieved an AUC of 0.82, indicating strong performance in distinguishing between churned and retained customers. Insights from this analysis can help businesses design targeted and proactive customer retention strategies.

## Author
Hari Chandana Yalavarthi  
Graduate Student – Project Management & Analytics
