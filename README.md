
# Bank Loan Analysis Project

**Finance Domain | Data Analysis using SQL & Power BI**

This repository contains the code and documentation for the Bank Loan Analysis project. The project focuses on analyzing bank lending activities, evaluating loan performance, monitoring key performance indicators (KPIs), and generating meaningful business insights using SQL and Power BI.

The project includes domain knowledge, problem statements, SQL queries, KPI calculations, and interactive Power BI dashboards to support data-driven decision-making.

## Domain Knowledge

To understand the banking and lending concepts used in this project, please refer to:

[Domain Knowledge](domain_knowledge.md)

## Problem Statement

To understand the business requirements, dashboard objectives, and key performance indicators, please refer to:

[Problem Statement](problem_statement.md)

### Power BI Implementation

The Power BI dashboard provides an interactive view of the bank's lending activities and helps monitor loan performance through visual reports.

**Dashboard 1: Summary**

- Total Loan Applications
- Total Funded Amount
- Total Amount Received
- Average Interest Rate
- Average Debt-to-Income Ratio (DTI)
- Good Loan vs. Bad Loan Analysis
- Loan Status Grid View

**Dashboard 2: Overview**

- Monthly Trends by Issue Date
- Regional Analysis by State
- Loan Term Analysis
- Employee Length Analysis
- Loan Purpose Breakdown
- Home Ownership Analysis

**Dashboard 3: Details**

- Detailed Loan Portfolio Analysis
- Borrower Information
- Loan Performance Details

### SQL Implementation

SQL is used to extract, analyze, and calculate important business metrics from the bank loan dataset.

# KPI'S

### 1. Total Loan Applications

Calculates the total number of loan applications received.

```sql
SELECT COUNT(id) AS total_loan_applications
FROM bank_loan_data;
```

### 2. Month-to-Date Loan Applications

Calculates the total loan applications received during the current month.

```sql
SELECT COUNT(id) AS MTD_loan_applications
FROM bank_loan_data
WHERE YEAR(issue_date) = YEAR(GETDATE())
AND MONTH(issue_date) = MONTH(GETDATE());
```

### 3. Month-to-Date Total Funded Amount

Calculates the total loan amount funded during the current month.

```sql
SELECT SUM(loan_amount) AS MTD_Total_Funded_Amount
FROM bank_loan_data
WHERE YEAR(issue_date) = YEAR(GETDATE())
AND MONTH(issue_date) = MONTH(GETDATE());
```

### 4. Month-over-Month Total Funded Amount

Analyzes the monthly change in the total funded amount.

```sql
WITH MonthlyTotals AS (
    SELECT
        YEAR(issue_date) AS Year,
        MONTH(issue_date) AS Month,
        SUM(loan_amount) AS Monthly_Total_Funded_Amount
    FROM bank_loan_data
    GROUP BY YEAR(issue_date), MONTH(issue_date)
)
SELECT
    Year,
    Month,
    Monthly_Total_Funded_Amount,
    LAG(Monthly_Total_Funded_Amount) OVER (
        ORDER BY Year, Month
    ) AS Previous_Month_Amount
FROM MonthlyTotals;
```

### 5. Average Interest Rate

Calculates the average interest rate across all loan applications.

```sql
SELECT
    ROUND(AVG(int_rate) * 100, 2) AS average_interest_rate
FROM bank_loan_data;
```

### 6. Average Debt-to-Income Ratio

Calculates the average debt-to-income ratio of borrowers.

```sql
SELECT
    ROUND(AVG(dti) * 100, 2) AS average_debt_to_income_ratio
FROM bank_loan_data;
```

## Good Loan Vs Bad Loan KPI's

### 7.1 Good Loan Percentage

Calculates the percentage of loans that are either Fully Paid or Current.

```sql
SELECT
    COUNT(CASE
        WHEN loan_status IN ('Fully Paid', 'Current')
        THEN id
    END) * 100.0 / COUNT(id) AS Good_Loan_Percentage
FROM bank_loan_data;
```

### 7.2 Good Loan Applications

```sql
SELECT COUNT(id) AS Good_Loan_Applications
FROM bank_loan_data
WHERE loan_status IN ('Fully Paid', 'Current');
```

### 7.3 Good Loan Total Funded Amount

```sql
SELECT SUM(loan_amount) AS Good_Loan_Funded_Amount
FROM bank_loan_data
WHERE loan_status IN ('Fully Paid', 'Current');
```

### 7.4 Good Loan Total Amount Received

```sql
SELECT SUM(total_payment) AS Good_Loan_Amount_Received
FROM bank_loan_data
WHERE loan_status IN ('Fully Paid', 'Current');
```

### 8.1 Bad Loan Percentage

Calculates the percentage of loans that have been charged off.

```sql
SELECT
    COUNT(CASE
        WHEN loan_status = 'Charged Off'
        THEN id
    END) * 100.0 / COUNT(id) AS Bad_Loan_Percentage
FROM bank_loan_data;
```

### 8.2 Bad Loan Applications

```sql
SELECT COUNT(id) AS Bad_Loan_Applications
FROM bank_loan_data
WHERE loan_status = 'Charged Off';
```

### 8.3 Bad Loan Total Funded Amount

```sql
SELECT SUM(loan_amount) AS Bad_Loan_Funded_Amount
FROM bank_loan_data
WHERE loan_status = 'Charged Off';
```

### 8.4 Bad Loan Total Amount Received

```sql
SELECT SUM(total_payment) AS Bad_Loan_Amount_Received
FROM bank_loan_data
WHERE loan_status = 'Charged Off';
```

## Project Structure

```text
Bank-Loan-Analysis/
│
├── dataset/
│   └── bank_loan_data.csv
│
├── images/
│   ├── dashboard_summary.png
│   ├── dashboard_overview.png
│   └── dashboard_details.png
│
├── README.md
├── SQLQuery.sql
├── domain_knowledge.md
└── problem_statement.md
```

## Tools & Technologies Used

- **SQL Server:** Data extraction, cleaning, querying, and KPI calculations.
- **Power BI:** Interactive dashboards and data visualization.
- **Microsoft Excel:** Dataset exploration and preliminary analysis.

## About

This project provides a comprehensive analysis of bank lending activities, helping understand loan application trends, funded amounts, borrower profiles, repayment patterns, and loan performance.

The insights generated through SQL and Power BI can help financial institutions monitor their loan portfolios, evaluate lending performance, and make informed business decisions.

## Topics

`SQL` `Power-BI` `Bank-Loan-Analysis` `Data-Analysis` `Finance-Domain` `Data-Visualization` `Dashboard` `Business-Intelligence`

