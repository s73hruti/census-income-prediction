# Census Adult Income Prediction

## ▸ Overview

This project develops a machine learning classification system that predicts whether an individual's annual income exceeds **$50K** based on demographic, educational, and employment-related attributes from the Census Adult Income dataset.

The project demonstrates a complete end-to-end machine learning workflow, including data preprocessing, feature engineering, model training, evaluation, and prediction on new data using Logistic Regression.

The solution can support workforce analytics, income segmentation, and socioeconomic trend analysis through data-driven classification.

---

## ▸ Business Problem

Organizations and researchers often need to understand the factors associated with income levels for workforce planning, economic studies, and demographic analysis.

The objective of this project is to:

✓ Predict whether an individual's income is greater than **$50K** per year

✓ Identify demographic and employment factors associated with higher income

✓ Build an interpretable classification model

✓ Develop a reusable prediction pipeline for new individuals

---

## ▸ Dataset

The project uses the **Adult Income Dataset**, a widely used machine learning classification dataset derived from U.S. Census data.

### Target Variable

| Variable | Description   |
| -------- | ------------- |
| Income   | >50K or <=50K |

### Input Features

| Feature          | Description                                |
| ---------------- | ------------------------------------------ |
| Age              | Individual age                             |
| Workclass        | Employment category                        |
| Education Number | Years of education represented numerically |
| Marital Status   | Marital condition                          |
| Occupation       | Job category                               |
| Relationship     | Family relationship status                 |
| Race             | Demographic category                       |
| Sex              | Gender                                     |
| Capital Gain     | Capital profit earned                      |
| Capital Loss     | Capital loss incurred                      |
| Hours per Week   | Weekly working hours                       |
| Native Country   | Country of origin                          |

---

## ▸ Data Preprocessing

### ▪ Data Cleaning

✓ Removed unnecessary features

✓ Handled missing values

✓ Standardized categorical data

### ▪ Feature Engineering

✓ Selected relevant predictive features

✓ Prepared model-ready dataset

### ▪ Encoding

✓ Applied One-Hot Encoding using Pandas

✓ Converted categorical variables into numerical format

### ▪ Feature Scaling

✓ Applied StandardScaler to numerical features

✓ Improved model optimization and convergence

---

## ▸ Machine Learning Model

The following classification algorithm was implemented:

✓ Logistic Regression

Logistic Regression was selected because it provides:

✓ Strong baseline classification performance

✓ Fast training and inference

✓ Model interpretability

✓ Probabilistic predictions

---

## ▸ Model Evaluation

The model was evaluated using the following classification metrics:

✓ Accuracy Score

✓ Precision Score

✓ Recall Score

✓ F1 Score

✓ Confusion Matrix

### Training Configuration

```python
Train Size = 80%
Test Size = 20%
Random State = 42
```

### Performance

| Metric    |      Score |
| --------- | ---------: |
| Accuracy  | **84.20%** |
| Precision | **71.72%** |
| Recall    | **60.20%** |
| F1-Score  | **65.46%** |

The Logistic Regression model achieved **84.20% accuracy** on the test dataset, demonstrating strong predictive performance while maintaining model interpretability.

---

## ▸ Confusion Matrix Analysis

The confusion matrix was used to evaluate classification performance:

|                 | Predicted ≤50K | Predicted >50K |
| --------------- | -------------: | -------------: |
| **Actual ≤50K** |           4177 |            356 |
| **Actual >50K** |            597 |            903 |

The model performs strongly in identifying individuals earning **≤50K** while achieving good precision for predicting the **>50K** income class.

---

## ▸ Income Prediction Workflow

The project includes a prediction pipeline capable of classifying new individuals based on their demographic and employment information.

### Example Input

```text
Age: 35
Education Number: 13
Hours Per Week: 40
Occupation: Tech Support
Marital Status: Married
```

### Example Output

```text
Predicted Income: >50K
```

---

## ▸ Business Insights

Analysis of the dataset reveals several factors strongly associated with higher income levels:

✓ Higher education levels increase the likelihood of earning more than **$50K**

✓ Capital gains show a strong relationship with higher income brackets

✓ Married individuals tend to have a higher probability of belonging to the **>50K** category

✓ Occupation and workclass significantly influence income classification

✓ Longer working hours often correlate with higher income groups

These insights can assist in socioeconomic analysis and workforce studies.

---

## ▸ Project Structure

## ▸ Project Structure

```text
census-adult-income-prediction/
│
├── data/
│   └── adultCensusIncomeLogisicticRegression.csv
│
├── notebooks/
│   ├── train.ipynb
│   └── predict.ipynb
│
├── models/
│   ├── logistic_regression_model.pkl
│   └── feature_names.pkl
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

## ▸ Installation

Clone the repository:

```bash
git clone <repository-url>
cd adult-income-prediction
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

## ▸ Run Training

Open and execute:

```text
train.ipynb
```

This notebook will:

✓ Load the dataset

✓ Perform preprocessing

✓ Train Logistic Regression

✓ Evaluate model performance

---

## ▸ Run Prediction

Open and execute:

```text
predict.ipynb
```

This notebook will:

✓ Load the trained model

✓ Accept new individual data

✓ Predict the income category

### Example Output

```text
Predicted Income: >50K
```

---

## ▸ Technologies Used

✓ Python

✓ Pandas

✓ NumPy

✓ Scikit-Learn

✓ Matplotlib

✓ Jupyter Notebook

---

## ▸ Machine Learning Concepts Applied

✓ Data Cleaning

✓ Exploratory Data Analysis (EDA)

✓ Feature Engineering

✓ One-Hot Encoding

✓ Feature Scaling

✓ StandardScaler

✓ Train-Test Split

✓ Logistic Regression

✓ Classification Metrics

✓ Confusion Matrix

✓ Precision, Recall and F1-Score Evaluation

✓ Model Interpretation

---

## ▸ Key Outcomes

✓ Developed a complete end-to-end machine learning classification pipeline

✓ Achieved **84.20% prediction accuracy** on unseen test data

✓ Built an interpretable Logistic Regression classification model

✓ Evaluated model performance using multiple classification metrics

✓ Generated business-focused insights from census income data

✓ Created a reusable workflow for predicting annual income categories

---

## ▸ Future Improvements

✓ ROC Curve Analysis

✓ Hyperparameter Tuning using GridSearchCV

✓ Model Persistence using Joblib

✓ Cross-Validation

✓ Feature Importance Analysis

✓ Deployment using Flask or FastAPI

✓ Interactive Web Application

✓ Comparison with Decision Trees, Random Forest, and XGBoost

---

## ▸ Author

**Shruti Shrivastava**

Machine Learning | Data Analytics | Predictive Modeling | Artificial Intelligence
