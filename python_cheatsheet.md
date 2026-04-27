# Python Cheatsheet — Product & Business Analyst Edition

---

## 1. Mental Model: Python Data Stack

```
Raw Data (CSV / DB / API)
        │
        ▼
   pandas / polars          ← manipulation, cleaning, aggregation
        │
        ▼
   numpy / scipy            ← math, stats, arrays
        │
        ▼
   matplotlib / seaborn /   ← visualization
   plotly
        │
        ▼
   scipy.stats /            ← hypothesis testing, A/B tests
   statsmodels / pingouin
        │
        ▼
   scikit-learn             ← ML (segmentation, forecasting)
```

---

## 2. Pandas Essentials — Read & Inspect

```python
import pandas as pd
import numpy as np

# ── Load data ──────────────────────────────────────────
df = pd.read_csv('data.csv', parse_dates=['created_at'])
df = pd.read_excel('data.xlsx', sheet_name='Sheet1')
df = pd.read_json('data.json')

# Connect to database (SQLAlchemy)
from sqlalchemy import create_engine
engine = create_engine('postgresql://user:pw@host/db')
df = pd.read_sql("SELECT * FROM events WHERE dt >= '2024-01-01'", engine)

# ── First look ─────────────────────────────────────────
df.shape            # (rows, cols)
df.dtypes           # column types
df.info()           # types + null counts
df.describe()       # stats for numeric cols
df.head(5)
df.nunique()        # unique values per column
df.isnull().sum()   # null count per column
df.duplicated().sum()
```

---

## 3. Selecting & Filtering

```python
# Column selection
df['col']                          # Series
df[['col1', 'col2']]               # DataFrame

# Row filtering
df[df['revenue'] > 100]
df[df['status'].isin(['active', 'trial'])]
df[df['name'].str.contains('Pro', na=False)]
df.query("revenue > 100 and segment == 'enterprise'")  # readable alternative

# loc vs iloc
df.loc[df['country'] == 'US', ['user_id', 'revenue']]  # label-based
df.iloc[0:5, 0:3]                                       # position-based

# Multiple conditions
mask = (df['revenue'] > 100) & (df['created_at'] >= '2024-01-01')
df[mask]
```

---

## 4. Cleaning & Transforming

```python
# ── Handle nulls ───────────────────────────────────────
df.dropna(subset=['user_id'])          # drop rows where user_id is null
df['revenue'].fillna(0)               # fill nulls with 0
df['segment'].fillna('unknown')

# ── Type conversion ────────────────────────────────────
df['revenue'] = pd.to_numeric(df['revenue'], errors='coerce')  # coerce bad → NaN
df['created_at'] = pd.to_datetime(df['created_at'])
df['is_paid'] = df['plan'].map({'free': False, 'pro': True})

# ── String ops ────────────────────────────────────────
df['email'].str.lower()
df['name'].str.strip()
df['url'].str.extract(r'/product/(\d+)')   # regex capture group

# ── Date features ─────────────────────────────────────
df['month']     = df['created_at'].dt.to_period('M')
df['dayofweek'] = df['created_at'].dt.dayofweek   # 0=Mon
df['hour']      = df['created_at'].dt.hour
df['days_old']  = (pd.Timestamp.now() - df['created_at']).dt.days

# ── Create new columns ────────────────────────────────
df['arpu'] = df['revenue'] / df['active_users']
df['segment'] = pd.cut(df['ltv'], bins=[0, 100, 500, np.inf],
                        labels=['low', 'mid', 'high'])
df['tier'] = np.where(df['revenue'] > 500, 'Enterprise', 'SMB')
```

---

## 5. GroupBy & Aggregation

