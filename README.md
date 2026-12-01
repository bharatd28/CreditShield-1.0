# CreditShield — Credit Card Default Prediction

## Overview

CreditShield is a Machine Learning project that predicts whether a credit card customer is likely to default on their next payment.

The project uses the **Default of Credit Card Clients dataset** to explore customer financial information, perform data preprocessing, train classification models and compare their predictive performance.

The objective is to understand how machine learning techniques can be applied to credit risk assessment.

## Problem Statement

Financial institutions need to assess the risk of customers defaulting on credit card payments.

CreditShield explores this problem as a binary classification task, where the model predicts whether a customer will default on their next payment.

## Machine Learning Models

The project implements and compares the following five classification algorithms:

1. Logistic Regression
2. Support Vector Machine (SVM)
3. Decision Tree
4. Random Forest
5. K-Nearest Neighbours (KNN)

## Dataset

**Dataset:** Default of Credit Card Clients

The dataset contains customer information such as:

- Credit limit
- Age
- Education
- Marital status
- Previous payment status
- Bill amounts
- Previous payment amounts

**Target variable:** `Y` — Indicates whether the customer defaults on the next payment.

## Project Workflow

1. Data loading and exploration
2. Data cleaning and preprocessing
3. Feature and target separation
4. Handling class imbalance experiments
5. Model training
6. Model prediction
7. Model performance evaluation
8. Comparison of classification algorithms

## Evaluation Techniques

The models are evaluated using classification metrics and visualizations, including:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix
- Classification Report

## Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Data Processing | Pandas, NumPy |
| Machine Learning | Scikit-learn |
| Development Environment | Jupyter Notebook, VS Code |
| Version Control | Git, GitHub |

## Repository Structure

```text
CreditShield/
│
├── data/
│   └── default of credit card clients.csv
│
├── notebooks/
│   ├── main.ipynb
│   ├── main copy.ipynb
│   ├── 70-30.ipynb
│   └── k=10.ipynb
│
├── .gitignore
├── requirements.txt
└── README.md
```

## Installation and Usage

### 1. Clone the repository

```bash
git clone https://github.com/bharatd28/CreditShield-1.0.git
```

### 2. Navigate to the project directory

```bash
cd CreditShield-1.0
```

### 3. Create a virtual environment

```bash
python -m venv .venv
```

### 4. Activate the environment (Windows)

```powershell
.venv\Scripts\activate
```

### 5. Install dependencies

```bash
pip install -r requirements.txt
```

### 6. Run the notebooks

Open the notebooks inside the `notebooks/` directory using Jupyter Notebook or VS Code.

## Learning Outcomes

Through this project, I explored:

- Practical implementation of supervised machine learning algorithms.
- Data preprocessing and feature preparation.
- Classification and model evaluation.
- Handling imbalanced datasets.
- Comparing multiple machine learning models.

## Future Scope

CreditShield 2.0 is planned as an extension of this project.

Planned improvements include:

- Developing a backend using FastAPI.
- Building a web interface using React.
- Integrating a PostgreSQL database.
- Adding model explainability using SHAP.
- Creating an interactive credit risk assessment dashboard.

## Project Status

**CreditShield 1.0:** Machine learning experimentation and classification.

**CreditShield 2.0:** Currently in development.

---

*Developed as a learning project exploring Machine Learning and credit risk prediction.*

**Author:** Bharat Diwan