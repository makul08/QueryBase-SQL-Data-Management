# QueryBase — A PayU-Style Payments Analytics SQL Project

**Scenario:** You're a Data Scientist at a payments gateway. The company processes
transactions between users and merchants, tracks refunds, and has a relationship-manager (RM)
hierarchy that onboards merchants. You need to answer business questions: fraud patterns,
merchant performance, user retention, revenue trends — using SQL, not just app code.

This replaces the person/orders/artist/employee/invoice toy tables with one coherent domain.
Everything below is standard Postgres syntax.

---

## 1. Schema

```sql
CREATE TABLE users (
    user_id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    city VARCHAR(50),
    signup_date DATE NOT NULL
);

CREATE TABLE relationship_managers (
    rm_id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    reports_to INT REFERENCES relationship_managers(rm_id)  -- self-referencing FK -> hierarchy
);

CREATE TABLE merchants (
    merchant_id SERIAL PRIMARY KEY,
    merchant_name VARCHAR(100) NOT NULL,
    category VARCHAR(50) NOT NULL,       -- e.g. 'E-commerce', 'Travel', 'Utilities'
    city VARCHAR(50),
    rm_id INT REFERENCES relationship_managers(rm_id),
    onboarded_date DATE NOT NULL
);

CREATE TABLE transactions (
    transaction_id SERIAL PRIMARY KEY,
    user_id INT NOT NULL REFERENCES users(user_id),
    merchant_id INT NOT NULL REFERENCES merchants(merchant_id),
    amount NUMERIC(10,2) NOT NULL CHECK (amount > 0),
    payment_method VARCHAR(20) NOT NULL,  -- 'UPI', 'Card', 'Netbanking', 'Wallet'
    status VARCHAR(20) NOT NULL,          -- 'SUCCESS', 'FAILED', 'PENDING'
    transaction_date TIMESTAMP NOT NULL
);

CREATE TABLE refunds (
    refund_id SERIAL PRIMARY KEY,
    transaction_id INT NOT NULL REFERENCES transactions(transaction_id),
    refund_amount NUMERIC(10,2) NOT NULL,
    refund_date TIMESTAMP NOT NULL,
    reason VARCHAR(100)
);
```

## 2. Sample data

```sql
INSERT INTO relationship_managers (name, reports_to) VALUES
('Priya Sharma', NULL),         -- 1: head of RM team
('Rohit Verma', 1),             -- 2
('Ananya Iyer', 1),             -- 3
('Karan Mehta', 2),             -- 4
('Sneha Kapoor', 2);            -- 5

INSERT INTO users (name, city, signup_date) VALUES
('Aarav Singh', 'Delhi', '2024-01-15'),
('Isha Patel', 'Mumbai', '2024-02-10'),
('Vivaan Rao', 'Bangalore', '2024-03-05'),
('Diya Nair', 'Delhi', '2024-01-20'),
('Kabir Malhotra', 'Pune', '2024-04-12');

INSERT INTO merchants (merchant_name, category, city, rm_id, onboarded_date) VALUES
('ShopEase', 'E-commerce', 'Delhi', 4, '2023-11-01'),
('FlyHigh Travels', 'Travel', 'Mumbai', 5, '2023-12-15'),
('QuickBill', 'Utilities', 'Bangalore', 4, '2024-01-10'),
('FoodNow', 'Food Delivery', 'Pune', 5, '2024-02-01'),
('StreamFlix', 'Entertainment', 'Delhi', 3, '2024-01-25');

INSERT INTO transactions (user_id, merchant_id, amount, payment_method, status, transaction_date) VALUES
(1, 1, 1200.00, 'UPI', 'SUCCESS', '2024-05-01 10:15:00'),
(1, 3, 450.00, 'Card', 'SUCCESS', '2024-05-03 09:00:00'),
(2, 2, 8000.00, 'Netbanking', 'SUCCESS', '2024-05-02 14:30:00'),
(2, 1, 600.00, 'UPI', 'FAILED', '2024-05-05 11:00:00'),
(3, 4, 350.00, 'Wallet', 'SUCCESS', '2024-05-04 20:10:00'),
(3, 5, 199.00, 'Card', 'SUCCESS', '2024-05-06 08:45:00'),
(4, 1, 2200.00, 'UPI', 'SUCCESS', '2024-05-07 13:20:00'),
(4, 4, 500.00, 'UPI', 'PENDING', '2024-05-08 19:00:00'),
(5, 2, 15000.00, 'Card', 'SUCCESS', '2024-05-09 16:00:00'),
(1, 1, 1300.00, 'UPI', 'SUCCESS', '2024-06-01 10:00:00'),
(2, 3, 500.00, 'Card', 'SUCCESS', '2024-06-02 12:00:00'),
(3, 4, 400.00, 'Wallet', 'SUCCESS', '2024-06-03 21:00:00');

INSERT INTO refunds (transaction_id, refund_amount, refund_date, reason) VALUES
(3, 8000.00, '2024-05-10 10:00:00', 'Flight cancelled'),
(7, 500.00, '2024-05-12 09:00:00', 'Duplicate charge');
```

