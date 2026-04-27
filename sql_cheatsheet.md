# SQL Cheatsheet — Product & Business Analyst Edition

---

## 1. Query Execution Order (Mental Model)

```
Write order:        Execution order:
────────────        ────────────────
SELECT          6   FROM          1
FROM            1   JOIN          2
JOIN            2   WHERE         3
WHERE           3   GROUP BY      4
GROUP BY        4   HAVING        5
HAVING          5   SELECT        6
ORDER BY        7   ORDER BY      7
LIMIT           8   LIMIT         8
```

> **Key insight**: WHERE filters rows *before* aggregation. HAVING filters *after*. You cannot use a SELECT alias in WHERE — it hasn't been computed yet.

---

## 2. JOIN Types — Visual Map

```
Table A    Table B
┌─────┐    ┌─────┐
│  1  │    │  1  │
│  2  │    │  3  │
│  3  │    │  4  │
└─────┘    └─────┘

INNER JOIN          LEFT JOIN           RIGHT JOIN          FULL OUTER JOIN
   ┌──┬──┐            ┌──┬──┐            ┌──┬──┐              ┌──┬──┐
A: │1 │2 │3        A: │1 │2 │3        A: │  │  │3         A: │1 │2 │3
B: │1 │  │3           │1 │  │3        B: │1 │  │3            │1 │  │3
   └──┴──┘            └──┴──┘            │  │  │4            │  │  │4
Result: 1,3         Result: 1,2,3      └──┴──┘            └──┴──┘
                    (nulls for B)     Result: 1,3,4       Result: 1,2,3,4
                                      (nulls for A)       (nulls both sides)

CROSS JOIN: Every row × every row (cartesian product) — use cautiously
SELF JOIN:  Same table joined to itself (e.g., find manager-employee pairs)
```

---

## 3. Aggregation & GROUP BY

```sql
-- Core aggregate functions
SELECT
    user_segment,
    COUNT(*)                    AS total_rows,
    COUNT(DISTINCT user_id)     AS unique_users,  -- deduplicates
    SUM(revenue)                AS total_rev,
    AVG(session_duration)       AS avg_session,
    MIN(created_at)             AS first_seen,
    MAX(created_at)             AS last_seen,
    PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY revenue) AS median_rev
FROM events
WHERE event_date >= '2024-01-01'
GROUP BY user_segment
HAVING COUNT(DISTINCT user_id) > 100   -- filter AFTER grouping
ORDER BY total_rev DESC
LIMIT 10;
```

---

## 4. Window Functions — The Power Tool

```
Regular GROUP BY:              Window Function:
collapses rows                 keeps all rows, adds computed column

user_id | revenue              user_id | revenue | running_total
────────┼────────              ────────┼─────────┼──────────────
A       | 100      →           A       | 100     | 100
B       | 200                  B       | 200     | 300
C       | 50                   C       | 50      | 350
```

```sql
SELECT
    user_id,
    event_date,
    revenue,

    -- Ranking
    ROW_NUMBER()  OVER (PARTITION BY user_id ORDER BY event_date)  AS row_num,
    RANK()        OVER (PARTITION BY user_id ORDER BY revenue DESC) AS rank,
    DENSE_RANK()  OVER (ORDER BY revenue DESC)                      AS dense_rank,
    NTILE(4)      OVER (ORDER BY revenue DESC)                      AS quartile,

    -- Running totals & moving averages
    SUM(revenue)  OVER (PARTITION BY user_id ORDER BY event_date ROWS UNBOUNDED PRECEDING) AS cumulative_rev,
    AVG(revenue)  OVER (ORDER BY event_date ROWS BETWEEN 6 PRECEDING AND CURRENT ROW)      AS rolling_7day_avg,

    -- Lead/Lag (access adjacent rows)
    LAG(revenue, 1)  OVER (PARTITION BY user_id ORDER BY event_date) AS prev_revenue,
    LEAD(revenue, 1) OVER (PARTITION BY user_id ORDER BY event_date) AS next_revenue,

    -- Percent of total
    revenue / SUM(revenue) OVER (PARTITION BY segment) * 100 AS pct_of_segment

FROM transactions;
```

### Frame Clause Reference
```
ROWS UNBOUNDED PRECEDING              → from start to current row
ROWS BETWEEN 6 PRECEDING AND CURRENT ROW → rolling 7-day window
ROWS BETWEEN CURRENT ROW AND UNBOUNDED FOLLOWING → from here to end
RANGE vs ROWS: RANGE uses logical value boundaries; ROWS uses physical positions
```

---

## 5. CTEs & Subqueries

