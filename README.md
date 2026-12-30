# 🏦 Credit Card Fraud Detection & Risk Analytics

## 📌 Project Overview

This project demonstrates a machine learning workflow for detecting potentially fraudulent credit card transactions. It compares an unsupervised anomaly detector with a supervised, class-weighted classifier and exports transaction-level risk scores for an interactive Power BI dashboard.

It is a batch analytics proof of concept on synthetic data, not a live banking integration or a production fraud-blocking system.

## 💼 Business Problem

- Fraudulent payments can create financial losses while unnecessary alerts increase customer friction.
- Fraud is a rare-event classification problem; overall accuracy can conceal missed fraudulent transactions.
- A risk-ranked review queue can help analysts prioritize investigation and explore decision thresholds.

## 🛠️ Tech Stack

- **Python:** pandas, NumPy, scikit-learn
- **Models:** Isolation Forest and Random Forest
- **Evaluation:** classification report, precision-recall curve and area under the curve (PR-AUC), confusion matrix
- **Visualization:** Power BI

## 📊 Methodology

1. **Synthetic data generation:** create 50,000 transactions with time of day, amount, three simulated numeric features (V1–V3), and a fraud label generated through probabilistic rules. The configured Isolation Forest contamination is 0.5%; the observed label rate is printed by the script.
2. **Train/test split:** use a stratified 70/30 split with a fixed random seed.
3. **Anomaly detection:** fit Isolation Forest on training features and map anomalies to a binary fraud prediction on the test set.
4. **Supervised classification:** train a Random Forest with 100 estimators and balanced class weights, then generate test-set predictions and probabilities.
5. **Evaluation:** report Random Forest precision, recall, F1, PR-AUC, and confusion-matrix counts on the held-out test set. The script also computes Isolation Forest predictions; it does not currently print separate evaluation metrics for that model.
6. **Dashboard export:** score the full simulated dataset and assign illustrative review statuses: Auto-Block (score > 0.80), Manual Review (score > 0.40), and Approved (otherwise). These statuses are simulated recommendations only.

## 📈 Outputs

- Classification report and PR-AUC printed to the terminal.
- Counts of detected frauds, missed frauds and false alarms.
- `fraud_detection_powerbi.csv` with transaction features, labels, model probabilities, illustrative action status and potential loss avoided.
- `Credit_Card_Fraud_Detection_Dashboard.pbix` for exploratory analysis in Power BI.

The exported dashboard scores include training records; they should not be interpreted as independent validation. Potential loss avoided is a simulated amount, not realized savings. No numeric performance claim is made without an independently verified run.

## 🚀 How to Run

Run from the project directory in a Python environment:

```bash
pip install pandas numpy scikit-learn
python finance_project_fraud.py
```

The script creates `outputs_finance_fraud/fraud_detection_powerbi.csv`. Open the included Power BI dashboard and point its data source to that file (or import the CSV into a new report).

## ⚠️ Limitations & Next Steps

- Fraud labels and feature patterns are synthetic; real-world generalization is unverified.
- The current implementation performs batch scoring, not streaming or real-time payment authorization.
- Before production use, validate on authorized, representative historical data using a time-based split; assess calibration, thresholds, false positives, monitoring, privacy and operational controls.
- Any real blocking or investigation decision requires suitable governance and human oversight.

---

**Author:** Glauber Rocha
