#  Sentinel AI
### Intelligent Fraud Detection & Decision Support Platform

> **An AI-powered fraud detection platform that enables financial institutions to detect, explain, and respond to suspicious mobile money transactions in real time.**

Developed by **Peak Transformers** for the **Sol Plaatje University Data Science Club Finance & Digital Innovation Hackathon 2026**, Sentinel AI combines machine learning, explainable AI, and interactive analytics to transform raw transaction data into actionable fraud intelligence.

---

##  Overview

Digital financial services have transformed the banking industry by enabling faster and more convenient financial transactions. However, this rapid growth has also created new opportunities for fraudulent activities.

**Sentinel AI** addresses this challenge by leveraging **Machine Learning (XGBoost)** to detect fraudulent mobile money transactions while providing explainable predictions, fraud risk assessment, and interactive dashboards for fraud analysts, compliance teams, and decision-makers.

Unlike traditional fraud detection systems that simply classify transactions as fraudulent or legitimate, Sentinel AI provides contextual explanations and actionable insights, enabling faster and more informed decision-making.

---

##  Objectives

The platform aims to:

- Detect fraudulent mobile money transactions with high accuracy.
- Minimize false positive alerts.
- Provide explainable AI insights for every prediction.
- Support fraud analysts through intelligent decision support.
- Improve operational efficiency within financial institutions.
- Strengthen customer trust through proactive fraud prevention.

---

##  Key Features

-  AI-powered fraud detection using XGBoost
-  Real-time fraud risk scoring
-  Explainable AI insights
-  Transaction investigation workspace
-  Feature importance visualization
-  Model performance analytics
-  Confusion matrix visualization
-  Fraud trend analysis
-  Case management support
-  Executive fraud monitoring dashboard

---

##  System Workflow

```text
Transaction Data
        │
        ▼
Data Cleaning & Feature Engineering
        │
        ▼
Machine Learning Model (XGBoost)
        │
        ▼
Fraud Risk Prediction
        │
        ▼
Explainable AI Insights
        │
        ▼
Decision Support Engine
        │
        ▼
Interactive Fraud Dashboard
```

---

##  Machine Learning Pipeline

The fraud detection pipeline follows these stages:

1. Data Collection
2. Data Cleaning
3. Feature Engineering
4. Data Encoding
5. Class Imbalance Handling
6. Model Training
7. Model Evaluation
8. Fraud Prediction
9. Decision Support

---

##  Model Performance

After evaluating multiple machine learning models, **XGBoost** achieved the best overall performance.

| Metric | Score |
|---------|-------|
| Accuracy | **99.94%** |
| Precision | **73.33%** |
| Recall | **90.59%** |
| F1-Score | **81.05%** |
| ROC-AUC | **0.9997** |

These results demonstrate the model's ability to accurately detect fraudulent transactions while maintaining a low false positive rate.

---

##  Business Value

Sentinel AI enables financial institutions to:

- Detect fraudulent transactions before financial losses occur.
- Reduce false positive alerts.
- Accelerate fraud investigations.
- Improve operational efficiency.
- Strengthen regulatory compliance.
- Enhance customer trust through intelligent fraud prevention.

---

##  Technology Stack

### Machine Learning & Data Science

- Python
- XGBoost
- Scikit-learn
- Pandas
- NumPy

### Data Visualization

- Matplotlib
- Seaborn
- Chart.js

### Frontend

- HTML5
- CSS3
- JavaScript

---

##  Project Structure

```text
SentinelAI/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│
├── models/
│
├── dashboard/
│
├── static/
│
├── templates/
│
├── screenshots/
│
├── app.py
├── requirements.txt
└── README.md
```

---

##  Installation

Clone the repository:

```bash
git clone https://github.com/your-username/sentinel-ai.git
```

Navigate to the project directory:

```bash
cd sentinel-ai
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Run the application:

```bash
python app.py
```

---

##  Future Enhancements

-  Live transaction monitoring
-  SHAP-based Explainable AI
-  Email and SMS fraud alerts
-  Cloud deployment
-  API integration
-  User authentication and role management
-  Real-time streaming fraud detection

---

##  Team

### **Peak Transformers**

Developed for the **Sol Plaatje University Data Science Club Finance & Digital Innovation Hackathon 2026**.

---

##  License

This project was developed for educational and research purposes as part of the **Sol Plaatje University Data Science Club Finance & Digital Innovation Hackathon 2026**.

---

##  Project Motto

> **"Transforming Data into Intelligent Decisions that Protect the Future of Digital Finance."**
