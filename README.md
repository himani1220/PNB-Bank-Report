# PNB-Bank-Report
Built a multi-page Power BI Banking &amp; Customer Churn Dashboard analyzing customer profiles, account activity, loans, and fixed deposits. Cleaned multi-table data in Power Query, designed a Star Schema with a custom DAX Calendar table, and created measures for churn rate, net cash flow, loan disbursements vs. repayments, and FD retention.


## Banking & Customer Churn Analytics Dashboard (Power BI)

An interactive, 3-page **Power BI** dashboard analyzing multi-table retail banking data (`customer_profiles`, `bank_accounts`, `account_transactions`, and `transaction_codes`) to uncover insights into customer retention, transaction behavior, and loan/deposit performance.

### Key Features & Workflow
* **Data Preparation (Power Query):** Promoted lookup headers, standardized currency and ID data types, extracted date/time parts (`Date`, `Hour`, `Day of Week`) for peak-activity analysis, and calculated customer ages and demographic age brackets (`18–29`, `30–44`, `45–59`, `60+`).
* **Data Modeling (Star Schema):** Built a custom DAX `Calendar` table with proper chronological sorting and connected fact and dimension tables using `1-to-Many` relationships.
* **DAX Measures & KPIs:** Developed custom measures for **Churn Rate %**, **Zero-Balance Accounts**, **Net Cash Flow** (Credit vs. Debit), **Loan Disbursements vs. Repayments** (`LN_DISB` vs. `LN_PMNT`), and **Fixed Deposit Retention** (`FD_OPEN` vs. `FD_MAT_CHG`).

### Dashboard Pages
1. **Executive & Retention Overview:** Tracks active vs. inactive account rates, zero-balance risk, portfolio balances by city, and customer distribution across age brackets.
2. **Transaction & Channel Behavior:** Analyzes monthly cash inflows vs. outflows, digital vs. physical channel share (Mobile App, Online Banking, ATM, Branch), top transaction categories, and peak banking hours.
3. **Loans & Fixed Deposits:** Compares monthly loan disbursements against repayments, evaluates loan terms and interest rates, and tracks fixed deposit openings versus maturity liquidations.

### Tools & Skills
`Power BI` · `DAX` · `Power Query` · `Star Schema Data Modeling` · `Financial & Churn Analytics`

### Key Business Insights
* **Customer Retention & Churn:** Tracked **364 total accounts** across **214 customers** holding **$40.24M** in portfolio balance, identifying a **30.5% overall inactivity rate (111 accounts)** driven primarily by matured Fixed Deposits (**90 inactive**) and closed Loans (**21 inactive**).
* **Cash Flow & Transaction Drivers:** Analyzed **264K transactions** generating **$128.79M in inflows** and **$89.28M in outflows** (**+$39.51M net cash flow**), led by Interbank Transfers (`IBK_IN` **$73M**, `IBK_OUT` **$45M**) and Cash Deposits (**$31M**).
* **Channel & Peak Activity:** Digital banking (**Mobile App** and **Online Banking**) led channel volume at **~41.5% combined (110K transactions)**, while peak customer activity occurred on **Mondays (49.2K transactions)** and during the **11:00 AM – 12:00 PM** midday window.
* **Geographic Concentration:** **San Diego ($10.34M)**, **San Francisco ($9.97M)**, and **Sacramento ($9.47M)** accounted for **74% ($29.78M)** of total portfolio deposits across California.
* **Loans & Fixed Deposit Retention:** Monitored **$6.63M in loan disbursements** (**8.58% avg interest rate**, peaking in **July at ~$2.4M**) and confirmed positive deposit growth with **153 FD openings** outpacing **90 maturity liquidations (+63 net FDs)**.
