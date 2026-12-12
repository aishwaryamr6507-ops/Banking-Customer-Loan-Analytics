# Banking Customer & Loan Analytics

A MySQL project exploring customers, accounts, loans, repayments and
transactions for a fictional retail bank.

> All data is synthetic. Results do not reflect any real bank.

## Dataset
14,742 records across 7 tables: 12 branches, 300 customers, 410 accounts,
450 loan applications, 200 loans, 6,870 instalments and 6,500 transactions.

```mermaid
erDiagram
  branches ||--o{ customers : serves
  branches ||--o{ accounts : manages
  branches ||--o{ loan_applications : receives
  branches ||--o{ loans : issues
  customers ||--o{ accounts : owns
  customers ||--o{ loan_applications : submits
  customers ||--o{ loans : borrows
  loan_applications ||--o| loans : may_create
  loans ||--o{ loan_payments : schedules
  accounts ||--o{ transactions : records
```

## Business questions
- How does loan approval vary by loan type and credit score?
- Which loan types have the highest default rates?
- How much is overdue, how old is it, and which branches hold the most?
- Who are the top borrowers in each branch?
- How do disbursements and transactions change month by month?
- Which accounts have been inactive for over 90 days?

## SQL skills
Joins, subqueries, CASE, CTEs, window functions (ROW_NUMBER, DENSE_RANK,
LAG, running totals, moving averages), views, indexes, EXPLAIN and a
stored procedure.

## How to run
Open `Banking_Customer_Loan_Analytics_Fixed.sql` in MySQL Workbench
(MySQL 8.0+) and run it. It **drops and recreates** the
`Banking_Customer_Loan_Analytics` database.

## Definitions
- **Approval rate:** approved ÷ all applications, including pending
- **Default rate:** defaulted loans ÷ all loans in the group
- **Overdue amount:** unpaid balance on instalments past their due date
- **Collection rate:** amount paid ÷ amount due to date

## Limitations
Instalments are simplified rather than true EMI calculations, and account
balances are not reconciled with transactions.
