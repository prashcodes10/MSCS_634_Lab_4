# MSCS 634 – Lab 4  
## Regression Techniques and Regularization using the Diabetes Dataset  

---

## Overview

This lab explores multiple regression techniques and regularization methods using the Diabetes dataset available in scikit-learn.  

The objective of this lab is to implement and evaluate different regression models to predict disease progression based on medical and physiological features. Additionally, the lab demonstrates how regularization techniques help prevent overfitting and improve model generalization.

---

## Objectives

The lab focuses on:

- Implementing Simple Linear Regression  
- Implementing Multiple Linear Regression  
- Implementing Polynomial Regression  
- Applying Ridge Regression (L2 Regularization)  
- Applying Lasso Regression (L1 Regularization)  
- Evaluating model performance using:
  - Mean Absolute Error (MAE)
  - Mean Squared Error (MSE)
  - Root Mean Squared Error (RMSE)
  - R-squared (R²)
- Visualizing model predictions  
- Comparing model performance and analyzing overfitting behavior  

---

## Dataset Description

The Diabetes dataset contains 442 samples and 10 baseline medical features including:

- Age  
- Sex  
- Body Mass Index (BMI)  
- Blood Pressure  
- Six blood serum measurements  

The target variable represents a quantitative measure of disease progression one year after baseline.

The dataset is pre-cleaned and contains no missing values.

---

## Models Implemented

### Simple Linear Regression
- Used BMI as a single predictor.  
- Demonstrated underfitting due to limited feature usage.  

### Multiple Linear Regression
- Used all available features.  
- Significantly improved R² compared to simple regression.  
- Served as a strong baseline model.  

### Polynomial Regression
- Applied degree-2 polynomial transformation.  
- Improved training performance.  
- Demonstrated risk of overfitting at higher polynomial degrees.  

### Ridge Regression (L2 Regularization)
- Penalized large coefficients.  
- Reduced model variance.  
- Improved generalization stability.  

### Lasso Regression (L1 Regularization)
- Shrunk some coefficients to zero.  
- Performed automatic feature selection.  
- Produced a simpler and interpretable model.  

---

## Evaluation Metrics

All models were evaluated using:

- **MAE** – Measures average absolute prediction error.  
- **MSE** – Penalizes larger errors more heavily.  
- **RMSE** – Interpretable version of MSE in original units.  
- **R²** – Measures proportion of variance explained by the model.  

These metrics provided a comprehensive comparison of model performance.

---

## Key Insights

- Using only one feature resulted in underfitting.  
- Multiple regression significantly improved predictive accuracy.  
- Polynomial regression increased model flexibility but risked overfitting.  
- Ridge regression stabilized coefficient magnitudes and reduced variance.  
- Lasso regression simplified the model through feature selection.  
- Moderate regularization (Ridge with appropriate alpha) provided the best balance between bias and variance.  

---

## Overfitting and Regularization Observations

- Increasing polynomial degree decreased training error but increased test error.  
- Larger alpha values in Ridge and Lasso increased bias and reduced variance.  
- Excessive regularization caused underfitting.  
- Proper tuning of alpha improved generalization performance.  

This lab clearly demonstrated the bias–variance tradeoff in regression modeling.

---

## Challenges Faced

- Selecting an appropriate polynomial degree.  
- Choosing optimal alpha values for Ridge and Lasso.  
- Interpreting differences between L1 and L2 regularization.  
- Balancing model complexity and generalization.  