---

## 3. WHERE — filtering

```sql
-- All failed or pending transactions (needs follow-up)
SELECT * FROM transactions WHERE status IN ('FAILED', 'PENDING');

-- High-value UPI transactions
SELECT * FROM transactions WHERE payment_method = 'UPI' AND amount > 1000;
```

## 4. GROUP BY + HAVING — the workhorse of DS SQL

```sql
-- Total successful revenue per merchant, only merchants with 2+ successful transactions
SELECT m.merchant_name, COUNT(*) AS txn_count, SUM(t.amount) AS revenue
FROM transactions t
JOIN merchants m ON m.merchant_id = t.merchant_id
WHERE t.status = 'SUCCESS'
GROUP BY m.merchant_name
HAVING COUNT(*) >= 2
ORDER BY revenue DESC;

-- Success rate per payment method
SELECT payment_method,
       COUNT(*) FILTER (WHERE status = 'SUCCESS') AS successes,
       COUNT(*) AS total,
       ROUND(100.0 * COUNT(*) FILTER (WHERE status = 'SUCCESS') / COUNT(*), 1) AS success_rate_pct
FROM transactions
GROUP BY payment_method;

-- Merchant categories generating more than ₹1000 average per transaction
SELECT m.category, AVG(t.amount) AS avg_txn
FROM transactions t
JOIN merchants m ON m.merchant_id = t.merchant_id
GROUP BY m.category
HAVING AVG(t.amount) > 1000;
```

## 5. Window functions — the ones interviewers actually ask about

```sql
-- ROW_NUMBER: latest transaction per user (common "dedupe" pattern)
SELECT * FROM (
    SELECT *, ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY transaction_date DESC) AS rn
    FROM transactions
) t
WHERE rn = 1;

-- RANK vs DENSE_RANK: rank merchants by total revenue
SELECT m.merchant_name, SUM(t.amount) AS revenue,
       RANK() OVER (ORDER BY SUM(t.amount) DESC) AS revenue_rank,
       DENSE_RANK() OVER (ORDER BY SUM(t.amount) DESC) AS revenue_dense_rank
FROM transactions t
JOIN merchants m ON m.merchant_id = t.merchant_id
WHERE t.status = 'SUCCESS'
GROUP BY m.merchant_name;

-- LAG: month-over-month spend change per user (classic DS query)
WITH monthly_spend AS (
    SELECT user_id, DATE_TRUNC('month', transaction_date) AS month, SUM(amount) AS total
    FROM transactions
    WHERE status = 'SUCCESS'
    GROUP BY user_id, DATE_TRUNC('month', transaction_date)
)
SELECT user_id, month, total,
       LAG(total) OVER (PARTITION BY user_id ORDER BY month) AS prev_month_total,
       total - LAG(total) OVER (PARTITION BY user_id ORDER BY month) AS mom_change
FROM monthly_spend;

-- Running total: cumulative revenue over time (for a revenue-growth chart)
SELECT transaction_date, amount,
       SUM(amount) OVER (ORDER BY transaction_date) AS running_revenue
FROM transactions
WHERE status = 'SUCCESS';

-- Moving average: 3-transaction rolling average spend per user (smoothing noisy data)
SELECT user_id, transaction_date, amount,
       AVG(amount) OVER (PARTITION BY user_id ORDER BY transaction_date
                          ROWS BETWEEN 2 PRECEDING AND CURRENT ROW) AS moving_avg_3
FROM transactions
WHERE status = 'SUCCESS';

-- NTILE: split users into 4 spend quartiles (basis for RFM / targeting)
WITH user_spend AS (
    SELECT user_id, SUM(amount) AS total_spend
    FROM transactions WHERE status = 'SUCCESS'
    GROUP BY user_id
)
SELECT user_id, total_spend, NTILE(4) OVER (ORDER BY total_spend) AS spend_quartile
FROM user_spend;
```