```sql
-- CTE (Common Table Expression) — prefer for readability
WITH
monthly_revenue AS (
    SELECT
        DATE_TRUNC('month', order_date) AS month,
        user_id,
        SUM(amount) AS revenue
    FROM orders
    GROUP BY 1, 2
),
user_cohort AS (
    SELECT user_id, MIN(DATE_TRUNC('month', order_date)) AS cohort_month
    FROM orders
    GROUP BY 1
)
SELECT
    c.cohort_month,
    r.month,
    DATEDIFF('month', c.cohort_month, r.month) AS months_since_acquisition,
    COUNT(DISTINCT r.user_id) AS active_users,
    SUM(r.revenue) AS total_revenue
FROM monthly_revenue r
JOIN user_cohort c USING (user_id)
GROUP BY 1, 2, 3
ORDER BY 1, 3;
```

---

## 6. Product Analytics Patterns

### Funnel Analysis
```sql
-- Step-by-step funnel with conversion rates
WITH funnel AS (
    SELECT
        COUNT(DISTINCT CASE WHEN event = 'page_view'    THEN user_id END) AS step1_view,
        COUNT(DISTINCT CASE WHEN event = 'add_to_cart'  THEN user_id END) AS step2_cart,
        COUNT(DISTINCT CASE WHEN event = 'checkout'     THEN user_id END) AS step3_checkout,
        COUNT(DISTINCT CASE WHEN event = 'purchase'     THEN user_id END) AS step4_purchase
    FROM events
    WHERE event_date >= CURRENT_DATE - INTERVAL '30 days'
)
SELECT
    step1_view,
    step2_cart,
    step3_checkout,
    step4_purchase,
    ROUND(step2_cart  * 100.0 / step1_view,    2) AS view_to_cart_pct,
    ROUND(step3_checkout * 100.0 / step2_cart, 2) AS cart_to_checkout_pct,
    ROUND(step4_purchase * 100.0 / step3_checkout, 2) AS checkout_to_purchase_pct,
    ROUND(step4_purchase * 100.0 / step1_view, 2) AS overall_conversion_pct
FROM funnel;
```

### Cohort Retention
```sql
WITH cohorts AS (
    SELECT user_id, DATE_TRUNC('week', MIN(created_at)) AS cohort_week
    FROM users GROUP BY 1
),
activity AS (
    SELECT DISTINCT user_id, DATE_TRUNC('week', event_date) AS active_week
    FROM events
),
cohort_activity AS (
    SELECT
        c.cohort_week,
        DATEDIFF('week', c.cohort_week, a.active_week) AS week_number,
        COUNT(DISTINCT a.user_id) AS retained_users
    FROM cohorts c
    JOIN activity a USING (user_id)
    GROUP BY 1, 2
),
cohort_size AS (
    SELECT cohort_week, COUNT(*) AS cohort_size FROM cohorts GROUP BY 1
)
SELECT
    ca.cohort_week,
    ca.week_number,
    ca.retained_users,
    cs.cohort_size,
    ROUND(ca.retained_users * 100.0 / cs.cohort_size, 1) AS retention_rate
FROM cohort_activity ca
JOIN cohort_size cs USING (cohort_week)
ORDER BY 1, 2;
```

### DAU / WAU / MAU & Stickiness
```sql
WITH dau AS (
    SELECT event_date, COUNT(DISTINCT user_id) AS daily_active_users
    FROM events GROUP BY 1
),
mau AS (
    SELECT
        DATE_TRUNC('month', event_date) AS month,
        COUNT(DISTINCT user_id) AS monthly_active_users
    FROM events GROUP BY 1
)
-- Stickiness = DAU/MAU ratio (higher = more habitual use)
SELECT
    d.event_date,
    d.daily_active_users,
    m.monthly_active_users,
    ROUND(d.daily_active_users * 100.0 / m.monthly_active_users, 1) AS stickiness_pct
FROM dau d
JOIN mau m ON DATE_TRUNC('month', d.event_date) = m.month;
```

### Session Analysis
```sql
-- Identify sessions by 30-min inactivity gap
WITH gaps AS (
    SELECT
        user_id,
        event_time,
        LAG(event_time) OVER (PARTITION BY user_id ORDER BY event_time) AS prev_time
    FROM events
),
sessions AS (
    SELECT
        user_id,
        event_time,
        SUM(CASE WHEN prev_time IS NULL OR
                      event_time - prev_time > INTERVAL '30 minutes'
             THEN 1 ELSE 0 END)
        OVER (PARTITION BY user_id ORDER BY event_time) AS session_id
    FROM gaps
)
SELECT
    user_id,
    session_id,
    MIN(event_time) AS session_start,
    MAX(event_time) AS session_end,
    COUNT(*) AS events_in_session,
    DATEDIFF('minute', MIN(event_time), MAX(event_time)) AS session_duration_min
FROM sessions
GROUP BY 1, 2;
```

---

## 7. CASE WHEN — Swiss Army Knife

```sql
-- Segmentation
SELECT
    user_id,
    CASE
        WHEN ltv >= 500 THEN 'High Value'
        WHEN ltv >= 100 THEN 'Mid Value'
        WHEN ltv > 0    THEN 'Low Value'
        ELSE                 'No Purchase'
    END AS value_segment,

    -- Pivot rows to columns (manual pivot)
    SUM(CASE WHEN channel = 'organic' THEN revenue ELSE 0 END) AS organic_rev,
    SUM(CASE WHEN channel = 'paid'    THEN revenue ELSE 0 END) AS paid_rev,
    SUM(CASE WHEN channel = 'email'   THEN revenue ELSE 0 END) AS email_rev
FROM users
GROUP BY 1, 2;
```

