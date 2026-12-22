# OTT Customer Churn & Retention Analysis (SQL & Python)

An end-to-end data analysis project examining subscriber retention, billing patterns, and customer support logs for an OTT streaming platform. Using **SQLite** and **Python (Pandas, NumPy, Matplotlib, Seaborn)**, this notebook joins multi-table customer records to find out who is canceling, why they leave, and how much recurring revenue is at risk.

## Core Questions Explored
1. **Contract & Plan Patterns:** How do cancellation rates compare between `Monthly` and `Annual` contracts, and across `Basic`, `Standard`, and `Premium` tiers?
2. **Support & Satisfaction Impact:** Are customers with escalated support tickets (`escalations = Y`) and low CSAT scores significantly more likely to cancel?
3. **Regional & Time Trends:** Which states and months saw the sharpest spikes in subscriber drop-offs?
4. **Revenue at Risk:** How much monthly revenue and Customer Lifetime Value (CLTV) has been lost so far, and which active subscribers are most likely to churn next?

## Database Structure
The SQLite database (`customer_churn.db`) connects three tables via `customerid`:

| Table | Key Columns | Purpose |
| :--- | :--- | :--- |
| `db_customer` | `customerid`, `name`, `country`, `state`, `gender`, `dob`, `interests`, `pincode` | Subscriber demographics and regional distribution |
| `db_subscription` | `customerid`, `subscription_start_date`, `subscription_type`, `renewal_date`, `plan_type`, `contract_type`, `cancellation_date`, `cancellation_reason`, `monthly_charges`, `cltv`, `churn_score` | Billing cycle, plan tier, revenue, and cancellation records |
| `db_support` | `customerid`, `complaint_date`, `escalations`, `csat_score`, `comment` | Support ticket history, escalation flags, and satisfaction scores |

## Data Cleaning & Feature Engineering
Before running aggregations and charts, the raw tables required several cleanup steps:
* **Standardized Categories:** Normalized inconsistent `gender` entries (`Men`/`Women` mapped to `Male`/`Female`) and handled missing values in `country` and `interests`.
* **Schema Cleanup:** Dropped the empty `col_1` placeholder column from `db_support` and parsed all date fields (`subscription_start_date`, `renewal_date`, `cancellation_date`, `complaint_date`) into datetime objects.
* **Custom Metrics:** Calculated active vs. churned tenure (in days), Average Revenue Per User (ARPU), complaint escalation rates, and a high-risk cohort flag (`churn_score > 70`).

## Key Findings
* **Churn vs. Retention Split:** Overall churn sits at **28.6%** (retention at **71.4%**), with an average subscriber tenure of **1,451 days**.
* **Billing Cycle Matters Most:** Subscribers on **Monthly** contracts churned at **55.6%**, compared to just **8.3%** for **Annual** subscribers.
* **Tier & Location Hotspots:** Most cancellations came from the **Basic** plan, peaking in **September 2024**, with **Karnataka** recording the highest churn by state.
* **Why Users Left:** Cancellation logs and support comments point to four main drivers—switching to competitors, subscription cost, streaming quality issues, and limited content—often preceded by an escalated support ticket.
* **Financial Impact:** Cancellations accounted for **18% of monthly revenue** (~$74/month) and **$2,047 in lost CLTV**, while six active users currently sit in the high-risk bracket (`churn_score > 70`).

## Recommended Actions
1. **Push Annual Upgrades Early:** Target Basic and Standard monthly subscribers with discounted annual renewal offers after their first 60–90 days to reduce the 55.6% monthly drop-off.
2. **Investigate September 2024 & Karnataka Trends:** Audit regional app performance, pricing changes, or competitor promotions around September 2024 in Karnataka.
3. **Prioritize Escalated Tickets:** Flag active users who have both a `churn_score > 70` and an escalated complaint for proactive support outreach before their next renewal date.

## Tools & Libraries
* **Python:** `pandas`, `numpy` (data cleaning, joins, KPI calculations)
* **Database:** `sqlite3` (relational storage and SQL querying)
* **Visualization:** `matplotlib`, `seaborn` (churn distributions, cohort breakdowns, trend charts)

## How to Run
1. Clone the repository:
   ```bash
   git clone [https://github.com/](https://github.com/)<your-username>/ott-churn-customer-intelligence.git
