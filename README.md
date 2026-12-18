# 🏦 Banking Transactions Analysis (2019–2024)

## 📌 Project Overview

The **Banking Transactions Analysis** project focuses on analyzing Indian banking transaction data from 2019 to 2024 to identify transaction trends, customer behaviour, payment patterns, and potential fraudulent activities.

This end-to-end data analytics project uses **Python, PostgreSQL, and Power BI** to transform raw banking data into meaningful business insights through data cleaning, SQL analysis, and an interactive dashboard.

## 🎯 Project Objectives

- Analyze overall banking transaction trends from 2019 to 2024.
- Identify the most frequently used transaction types and payment channels.
- Understand customer transaction behaviour and spending patterns.
- Analyze successful, failed, pending, and reversed transactions.
- Identify high-value transactions and customer activity.
- Analyze fraudulent transactions and their patterns.
- Present key business insights through an interactive Power BI dashboard.

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Data loading, cleaning and EDA |
| Pandas & NumPy | Data manipulation and analysis |
| Matplotlib & Seaborn | Exploratory data visualization |
| PostgreSQL | SQL queries and data analysis |
| Power BI | Interactive dashboard development |
| DAX | KPI calculations and measures |
| Git & GitHub | Version control and project hosting |

## 📂 Dataset Information

**Dataset:** Indian Banking Transactions (2019–2024)

The dataset contains approximately **550,000 transaction records** with information about customers, transaction amounts, account types, payment channels, transaction status, and fraud indicators.

### Key Columns

| Column | Description |
|---|---|
| transaction_id | Unique transaction identifier |
| customer_id | Unique customer identifier |
| transaction_date | Date of transaction |
| account_type | Type of bank account |
| transaction_type | Type of transaction |
| transaction_amount | Transaction amount |
| transaction_direction | Credit or debit |
| account_balance | Available account balance |
| merchant_category | Merchant category |
| state | Customer transaction state |
| credit_score | Customer credit score |
| has_loan | Loan availability indicator |
| emi_amount | EMI amount |
| status | Transaction status |
| channel | Transaction channel |
| kyc_status | KYC verification status |
| is_fraud | Fraud indicator |
| transaction_hour | Transaction hour |
| loan_type | Type of loan |

## 🔄 Project Workflow

1. **Data Loading:** Imported the banking transaction dataset using Python.
2. **Data Cleaning:** Checked missing values, data types, duplicates, and data consistency.
3. **Exploratory Data Analysis:** Analyzed transaction distributions, customer behaviour, and transaction patterns.
4. **SQL Analysis:** Used PostgreSQL queries to answer business-related questions.
5. **Dashboard Development:** Created an interactive Power BI dashboard using DAX measures and visualizations.
6. **Insights & Recommendations:** Identified important transaction trends and potential risk areas.

## 📊 Power BI Dashboard

The dashboard provides an overview of banking transaction performance through the following visualizations:

- Key Performance Indicators (KPIs)
- Yearly Transaction Trends
- Transaction Type Analysis
- Payment Channel Comparison
- Monthly Transaction Activity
- Top 10 Customers by Transaction Amount
- Transaction Status Analysis
- Fraud Transaction Analysis

### Dashboard Preview

<!-- Add your Power BI dashboard screenshot here -->
![Banking Transactions Dashboard](dashboard.png)

## 📈 Key Business Insights

The analysis highlights the following findings from the available SQL and dashboard results:

- Approximately **550,000 transaction records** were analyzed.
- Total transaction amount was approximately **₹16.45 billion**.
- UPI recorded the highest transaction count, with approximately **153,986 transactions**.
- RTGS contributed the highest transaction value, approximately **₹8.88 billion**.
- Successful transactions accounted for approximately **92.04%** of the transaction status distribution.
- Failed transactions accounted for approximately **3.98%**.

*Note: Findings are based on the current analysis and should be validated against the final dashboard filters and dataset.*

## 💡 Business Recommendations

- Monitor failed and reversed transactions to improve transaction reliability.
- Strengthen fraud monitoring for suspicious transaction patterns.
- Analyze high-value transactions to identify potential financial risks.
- Improve customer experience by understanding preferred payment channels.
- Monitor monthly and yearly transaction trends for better business planning.

## 📁 Repository Structure

```text
Banking-Transactions-Analysis/
│
├── indian_banking_transactions.csv
├── finance.pbix
├── dashboard.png
├── README.md
│
└── SQL/
    └── banking_analysis_queries.sql
```

*The folder structure may be adjusted according to the files available in the repository.*

## 🚀 How to Use This Project

1. Clone the repository:

   ```bash
   git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
   ```

2. Navigate to the project directory:

   ```bash
   cd Banking-Transactions-Analysis
   ```

3. Open the CSV dataset using Python or your preferred data analysis tool.

4. Import the dataset into PostgreSQL to execute SQL queries.

5. Open `finance.pbix` using Microsoft Power BI Desktop.

6. Explore the dashboard and interact with the available filters and visualizations.

## 👨‍💻 Author

**Mandar Kolhe**

Data Analytics | Python | SQL | PostgreSQL | Power BI

- GitHub: [Your GitHub Profile](https://github.com/kolhemandar7-gh?tab=repositories)
- LinkedIn: [Your LinkedIn Profile](https://www.linkedin.com/in/mandar-kolhe-099143327/)

## ⭐ If you find this project useful, consider giving it a star!
