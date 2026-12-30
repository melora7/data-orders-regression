# Olist Orders — Linear Regression

## Project Overview

This project explores the relationship between delivery-related factors and customer review scores using Linear Regression.

The analysis uses the Olist e-commerce dataset and focuses on understanding how delivery time, delivery delays, order characteristics, and seller-customer distance relate to customer satisfaction.

## Objectives

- Explore relationships between numerical variables and review scores.
- Build and interpret simple Linear Regression models.
- Develop a Multiple Linear Regression model using several predictors.
- Examine model coefficients and their relationships with the target variable.
- Evaluate model performance using residual analysis and RMSE.

## Methods & Techniques

- Exploratory Data Analysis (EDA)
- Correlation analysis
- Simple Linear Regression
- Multiple Linear Regression
- Feature selection
- Feature standardization (Z-score)
- Residual analysis
- Root Mean Squared Error (RMSE)

## Models

Four regression models were explored:

1. **Model 1:** Review score predicted by waiting time.
2. **Model 2:** Review score predicted by delivery delay.
3. **Model 3:** Review score predicted by waiting time and delivery delay.
4. **Model 4:** Multiple Linear Regression using delivery, order, price, freight, and distance-related features.

The fourth model achieved an in-sample R² of approximately **0.145** and an RMSE of approximately **1.188**.

## Key Findings

- Waiting time showed a negative relationship with review scores.
- Delivery delays were also negatively associated with review scores.
- Combining multiple predictors improved the model's explanatory power.
- The final model explained approximately 14.5% of the variation in review scores.
- The residual analysis helped evaluate the model's prediction errors and limitations.

## Limitations

Review scores are discrete values ranging from 1 to 5. Linear Regression produces continuous predictions, which may not always be appropriate for an ordinal target variable.

The relatively low R² also indicates that the selected features do not explain most of the variation in customer reviews.

## Tools & Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Statsmodels
- Scikit-learn
- Jupyter Notebook

## Project Structure

```text
data-orders-regression/
├── orders_regression.ipynb
└── README.md
```

## Conclusion

This project demonstrates the application of Linear Regression to an e-commerce customer satisfaction problem, from exploratory analysis and feature selection to model evaluation and interpretation.
