# 🍷 Wine Quality Prediction using Machine Learning

A complete **Machine Learning Classification** project that predicts the quality of red wine using its physicochemical properties. This project demonstrates an end-to-end machine learning workflow including data preprocessing, exploratory data analysis (EDA), feature engineering, model training, evaluation, and comparison of multiple classification algorithms.

---
      
## 📌 Project Overview

Wine quality is influenced by several physicochemical properties such as acidity, alcohol content, density, sulphates, and pH. The objective of this project is to build a supervised machine learning model capable of classifying wine as **Good** or **Bad** based on these chemical characteristics.

Three machine learning algorithms were trained and evaluated:

* Random Forest Classifier
* Stochastic Gradient Descent (SGD) Classifier
* Support Vector Classifier (SVC)

The models were compared using multiple evaluation metrics to identify the most suitable model for deployment.

---

# 🎯 Objectives

* Perform data quality assessment
* Conduct Exploratory Data Analysis (EDA)
* Analyze feature correlations
* Handle class imbalance through feature engineering
* Build multiple machine learning classification models
* Compare model performance
* Identify important features affecting wine quality
* Recommend the best model for deployment

---

# 📂 Dataset

**Dataset:** Red Wine Quality Dataset

**Source:** UCI Machine Learning Repository

### Dataset Summary

| Attribute       | Value     |
| --------------- | --------- |
| Records         | ~1,600    |
| Features        | 11        |
| Target Variable | Quality   |
| Data Type       | Numerical |
| Missing Values  | None      |

### Features

* Fixed Acidity
* Volatile Acidity
* Citric Acid
* Residual Sugar
* Chlorides
* Free Sulfur Dioxide
* Total Sulfur Dioxide
* Density
* pH
* Sulphates
* Alcohol

Target Variable:

* Wine Quality

---

# 🛠️ Tech Stack

* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib
* Seaborn
* Jupyter Notebook

---

# 📊 Project Workflow

## 1. Data Collection

* Imported the Wine Quality dataset.
* Loaded the data using Pandas.

---

## 2. Data Quality Assessment

Performed:

* Dataset inspection
* Data type verification
* Missing value analysis
* Duplicate record removal
* Descriptive statistics

---

## 3. Exploratory Data Analysis

The following analyses were performed:

* Distribution of all numerical features
* Wine quality distribution
* Correlation heatmap
* Feature-wise boxplots
* Statistical observations

Key findings:

* Alcohol shows a positive relationship with wine quality.
* Volatile acidity negatively impacts wine quality.
* The dataset is highly imbalanced.

---

## 4. Feature Engineering

The original wine quality scores were converted into a binary classification problem.

* Good Wine → Quality ≥ 7
* Bad Wine → Quality < 7

This transformation reduces class imbalance and simplifies the prediction task.

---

## 5. Data Preprocessing

* Feature selection
* Train-Test Split (80:20)
* Stratified Sampling
* Feature Scaling using StandardScaler (for SGD and SVC)

---

# 🤖 Machine Learning Models

The following supervised learning algorithms were trained and compared:

### Random Forest Classifier

* Ensemble learning algorithm
* Handles nonlinear relationships
* Provides feature importance
* No feature scaling required

---

### SGD Classifier

* Linear classifier
* Fast training
* Scalable for large datasets

---

### Support Vector Classifier

* Effective in high-dimensional spaces
* Robust decision boundaries
* Requires standardized features

---

# 📈 Model Evaluation

Models were evaluated using:

* Accuracy
* Precision
* Recall
* F1-Score
* Classification Report
* Confusion Matrix

---

# 🏆 Results

| Model                     | Accuracy   |
| ------------------------- | ---------- |
| Random Forest             | **89.34%** |
| Support Vector Classifier | 88.60%     |
| SGD Classifier            | 85.66%     |

### Best Performing Model

**Random Forest Classifier**

Reasons:

* Highest accuracy
* Best precision for predicting good-quality wines
* Strong overall performance
* Feature importance analysis
* Robust against overfitting

---

# 📉 Feature Importance

The Random Forest model identified the following features as the most influential in predicting wine quality:

* Alcohol
* Volatile Acidity
* Sulphates
* Density
* Citric Acid

---

# 📁 Project Structure

```text
Wine-Quality-Prediction/
│
├── Data/
│   └── winequality-red.csv
│
├── Notebook/
│   └── Wine_Quality_Prediction.ipynb
│
├── Images/
│   ├── Correlation_Heatmap.png
│   ├── Feature_Distributions.png
│   ├── Feature_Importance.png
│   └── Model_Comparison.png
│
├── requirements.txt
├── README.md
└── LICENSE
```

---

# 🚀 Installation

Clone the repository

```bash
git clone https://github.com/your-username/wine-quality-prediction-ml.git
```

Move into the project folder

```bash
cd wine-quality-prediction-ml
```

Install dependencies

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook

```bash
jupyter notebook
```

---

# 📦 Required Libraries

* pandas
* numpy
* matplotlib
* seaborn
* scikit-learn
* jupyter

---

# 💡 Future Improvements

* Hyperparameter tuning using GridSearchCV or RandomizedSearchCV
* Cross-validation for robust performance estimation
* Threshold optimization for imbalanced classification
* Experiment with XGBoost, LightGBM, and CatBoost
* Develop a multiclass classification model
* Deploy the model using Flask, FastAPI, or Streamlit
* Build an interactive dashboard for real-time wine quality prediction

---

# 📚 Learning Outcomes

Through this project, I gained practical experience in:

* Data Cleaning
* Exploratory Data Analysis
* Feature Engineering
* Machine Learning Classification
* Model Evaluation
* Model Comparison
* Data Visualization
* Python for Data Science
* Scikit-learn Workflow

---

# 🤝 Connect With Me

If you have suggestions or feedback, feel free to connect with me and explore my other data analytics and machine learning projects.

⭐ If you found this project helpful, consider giving the repository a star.
