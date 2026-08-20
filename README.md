# Financial Fraud Detection \& Transaction Analysis Dashboard

## 📊 Project Overview

An interactive **Financial Fraud Detection and Transaction Analysis Dashboard** developed using **Microsoft Power BI**.

The dashboard analyzes financial transaction data to identify fraudulent transaction patterns, understand transaction behavior, analyze account activity, and highlight potential fraud-risk indicators.

This is an **analytical fraud investigation dashboard**, moving from high-level KPIs to detailed transaction, account, behavior, and fraud-risk analysis.

## 🎯 Objectives

* Analyze overall financial transaction activity.
* Identify and measure fraudulent transactions.
* Calculate fraud-related KPIs.
* Understand fraud distribution across transaction types.
* Analyze transaction and fraud trends.
* Examine origin and destination account behavior.
* Compare transaction behavior across transaction types.
* Analyze balance changes associated with fraudulent transactions.
* Present insights through an interactive business dashboard.

## 🗂️ Dataset

**Source:** Kaggle financial transaction / fraud detection dataset.

The dataset contains transaction-level information such as transaction type, transaction amount, origin and destination account information, account balances, transaction sequence (`step`), and fraud classification.

The raw dataset is **not included in this repository**.

## 🛠️ Tools \& Technologies

* **Microsoft Power BI**
* **Power Query** — data preparation and transformation
* **DAX** — calculated measures and KPIs
* **Kaggle** — source of the financial transaction dataset

## 🔄 Data Preparation

The workflow included:

1. Importing the Kaggle transaction dataset into Power BI.
2. Reviewing data types and column structure.
3. Preparing fields required for transaction and fraud analysis.
4. Creating calculated measures using DAX.
5. Creating fraud-related metrics.
6. Organizing the data for interactive dashboard analysis.
7. Designing visuals around business questions.

## 📐 Key DAX / KPI Analysis

The dashboard includes measures for:

* Total Transactions
* Total Transaction Amount
* Fraud Transactions
* Fraud Rate %
* Fraud Amount
* Average Fraud Transaction Amount
* Average Fraud Origin Balance
* Average Fraud Destination Balance
* Fraud Balance Difference
* Average Balance Change
* Unique Origin Accounts
* Origin and destination transaction amounts

These measures support dynamic analysis across the dashboard.

# 📑 Dashboard Pages

## 1\. Financial Fraud Detection Dashboard

The executive overview provides:

* Total transaction KPIs
* Fraud transaction KPIs
* Fraud rate
* Transaction amount analysis
* Transaction-type analysis
* High-level fraud distribution

**Purpose:** Provide a quick understanding of the overall transaction and fraud situation.

## 2\. Fraud Analysis

This page focuses on fraudulent activity, including:

* Fraud transaction volume
* Fraud transaction amount
* Fraud distribution by transaction type
* Fraud trends
* Fraud-related KPIs

**Purpose:** Identify where fraudulent activity is concentrated and understand its monetary impact.

## 3\. Transaction Trends Over Time

This page analyzes transaction behavior across the transaction sequence:

* Transaction volume trends
* Transaction amount trends
* Fraud amount trends
* Transaction activity by transaction type

**Purpose:** Identify changes in transaction activity and monetary behavior across the transaction sequence.

## 4\. Customer \& Account Analysis

This page provides an account-level perspective through:

* Unique origin account analysis
* Origin transaction amount
* Destination transaction amount
* Top origin accounts by transaction count

**Purpose:** Identify accounts with significant activity and support account-level investigation.

## 5\. Transaction Type \& Behavior Analysis

This page examines:

* Average transaction amount by transaction type
* Transaction amount share by type
* Average origin balance before vs. after transactions

**Purpose:** Understand transaction behavior, monetary distribution, and balance changes across transaction categories.

## 6\. Fraud Risk \& Anomaly Analysis

The deeper fraud-risk page includes:

* Average fraud transaction amount
* Average fraud origin balance
* Average fraud destination balance
* Fraud balance difference
* Fraud vs. normal transaction amount comparison
* Fraud amount distribution by transaction type
* Average balance change: fraud vs. normal
* Fraud-related trend analysis

**Purpose:** Analyze characteristics of fraudulent transactions and identify monetary and account-balance patterns that can act as supporting fraud-risk indicators.

## 🔍 Key Insights

* Fraudulent activity is concentrated in specific transaction types, particularly **CASH\_OUT and TRANSFER** in the analyzed dataset.
* Fraudulent transactions have substantially different monetary characteristics compared with normal transactions.
* Transaction type is important when analyzing the distribution of fraudulent monetary activity.
* Origin and destination account behavior provides an additional perspective for fraud investigation.
* Account-balance changes can serve as supporting indicators when analyzing potentially fraudulent transactions.
* High-activity accounts can be prioritized for further investigation.

> \\\\\\\\\\\\\\\*\\\\\\\\\\\\\\\*Note:\\\\\\\\\\\\\\\*\\\\\\\\\\\\\\\* These are patterns observed in the analyzed dataset and should not be treated as production fraud-detection rules without further validation.

## 💼 Business Value

The dashboard demonstrates how transaction data can be transformed into actionable analytical insights for:

* Fraud investigation support
* Transaction monitoring
* Account-risk analysis
* Fraud pattern identification
* Suspicious-account prioritization
* Management-level fraud reporting
* Data-driven investigation workflows

## 🚀 Future Enhancements

* Integrate a machine-learning fraud prediction model.
* Add transaction-level fraud probability scores.
* Build automated fraud alerts.
* Add real-time transaction monitoring.
* Develop customer/account risk scores.
* Publish through Power BI Service with appropriate access controls.
* Add advanced anomaly-detection techniques.

## 📁 Project Structure

```text
Financial-Fraud-Detection-PowerBI/
│
├── README.md
│
├── Dashboard/
│   └── Financial\\\\\\\\\\\\\\\_Fraud\\\\\\\\\\\\\\\_Detection.pbix
│
└── Screenshots/
    ├── Page1\\\\\\\\\\\\\\\_Executive\\\\\\\\\\\\\\\_Dashboard.png
    ├── Page2\\\\\\\\\\\\\\\_Fraud\\\\\\\\\\\\\\\_Analysis.png
    ├── Page3\\\\\\\\\\\\\\\_Transaction\\\\\\\\\\\\\\\_Trends.png
    ├── Page4\\\\\\\\\\\\\\\_Account\\\\\\\\\\\\\\\_Analysis.png
    ├── Page5\\\\\\\\\\\\\\\_Transaction\\\\\\\\\\\\\\\_Behavior.png
    └── Page6\\\\\\\\\\\\\\\_Fraud\\\\\\\\\\\\\\\_Risk\\\\\\\\\\\\\\\_Analysis.png
```

The raw dataset is not stored in this repository.

## ▶️ How to Use

1. Clone or download this repository.
2. Open the `.pbix` file using **Power BI Desktop**.
3. If a data refresh is required, obtain the original dataset from its Kaggle source.
4. Update the dataset connection if necessary.
5. Refresh the data.
6. Explore the six dashboard pages.

## 🧠 Skills Demonstrated

* Power BI Dashboard Development
* Data Visualization
* Power Query
* DAX
* KPI Development
* Financial Data Analysis
* Fraud Analysis
* Trend Analysis
* Account-Level Analysis
* Business Intelligence
* Data Storytelling

## 👤 Author

**Hasen Basha**

B.Tech — Computer Science \& Data Science Engineering

Interested in Data Analytics, Business Intelligence, Data Science, and AI.



