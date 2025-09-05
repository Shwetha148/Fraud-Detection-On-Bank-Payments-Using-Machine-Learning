Fraud Detection on Bank Payments using Machine Learning
Overview

Fraudulent transactions in banking systems cause huge financial losses every year. This project aims to build a machine learning model to detect fraudulent bank payment transactions. By analyzing transaction patterns and customer behavior, the model predicts whether a transaction is fraudulent or genuine.

⚙️ Features

Data preprocessing and feature engineering for financial datasets

Exploratory Data Analysis (EDA) to understand transaction patterns

Multiple machine learning models tested (Logistic Regression, Random Forest, XGBoost, etc.)

Handling imbalanced data using techniques like SMOTE / class weighting

Model evaluation with metrics such as Precision, Recall, F1-Score, ROC-AUC

Deployment-ready pipeline for fraud detection

 *Tech Stack

Programming Language: Python 🐍

Libraries & Frameworks:

pandas, numpy → data manipulation

matplotlib, seaborn → visualization

scikit-learn → ML models & evaluation

imbalanced-learn → handle class imbalance

XGBoost / LightGBM → advanced models

Deployment (optional): Flask / FastAPI / Streamlit

📊 Dataset

Dataset: [Bank Payment Transactions Dataset] (replace with actual source or upload)

Features include:

Transaction type (PAYMENT, TRANSFER, etc.)

Amount of transaction

Account balance before/after transaction

Origin & destination account IDs

Label: Fraud (1) / Not Fraud (0)

🚀 Workflow

Data Preprocessing

Handle missing values

Encode categorical features

Normalize numerical data

Exploratory Data Analysis (EDA)

Distribution of transaction types

Fraud vs non-fraud transaction comparison

Model Building

Train baseline models (Logistic Regression, Decision Trees)

Apply ensemble methods (Random Forest, XGBoost)

Handle imbalance using SMOTE / class weighting

Model Evaluation

Accuracy, Precision, Recall, F1-score

ROC-AUC curve

Confusion matrix

Deployment (optional)

Expose fraud detection model via an API

Build a simple web app for predictions

📈 Results

Best performing model: XGBoost (example)

Achieved:

Precision: xx%

Recall: yy%

F1-Score: zz%

High recall is prioritized to reduce false negatives (catch more fraud cases).

▶️ How to Run

Clone this repo

git clone https://github.com/yourusername/fraud-detection.git
cd fraud-detection


Install dependencies

pip install -r requirements.txt


Run Jupyter notebook for training

jupyter notebook notebooks/EDA_and_Model.ipynb


(Optional) Run app for live prediction

python app.py

🛡️ Challenges

Highly imbalanced dataset (fraud cases are rare)

Avoiding false negatives (missing fraud cases is very costly)

Ensuring real-time prediction efficiency

📌 Future Improvements

Use deep learning models (LSTMs, Autoencoders) for sequential transaction data

Deploy as a real-time fraud detection system with APIs

Improve explainability using SHAP / LIME

👨‍💻 Author

Developed by [shwetha]
📧 Contact: shwetha91139@gmail.com

