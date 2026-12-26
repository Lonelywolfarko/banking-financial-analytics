
# PaySim Dataset – Data Dictionary

## 1. Dataset Overview

- Dataset: PaySim Synthetic Financial Transactions
- Source: Kaggle
- File: PS_20174392719_1491204439457_log.csv
- Total Columns: 11
- Data Type: Structured transactional data
- Purpose: Banking transaction analysis and fraud detection

## 2. Column Definitions

| Column Name | Data Type | Description |
|---|---|---|
| step | int64 | Represents the transaction time step. One step equals one hour. |
| type | string | Type of financial transaction (PAYMENT, TRANSFER, CASH_OUT, CASH_IN, DEBIT). |
| amount | float64 | Amount involved in the transaction. |
| nameOrig | string | Unique identifier of the account initiating the transaction. |
| oldbalanceOrg | float64 | Sender's account balance before the transaction. |
| newbalanceOrig | float64 | Sender's account balance after the transaction. |
| nameDest | string | Identifier of the account receiving the transaction. |
| oldbalanceDest | float64 | Receiver's account balance before the transaction. |
| newbalanceDest | float64 | Receiver's account balance after the transaction. |
| isFraud | int64 | Fraud indicator: 1 = fraudulent, 0 = legitimate. |
| isFlaggedFraud | int64 | Flag indicator: 1 = flagged, 0 = not flagged. |

## 3. Important Business Rules

1. Account identifiers must be stored as strings, not integers.
2. Transaction amounts must be non-negative.
3. Fraud indicators must contain only 0 or 1.
4. Each transaction has a transaction type.
5. One time step represents one hour.
6. Account balances represent the balances before and after a transaction.

## 4. Project Usage

This dataset will be used for:

- Transaction data ingestion.
- Data cleaning and validation.
- ETL pipeline development.
- PostgreSQL data storage.
- Fraud analysis.
- Transaction trend analysis.
- Financial analytics dashboards.

## 5. Data Quality Observations

Initial exploration was performed on a sample of 10,000 records.

- Missing values: 0 across all 11 columns.
- Transaction types: Explored using Pandas.
- Fraud distribution: Explored using Pandas.
- Duplicate records: To be documented after verification.
