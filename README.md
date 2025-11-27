## About

### 📊 Customer Churn Prediction Project

This project develops a **machine learning pipeline** to predict customer churn using both **demographic** and **behavioral** data from a dataset of **5,000 individuals**.

---

### 🔧 Key Steps Implemented

- Performed **train/test split** with stratification  
- Categorized variables into **numerical**, **categorical**, and **passthrough** groups  
- Built efficient preprocessing pipelines using:
  - `StandardScaler` for numerical features  
  - `OneHotEncoder` for categorical features  
  - `ColumnTransformer` to combine transformations  
- Trained and compared baseline models:
  - `DummyClassifier`  
  - `DecisionTreeClassifier`  
  - `RandomForestClassifier`  
- Compared **fit time** and **test accuracy**, identifying **RandomForestClassifier** as the strongest baseline  
- Constructed a full **end-to-end Pipeline** combining preprocessing and modeling  

---

### 🧠 Advanced Modeling

In addition to baseline models, the project explored:

- Logistic Regression  
- Random Forest  
- XGBoost  
- Gradient Boosting methods  
- Polynomial and interaction terms (e.g., `AI_Response_Time^2`)  
- **5-fold cross-validation** for robust evaluation  

The final **ensemble model** achieved **69.52% accuracy**, correctly predicting **~7 out of 10** churn outcomes.

---

### 🔍 Feature Insights

Feature importance analysis revealed:

- **Age**, **Satisfaction with AI Services**, and **Personalization Effectiveness** were the most influential predictors  
- Customer-service interactions and **behavior-change patterns** also played meaningful roles  

---

### 🎯 Recommendations for Stakeholders

- Enhance **AI-driven personalization** and response quality to reduce churn  
- Design **targeted interventions** for high-risk age groups and behavioral segments  
- Improve **customer-service workflows** to address dissatisfaction earlier and retain users  

---

## Built with the Tools and Technologies

Python Pandas NumPy Scikit-learn Matplotlib Jupyter Notebook  
Pipeline API ColumnTransformer OneHotEncoder StandardScaler GridSearchCV

---

## Getting Started

### Prerequisites

This project requires:

- **Programming Language:** Python 3.9+
- **Package Manager:** pip or conda
- **Recommended:** Virtual environment (venv or conda)

---

## Installation

Clone the repository:

```bash
git clone https://github.com/yourusername/customer-churn-prediction.git