```python
# Basic groupby
df.groupby('segment')['revenue'].sum()
df.groupby('segment')['revenue'].agg(['sum', 'mean', 'count'])

# Multiple columns
df.groupby(['segment', 'country']).agg(
    total_rev   = ('revenue', 'sum'),
    avg_rev     = ('revenue', 'mean'),
    unique_users= ('user_id', 'nunique'),
    first_seen  = ('created_at', 'min')
).reset_index()

# Transform — keeps original shape (like window functions)
df['segment_avg'] = df.groupby('segment')['revenue'].transform('mean')
df['rank_in_seg'] = df.groupby('segment')['revenue'].rank(ascending=False)
df['pct_of_total'] = df['revenue'] / df.groupby('segment')['revenue'].transform('sum')

# Rolling / expanding
df = df.sort_values('date')
df['rolling_7d_rev']    = df.groupby('user_id')['revenue'].transform(
                              lambda x: x.rolling(7).mean())
df['cumulative_rev']    = df.groupby('user_id')['revenue'].cumsum()
```

---

## 6. Merge / Join

```python
# merge = SQL JOIN
pd.merge(users, orders, on='user_id', how='inner')   # INNER
pd.merge(users, orders, on='user_id', how='left')    # LEFT
pd.merge(users, orders, on='user_id', how='outer')   # FULL OUTER

# Different column names
pd.merge(df1, df2, left_on='uid', right_on='user_id')

# Stack DataFrames vertically
pd.concat([df_jan, df_feb, df_mar], ignore_index=True)

# ── Common pitfall: many-to-many explodes rows ─────────
# Always check: assert len(merged) == expected_rows
assert not merged.duplicated('user_id').any(), "Unexpected duplicates after merge"
```

---

## 7. Pivot Tables & Crosstabs

```python
# Pivot table — like Excel pivot
pivot = df.pivot_table(
    values='revenue',
    index='segment',
    columns='quarter',
    aggfunc='sum',
    fill_value=0,
    margins=True      # adds totals row/col
)

# Crosstab — frequency / proportions
pd.crosstab(df['segment'], df['channel'], normalize='index')  # row %
pd.crosstab(df['segment'], df['channel'], values=df['revenue'], aggfunc='sum')

# Melt — wide → long (inverse of pivot)
pd.melt(df, id_vars=['user_id', 'date'],
        value_vars=['rev_organic', 'rev_paid'],
        var_name='channel', value_name='revenue')
```

---

## 8. Product Analytics Patterns

### Funnel Analysis
```python
def funnel_analysis(df, steps, user_col='user_id'):
    """
    df: events DataFrame with columns [user_col, 'event']
    steps: ordered list of event names
    """
    counts = {}
    for step in steps:
        users_at_step = set(df[df['event'] == step][user_col])
        if counts:
            # must have completed previous step
            prev_users = counts[steps[steps.index(step)-1]]['users']
            users_at_step &= prev_users
        counts[step] = {'users': users_at_step, 'n': len(users_at_step)}

    result = pd.DataFrame([
        {'step': s, 'users': v['n'],
         'conv_from_prev': v['n']/counts[steps[i-1]]['n'] if i > 0 else 1.0,
         'conv_from_top':  v['n']/counts[steps[0]]['n']}
        for i, (s, v) in enumerate(counts.items())
    ])
    return result

steps = ['page_view', 'signup_start', 'signup_complete', 'first_purchase']
funnel_analysis(events_df, steps)
```

### Cohort Retention
```python
def cohort_retention(df, user_col='user_id', date_col='event_date', freq='M'):
    df = df.copy()
    df[date_col] = pd.to_datetime(df[date_col])
    df['period'] = df[date_col].dt.to_period(freq)

    cohorts = df.groupby(user_col)['period'].min().rename('cohort')
    df = df.join(cohorts, on=user_col)

    df['period_number'] = (df['period'] - df['cohort']).apply(lambda x: x.n)

    cohort_data = df.groupby(['cohort', 'period_number'])[user_col].nunique()
    cohort_size = cohort_data.xs(0, level='period_number')
    retention = cohort_data.div(cohort_size, level='cohort').unstack()
    return retention

retention_matrix = cohort_retention(events_df)

# Heatmap visualization
import seaborn as sns, matplotlib.pyplot as plt
plt.figure(figsize=(12, 6))
sns.heatmap(retention_matrix, annot=True, fmt='.0%', cmap='YlOrRd_r',
            vmin=0, vmax=1)
plt.title('Cohort Retention Matrix')
plt.tight_layout()
```