## 6. CTEs — build readable, layered analysis

```sql
-- CTE chaining: find users whose latest transaction failed (churn-risk signal)
WITH ranked_txns AS (
    SELECT *, ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY transaction_date DESC) AS rn
    FROM transactions
),
latest_txn AS (
    SELECT * FROM ranked_txns WHERE rn = 1
)
SELECT u.name, lt.status, lt.transaction_date
FROM latest_txn lt
JOIN users u ON u.user_id = lt.user_id
WHERE lt.status != 'SUCCESS';
```

## 7. Recursive CTE — the RM reporting hierarchy (this is the one that stands out)

```sql
-- Full RM org chart with depth level, starting from the top
WITH RECURSIVE rm_hierarchy AS (
    SELECT rm_id, name, reports_to, 1 AS depth
    FROM relationship_managers
    WHERE reports_to IS NULL
    UNION ALL
    SELECT r.rm_id, r.name, r.reports_to, h.depth + 1
    FROM relationship_managers r
    JOIN rm_hierarchy h ON r.reports_to = h.rm_id
)
SELECT * FROM rm_hierarchy ORDER BY depth, rm_id;

-- Practical use: total revenue rolled up under each RM, including their sub-reports
WITH RECURSIVE rm_tree AS (
    SELECT rm_id, name, reports_to, rm_id AS top_rm
    FROM relationship_managers
    WHERE reports_to IS NULL
    UNION ALL
    SELECT r.rm_id, r.name, r.reports_to, t.top_rm
    FROM relationship_managers r
    JOIN rm_tree t ON r.reports_to = t.rm_id
)
SELECT rt.top_rm, rm.name AS top_rm_name, SUM(t.amount) AS rolled_up_revenue
FROM rm_tree rt
JOIN merchants m ON m.rm_id = rt.rm_id
JOIN transactions t ON t.merchant_id = m.merchant_id AND t.status = 'SUCCESS'
JOIN relationship_managers rm ON rm.rm_id = rt.top_rm
GROUP BY rt.top_rm, rm.name;
```

## 8. DS-flavored business queries (good talking points in interview)

```sql
-- Fraud-style signal: users with >2 failed transactions in a single day
SELECT user_id, DATE(transaction_date) AS txn_day, COUNT(*) AS failed_count
FROM transactions
WHERE status = 'FAILED'
GROUP BY user_id, DATE(transaction_date)
HAVING COUNT(*) > 2;

-- Cohort retention: did users who signed up in a given month transact the following month?
WITH signup_month AS (
    SELECT user_id, DATE_TRUNC('month', signup_date) AS cohort_month FROM users
),
txn_month AS (
    SELECT DISTINCT user_id, DATE_TRUNC('month', transaction_date) AS active_month
    FROM transactions WHERE status = 'SUCCESS'
)
SELECT s.cohort_month, t.active_month, COUNT(DISTINCT s.user_id) AS retained_users
FROM signup_month s
JOIN txn_month t ON t.user_id = s.user_id
GROUP BY s.cohort_month, t.active_month
ORDER BY s.cohort_month, t.active_month;

-- Refund rate per merchant (risk/quality signal)
SELECT m.merchant_name,
       COUNT(DISTINCT t.transaction_id) AS total_txns,
       COUNT(DISTINCT r.refund_id) AS total_refunds,
       ROUND(100.0 * COUNT(DISTINCT r.refund_id) / COUNT(DISTINCT t.transaction_id), 1) AS refund_rate_pct
FROM transactions t
JOIN merchants m ON m.merchant_id = t.merchant_id
LEFT JOIN refunds r ON r.transaction_id = t.transaction_id
GROUP BY m.merchant_name;
```

---

## Concepts covered (map this to your resume/talking points)
WHERE filtering · GROUP BY + HAVING · window functions (ROW_NUMBER, RANK, DENSE_RANK, LAG, running SUM, moving AVG, NTILE) · CTEs (including chained CTEs) · **recursive CTE** on a self-referencing hierarchy · JOIN (inner/left) · self-referencing FK · CASE-free bucketing via NTILE · FILTER clause · CHECK/FK constraints.

## Presentation
Same advice as before — put this on Supabase/Neon (not the DevMountain sandbox), push `schema.sql` + `queries.sql` to GitHub with a short README describing it as "payments analytics practice modeled after a PayU-style gateway," and be ready to explain the recursive CTE and the cohort retention query out loud — those two are the ones likely to prompt follow-up questions.
