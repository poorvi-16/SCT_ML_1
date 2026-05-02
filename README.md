# House Price Prediction using Machine Learning

## Overview

This project implements a Linear Regression model to predict house prices based on key features such as square footage, number of bedrooms, and number of bathrooms.

The goal is to understand how machine learning can be applied to real-world regression problems using structured data.

---

## Dataset

* Source: Kaggle - House Prices: Advanced Regression Techniques
* Features used:

  * GrLivArea (Above ground living area)
  * BedroomAbvGr (Number of bedrooms)
  * FullBath (Number of bathrooms)
* Target:

  * SalePrice

---

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib

---

## Model Used

* Linear Regression
* Random Forest

---

## Workflow

1. Data Loading and Exploration
2. Feature Selection
3. Handling Missing Values
4. Train-Test Split
5. Model Training
6. Prediction
7. Model Evaluation
8. Model comparision

---

## Results

* Mean Squared Error (MSE): 2806426667.247853
* R² Score: 0.6341189942328371

---

## 📊 Model Comparison

| Model             | R² Score           | MSE                |
|-------------------|--------------------|--------------------|
| Linear Regression | 0.7610284025418284 | 1832990106.7567866 |
| Random Forest     | 0.8493278738027057 | 1155704358.263713  |

---

### Key Insight:
Random Forest performed better than Linear Regression because it can capture non-linear relationships between features like house quality and price.

---

## Visualizations

### Square Footage vs Price

![Scatter Plot](images/scatter_plot.png)

### Predicted vs Actual Prices

![Prediction](images/prediction_vs_actual.png)

### Model Comparision

![Comparision](images/model_comparision.png)

---

## Future Improvements

* Use all features from dataset
* Apply feature engineering
* Try advanced models (Random Forest, XGBoost)

---

## Author

Machine Learning Intern @ SkillCraft Technology