### RFM Segmentation
```python
from datetime import date

snapshot_date = date.today()

rfm = orders.groupby('user_id').agg(
    recency  = ('order_date', lambda x: (snapshot_date - x.max().date()).days),
    frequency= ('order_id', 'count'),
    monetary = ('revenue', 'sum')
).reset_index()

# Score 1-5 (5 = best)
rfm['R'] = pd.qcut(rfm['recency'],   5, labels=[5,4,3,2,1])   # lower recency → better
rfm['F'] = pd.qcut(rfm['frequency'].rank(method='first'), 5, labels=[1,2,3,4,5])
rfm['M'] = pd.qcut(rfm['monetary'].rank(method='first'),  5, labels=[1,2,3,4,5])

rfm['rfm_score'] = rfm[['R','F','M']].astype(int).sum(axis=1)

def rfm_segment(row):
    if row['R'] >= 4 and row['F'] >= 4: return 'Champions'
    if row['R'] >= 3 and row['F'] >= 3: return 'Loyal'
    if row['R'] >= 4 and row['F'] <= 2: return 'New Customer'
    if row['R'] <= 2 and row['F'] >= 3: return 'At Risk'
    if row['R'] <= 2 and row['F'] <= 2: return 'Lost'
    return 'Potential Loyalist'

rfm['segment'] = rfm.apply(rfm_segment, axis=1)
```

---

## 9. A/B Testing

```python
from scipy import stats
import numpy as np

# ── Two-proportion z-test (conversion rates) ──────────
def ab_test_proportions(control_conv, control_n, test_conv, test_n, alpha=0.05):
    p_c = control_conv / control_n
    p_t = test_conv / test_n
    p_pool = (control_conv + test_conv) / (control_n + test_n)

    se = np.sqrt(p_pool * (1 - p_pool) * (1/control_n + 1/test_n))
    z  = (p_t - p_c) / se
    p_value = 2 * (1 - stats.norm.cdf(abs(z)))

    lift = (p_t - p_c) / p_c * 100

    print(f"Control:  {p_c:.2%}  (n={control_n:,})")
    print(f"Test:     {p_t:.2%}  (n={test_n:,})")
    print(f"Lift:     {lift:+.1f}%")
    print(f"Z-stat:   {z:.3f}")
    print(f"P-value:  {p_value:.4f}")
    print(f"Result:   {'✓ Significant' if p_value < alpha else '✗ Not Significant'} (α={alpha})")
    return p_value < alpha

ab_test_proportions(480, 10000, 530, 10000)

# ── T-test for continuous metrics (revenue, session time) ──
def ab_test_means(control_vals, test_vals, alpha=0.05):
    t_stat, p_value = stats.ttest_ind(control_vals, test_vals)
    lift = (test_vals.mean() - control_vals.mean()) / control_vals.mean() * 100
    print(f"Control mean: {control_vals.mean():.2f}")
    print(f"Test mean:    {test_vals.mean():.2f}")
    print(f"Lift:         {lift:+.1f}%")
    print(f"P-value:      {p_value:.4f}")
    print(f"Result:       {'✓ Significant' if p_value < alpha else '✗ Not Significant'}")

# ── Sample size calculator ──────────────────────────────
def required_sample_size(baseline_rate, mde, alpha=0.05, power=0.8):
    """MDE = minimum detectable effect (e.g., 0.02 for 2% absolute lift)"""
    from statsmodels.stats.power import NormalIndPower
    effect_size = mde / np.sqrt(baseline_rate * (1 - baseline_rate))
    analysis = NormalIndPower()
    n = analysis.solve_power(effect_size=effect_size, alpha=alpha, power=power)
    return int(np.ceil(n))

print(f"Need {required_sample_size(0.05, 0.01):,} users per variant")
```

