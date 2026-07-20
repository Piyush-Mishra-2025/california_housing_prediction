# california_housing_prediction
The objective of this project is to predict California housing prices using various machine learning regression algorithms. Multiple models are trained and compared based on Mean Squared Error and R² Score to determine the best-performing algorithm.

# 🏠 California Housing Price Prediction

A machine learning regression project that predicts California housing prices using multiple supervised learning algorithms. The project compares the performance of different regression models and identifies the best-performing model based on evaluation metrics.

---

## 📖 Overview

This project demonstrates a complete machine learning workflow using the California Housing dataset.

The pipeline includes:

- Data preprocessing
- Missing value handling
- Categorical feature encoding
- Feature scaling
- Model training
- Hyperparameter tuning
- Performance evaluation
- Model comparison

The objective is to determine which regression algorithm provides the most accurate house price predictions.

---

## 📂 Dataset

**Dataset:** California Housing Dataset

### Features

- Longitude
- Latitude
- Housing Median Age
- Total Rooms
- Total Bedrooms
- Population
- Households
- Median Income
- Ocean Proximity

### Target

- **Median House Value**

---

## ⚙️ Technologies Used

- Python 3
- Google Colab
- Pandas
- Matplotlib
- Scikit-Learn

---

## 🧠 Machine Learning Models

The following regression models were implemented and compared:

- Linear Regression
- Decision Tree Regressor
- K-Nearest Neighbors (KNN)
- Random Forest Regressor
- Support Vector Regressor (SVR)

---

## 🔧 Data Preprocessing

The preprocessing pipeline includes:

- Missing value imputation using the median
- One-hot encoding of categorical variables
- Train-Test Split (80:20)
- Feature scaling using StandardScaler
- Hyperparameter tuning using GridSearchCV (5-fold Cross Validation)

---

## 📊 Model Performance

| Model | MSE | R² Score |
|-------|------------:|---------:|
| Linear Regression | 4,908,476,721.16 | 0.6254 |
| Decision Tree | 4,766,379,581.68 | 0.6363 |
| KNN | 3,390,470,173.07 | 0.7413 |
| **Random Forest** | **2,398,820,115.38** | **0.8169** |
| SVR | 13,651,849,414.18 | -0.0418 |

---

## 🎯 Hyperparameter Tuning

GridSearchCV was used to optimize the K-Nearest Neighbors model.

**Best Parameters**

```python
{
    'metric': 'manhattan',
    'n_neighbors': 9,
    'weights': 'distance'
}
```

**Best Cross Validation R²**

```
0.7407
```

---

## 🏆 Best Performing Model

**Random Forest Regressor**

- Lowest Mean Squared Error
- Highest R² Score (0.8169)

This model produced the most accurate predictions among all evaluated algorithms.

---

## 🚀 How to Run

1. Clone this repository

```bash
git clone https://github.com/yourusername/california-house-price-prediction.git
```

2. Open the notebook in Google Colab or Jupyter Notebook.

3. Upload `housing.csv`.

4. Run all notebook cells.

---

## 📁 Project Structure

```
California-House-Price-Prediction/
│
├── california_house_prediction.ipynb
├── housing.csv
├── README.md
└── requirements.txt
```

---

## 📚 Machine Learning Concepts Demonstrated

- Data Cleaning
- Missing Value Imputation
- One-Hot Encoding
- Feature Scaling
- Train-Test Split
- Supervised Learning
- Regression Analysis
- Hyperparameter Optimization
- Cross Validation
- Model Evaluation
- Model Comparison

---

## 🔮 Future Improvements

- Add XGBoost and LightGBM
- Perform Feature Importance Analysis
- Hyperparameter tuning for Random Forest and SVR
- Build a Streamlit web application
- Save the trained model using Joblib
- Deploy the model

---

## 👨‍💻 Author

Piyush Mishra
Electronics & Communication Engineering Student