---

## 8. Date & Time Functions

```sql
-- Common date operations (adjust syntax per DB)
DATE_TRUNC('week', ts)                     -- floor to week start
DATE_PART('dow', ts)                       -- day of week (0=Sun)
DATEDIFF('day', start_date, end_date)      -- days between
DATEADD('month', -3, CURRENT_DATE)         -- 3 months ago
TO_CHAR(ts, 'YYYY-MM')                     -- format as string
CURRENT_DATE - INTERVAL '7 days'           -- last 7 days
EXTRACT(HOUR FROM ts)                      -- hour of day

-- Period-over-period comparison
WITH daily AS (
    SELECT DATE_TRUNC('day', ts) AS d, SUM(revenue) AS rev FROM orders GROUP BY 1
)
SELECT
    d,
    rev AS current_rev,
    LAG(rev, 7) OVER (ORDER BY d) AS rev_7d_ago,
    ROUND((rev - LAG(rev, 7) OVER (ORDER BY d)) * 100.0
          / NULLIF(LAG(rev, 7) OVER (ORDER BY d), 0), 1) AS wow_pct
FROM daily;
```

---

## 9. NULL Handling

```sql
COALESCE(col1, col2, 'default')  -- first non-null value
NULLIF(a, b)                     -- returns NULL if a = b (avoids div/0)
IS NULL / IS NOT NULL            -- never use = NULL
IFNULL(col, 0)                   -- MySQL/BigQuery shorthand

-- Safe division
revenue / NULLIF(cost, 0)        -- avoids division by zero
```

---

## 10. Performance Optimization

```
Decision flowchart:
Query is slow?
    │
    ├── Is the table large (>10M rows)?
    │       └── Are you filtering on an un-indexed column? → Add index / partition filter
    │
    ├── Are you using SELECT *?
    │       └── Select only needed columns (reduces I/O + memory)
    │
    ├── Are you joining large tables?
    │       └── Filter each table in a CTE/subquery BEFORE joining
    │
    ├── Are you using functions on indexed columns in WHERE?
    │       └── WHERE DATE(created_at) = today   ← breaks index
    │           WHERE created_at >= today AND created_at < tomorrow  ← uses index
    │
    └── Are you running window functions on huge datasets?
            └── Pre-aggregate in a CTE first, then window
```

```sql
-- Anti-patterns vs best practices
-- ✗ Bad: function on column in WHERE
WHERE YEAR(order_date) = 2024

-- ✓ Good: range filter (index-friendly)
WHERE order_date >= '2024-01-01' AND order_date < '2025-01-01'

-- ✗ Bad: correlated subquery (runs once per row)
SELECT *, (SELECT MAX(order_date) FROM orders o2 WHERE o2.user_id = o1.user_id) FROM orders o1

-- ✓ Good: window function (single pass)
SELECT *, MAX(order_date) OVER (PARTITION BY user_id) FROM orders
```

---

## 11. Advanced: UNNEST, JSON, ARRAY

```sql
-- BigQuery: unnest repeated fields
SELECT user_id, item
FROM orders, UNNEST(items) AS item

-- Extract JSON fields (PostgreSQL/BigQuery)
SELECT
    event_properties->>'page_name' AS page,
    JSON_EXTRACT_SCALAR(props, '$.user.plan') AS plan
FROM events;
```

---

## 12. Interview Answer Framework

```
When given a SQL product question:

1. CLARIFY scope    → "Is this for all users or a specific cohort?"
2. DEFINE metrics   → "By 'active', I mean at least 1 session in 7 days"
3. SKETCH logic     → talk through JOINs and filters before typing
4. WRITE CTE-first  → modular, readable, easier to debug
5. HANDLE NULLS     → mention COALESCE / NULLIF proactively
6. VALIDATE output  → "I'd check row counts at each step"
7. MENTION perf     → "In prod, I'd partition by date and add index on user_id"
```

---

## Quick Reference — Common Gotchas

| Gotcha | Wrong | Right |
|--------|-------|-------|
| Count distinct | `COUNT(user_id)` | `COUNT(DISTINCT user_id)` |
| NULL in aggregation | `AVG` skips NULLs silently | Use `COALESCE` to treat NULL as 0 if needed |
| Division by zero | `a / b` | `a / NULLIF(b, 0)` |
| Filter before or after agg | `WHERE count > 5` | `HAVING count > 5` |
| Alias in WHERE | `WHERE revenue_calc > 0` | Alias doesn't exist yet; repeat expression |
| RANK vs DENSE_RANK | RANK skips numbers on ties | DENSE_RANK never skips |
| Self-join vs window | Correlated subquery is slow | Use `LAG/LEAD` instead |