---

## 10. Visualization Quick-Reference

```python
import matplotlib.pyplot as plt
import seaborn as sns

fig, axes = plt.subplots(2, 3, figsize=(15, 8))

# Bar chart — category comparison
df.groupby('segment')['revenue'].sum().plot.bar(ax=axes[0,0], title='Revenue by Segment')

# Line chart — time series
df.groupby('date')['revenue'].sum().plot(ax=axes[0,1], title='Revenue Over Time')

# Histogram — distribution
df['session_duration'].hist(bins=30, ax=axes[0,2])
axes[0,2].set_title('Session Duration Distribution')

# Scatter — correlation
axes[1,0].scatter(df['sessions'], df['revenue'], alpha=0.3)
axes[1,0].set(xlabel='Sessions', ylabel='Revenue', title='Sessions vs Revenue')

# Heatmap — correlation matrix
sns.heatmap(df[['revenue','sessions','ltv']].corr(),
            annot=True, cmap='coolwarm', ax=axes[1,1])

# Box plot — distribution by group
df.boxplot(column='revenue', by='segment', ax=axes[1,2])

plt.tight_layout()
plt.savefig('analysis.png', dpi=150, bbox_inches='tight')
```

---

## 11. Performance Tips

```
Decision: slow pandas code?
    │
    ├── Using .iterrows() or .apply()?
    │       └── Replace with vectorized operations (df['a'] + df['b'])
    │
    ├── Loading full table from DB?
    │       └── Push filters into SQL query, not pandas
    │
    ├── Joining large DataFrames?
    │       └── Ensure join keys are same dtype; sort before merge
    │
    ├── DataFrame > 5M rows?
    │       └── Consider polars (5-50x faster) or chunked processing
    │
    └── Running same operation many times?
            └── Vectorize with numpy, or use .apply() only as last resort
```

```python
# ✗ Slow: row-by-row loop
for i, row in df.iterrows():
    df.at[i, 'tax'] = row['revenue'] * 0.1

# ✓ Fast: vectorized
df['tax'] = df['revenue'] * 0.1

# ✗ Slow: apply for simple math
df['score'] = df.apply(lambda r: r['a'] * r['b'] + r['c'], axis=1)

# ✓ Fast: vectorized numpy
df['score'] = df['a'] * df['b'] + df['c']
```

---

## 12. Interview Answer Framework

```
Given a product data question:

1. RESTATE        → "So we want to find the top 10% of users by LTV..."
2. EXPLORE first  → df.shape, df.dtypes, df.isnull().sum()
3. CLEAN          → handle nulls, types, duplicates explicitly
4. COMPUTE        → groupby / merge / window
5. VALIDATE       → sanity check row counts, % distributions
6. VISUALIZE      → "I'd plot this as a bar chart / heatmap..."
7. INTERPRET      → "This suggests segment X drives 60% of revenue..."
```

---

## Quick Reference Table

| Task | Method |
|------|--------|
| Unique count | `df['col'].nunique()` |
| Value frequencies | `df['col'].value_counts(normalize=True)` |
| Correlation | `df[cols].corr()` |
| Quantiles | `df['col'].quantile([.25,.5,.75,.9,.99])` |
| Filter top N | `df.nlargest(10, 'revenue')` |
| Rank within group | `df.groupby('seg')['rev'].rank(pct=True)` |
| Conditional column | `np.where(cond, val_true, val_false)` |
| Multiple conditions | `np.select([c1,c2], [v1,v2], default=v3)` |
| Lag/shift | `df.groupby('user')['rev'].shift(1)` |
| Running total | `df.groupby('user')['rev'].cumsum()` |
