# Analytical Thinking & Product Frameworks Cheatsheet
### For Product Managers, Business Analysts & Product Specialists

---

## 1. The Universal Problem-Solving Flow

```
Any analytical question → apply this loop:

    ┌─────────────────────────────────────────────┐
    │                                             │
    ▼                                             │
CLARIFY                                          │
  "What exactly are we solving?"                 │
  • Define the metric / outcome                  │
  • Scope: who, what, when, where                │
  • What decision does this inform?              │
    │                                             │
    ▼                                             │
STRUCTURE                                        │
  "Break it into parts"                          │
  • MECE decomposition                           │
  • Issue tree / hypothesis tree                 │
    │                                             │
    ▼                                             │
ANALYZE                                          │
  "What does the data say?"                      │
  • Quantify each part                           │
  • Identify anomalies / outliers                │
  • Compare: period-over-period, cohort, segment │
    │                                             │
    ▼                                             │
SYNTHESIZE                                       │
  "So what?"                                     │
  • Identify root cause                          │
  • Prioritize findings                          │
  • Formulate recommendation                    │
    │                                             │
    ▼                                             │
DECIDE / RECOMMEND                               │
  "What do we do?"                               │
  • Hypothesis → test                            │
  • Tradeoffs acknowledged                       │
  • Success metric defined                       │
    │                                             │
    └─────────────────────────────────────────────┘
              (validate, iterate)
```

---

## 2. Metric Diagnosis Framework — "Metric Dropped"

```
A metric dropped / spiked. How do you investigate?

STEP 1: Is the data real?
    ├── Check for instrumentation/logging errors
    ├── Check ETL pipeline failures or delays
    └── Cross-validate with a secondary source

STEP 2: Scope the change
    ├── When exactly did it change? (point-in-time vs gradual)
    ├── Is it all segments or specific ones?
    │     └── Break down by: platform, country, plan, cohort, channel
    └── Is it the numerator, denominator, or both?
          (e.g., conversion = signups/visits — which moved?)

STEP 3: Correlate with events
    ├── Product releases / feature flags (what shipped?)
    ├── Marketing campaigns / traffic source mix shift
    ├── Seasonality / holidays
    ├── Competitor moves / external events
    └── Infrastructure changes

STEP 4: Form hypotheses
    "The drop is because [X] caused [Y] users to [Z]"
    Test each hypothesis with data

STEP 5: Quantify impact
    "Segment X (20% of users) explains 80% of the drop"

STEP 6: Recommend action
    • If instrumentation bug → fix pipeline, reprocess
    • If product regression → rollback / hotfix
    • If mix shift → investigate acquisition quality
    • If external → monitor and communicate to stakeholders
```

---

## 3. MECE Decomposition

```
MECE = Mutually Exclusive, Collectively Exhaustive

Revenue = Users × ARPU
        = (New Users + Retained Users) × ARPU

or:

Revenue = Volume × Price
        = (# Transactions) × (Avg Order Value)

or:

Revenue = Σ (Segment_i Revenue)
        = Enterprise + Mid-Market + SMB + Free→Paid

Tip: When asked "why is revenue down?" decompose before guessing:
  Revenue
    ├── # Customers
    │     ├── New customers (acquisition)
    │     └── Retained customers (retention / churn)
    └── Revenue per customer
          ├── Price (did we change pricing?)
          ├── Usage (are customers using less?)
          └── Mix (are more customers on lower plans?)
```

---

## 4. North Star Metric Framework

```
ONE North Star Metric (NSM)
  → best single predictor of long-term business success
  → captures value delivered to users

         NSM
          │
    ┌─────┴──────┐
    ▼            ▼
Input         Input
Metric 1      Metric 2
 (e.g.,        (e.g.,
 Acquisition)  Engagement)

Examples by business model:
┌─────────────────────┬────────────────────────────────┐
│ Company Type        │ North Star Metric              │
├─────────────────────┼────────────────────────────────┤
│ SaaS / B2B          │ Weekly Active Accounts          │
│ Marketplace         │ GMV / Monthly Transactions      │
│ Consumer social     │ DAU or Time-in-app              │
│ E-commerce          │ Orders per month                │
│ Media / content     │ Content consumed per user       │
│ Freemium            │ Users hitting "aha moment"      │
└─────────────────────┴────────────────────────────────┘

NSM must be:
  ✓ Measurable
  ✓ Leading indicator of revenue
  ✓ Reflects real user value (not vanity)
  ✓ Actionable by the team
```

---

## 5. AARRR (Pirate Metrics) Framework

```
ACQUISITION   → How do users find you?
      │           Metrics: CAC, channel conversion rates, traffic
      │
      ▼
ACTIVATION    → Do users have a great first experience?
      │           Metrics: onboarding completion, time-to-value,
      │           "aha moment" rate
      │
      ▼
RETENTION     → Do users come back?
      │           Metrics: Day 1/7/30 retention, churn rate,
      │           cohort curves
      │
      ▼
REVENUE       → Do users pay?
      │           Metrics: MRR, ARPU, LTV, conversion (free→paid)
      │
      ▼
REFERRAL      → Do users refer others?
                Metrics: NPS, virality coefficient (K-factor),
                referral rate

Diagnosis: which stage is the biggest leak?
  Acquisition good, Activation bad? → Fix onboarding
  Activation good, Retention bad?   → Fix core value loop
  Retention good, Revenue bad?      → Fix monetization/pricing
```

---

## 6. HEART Framework (Google) — UX Metrics

```
H — Happiness      → user satisfaction (surveys, NPS, CSAT)
E — Engagement     → depth of interaction (sessions, actions/session)
A — Adoption       → new users / feature adoption rate
R — Retention      → % returning in a given window
T — Task Success   → completion rate, error rate, time-on-task

Apply Goal-Signal-Metric (GSM) for each:

┌──────────┬────────────────────────────┬──────────────────────────┐
│ HEART    │ Goal                       │ Signal → Metric          │
├──────────┼────────────────────────────┼──────────────────────────┤
│ Happiness│ Users satisfied w/ search  │ Post-search rating → NPS │
│ Engagement│ Users use search daily    │ Queries/active user/day  │
│ Adoption │ New users try search       │ % users w/ ≥1 search     │
│ Retention│ Users return week-over-wk  │ W2 retention rate        │
│ Task     │ Users find what they need  │ Zero-result rate         │
└──────────┴────────────────────────────┴──────────────────────────┘
```

---

## 7. A/B Testing Framework

```
Full A/B Test Lifecycle:

1. HYPOTHESIS
   "If we [change X], then [metric Y] will [increase/decrease]
    because [user behavior reason]"

2. DESIGN
   ├── Define primary metric (one) + guardrail metrics
   ├── Calculate sample size (use power analysis: α=0.05, power=0.8)
   ├── Set experiment duration (min 1–2 full business cycles)
   └── Define success criteria BEFORE running

3. RUN
   ├── Random assignment (user-level, not session-level)
   ├── Check for sample ratio mismatch (SRM)
   └── Monitor for novelty effects

4. ANALYZE
   ├── Check SRM first: expected vs actual split
   ├── Run statistical test (t-test / z-test / chi-squared)
   ├── Check primary metric significance
   ├── Review guardrail metrics (did we break anything?)
   └── Segment analysis (did it work for all groups?)

5. DECIDE
   ├── p < 0.05 AND practical significance → Ship
   ├── Not significant → Don't ship; learn
   ├── Mixed results → Investigate segments
   └── Negative result → Roll back

Common mistakes:
  ✗ Peeking early and stopping when significant
  ✗ Testing too many metrics (multiple comparisons inflate false positives)
  ✗ Running too short (underpowered)
  ✗ Not checking for SRM (broken randomization)
  ✗ Ignoring novelty effects (new feature spikes then reverts)
```

---

## 8. Product Prioritization Frameworks

### RICE
```
RICE Score = (Reach × Impact × Confidence) / Effort

  Reach      → # users affected per quarter
  Impact     → 0.25 (minimal) | 0.5 | 1 | 2 | 3 (massive)
  Confidence → 50% (low) | 80% (medium) | 100% (high)
  Effort     → person-months

Higher score = higher priority
```

### ICE
```
ICE Score = Impact × Confidence × Ease

Fast, lightweight — good for early-stage prioritization
```

### Impact vs Effort Matrix
```
             Low Effort    High Effort
            ┌─────────────┬─────────────┐
High Impact │  Quick Wins │ Major Bets  │
            │  (DO FIRST) │ (PLAN)      │
            ├─────────────┼─────────────┤
Low Impact  │  Fill-ins   │ Thankless   │
            │  (IF TIME)  │ (AVOID)     │
            └─────────────┴─────────────┘
```

### Jobs-to-be-Done (JTBD) Framework
```
"When I [situation], I want to [motivation],
 so I can [outcome]"

Not: "Users want a faster horse"
But: "When I'm late to a meeting, I want to arrive quickly,
     so I can be seen as professional"

Product implication: solve the job, not the feature request
```

---

## 9. Root Cause Analysis (5 Whys)

```
Example: Churn increased 15% this month

Why 1: Why did churn increase?
  → Customers in the SMB segment churned more

Why 2: Why did SMB churn more?
  → They weren't using the core feature (file sharing)

Why 3: Why weren't they using file sharing?
  → They didn't know it existed (no discovery in UI)

Why 4: Why was there no discovery?
  → Feature launched without onboarding tooltip

Why 5: Why did it launch without onboarding?
  → No PM-design checklist for new feature launches

Root Cause: Process gap — no launch checklist
Fix: Create feature launch checklist, add onboarding tooltip
```

---

## 10. Presentation & Communication Framework

### Pyramid Principle (SCQA)
```
S — Situation     "We launched the new onboarding flow 6 weeks ago."
C — Complication  "Activation rate has dropped 12% since launch."
Q — Question      "What is causing the drop and what should we do?"
A — Answer        "The drop is driven by mobile users; we recommend
                   reverting the mobile UI while fixing the scroll bug."

Then support with:
  → Data (the 12% breakdown by platform)
  → Analysis (regression to pre-launch baseline)
  → Options (revert vs hotfix vs accept)
  → Recommendation with confidence
```

### Stakeholder Communication Tiers
```
Executive (5 min):    Headline + 1-2 data points + recommendation
Manager (15 min):     SCQA + key charts + options + ask
Team (30 min):        Full analysis + methodology + next steps
```

---

## 11. Metrics Hierarchy (SaaS)

```
Business Health
      │
      ├── GROWTH
      │     ├── MRR Growth Rate (MoM %)
      │     ├── New MRR (new customers × ARPU)
      │     ├── Expansion MRR (upsells)
      │     └── Logo Growth
      │
      ├── RETENTION
      │     ├── Gross Revenue Retention (GRR)  ← ≥85% healthy
      │     ├── Net Revenue Retention (NRR)    ← ≥100% = growing without new
      │     ├── Logo Churn Rate               ← <5% annually healthy
      │     └── Customer Health Score
      │
      ├── EFFICIENCY
      │     ├── CAC & CAC Payback Period       ← <12 months healthy
      │     ├── LTV:CAC Ratio                 ← >3x healthy
      │     └── Magic Number (Sales efficiency)
      │
      └── ENGAGEMENT
            ├── DAU/WAU/MAU
            ├── Feature Adoption Rate
            └── NPS / CSAT
```

---

## 12. Common Interview Question Playbooks

### "How would you measure success of [feature]?"
```
1. Clarify the feature's goal (engagement? revenue? retention?)
2. Name a primary metric (tied to the goal)
3. Name 2–3 supporting metrics
4. Name 1–2 guardrail metrics (ensure you don't break anything)
5. Describe measurement approach (A/B test vs observational)

Example — "Measure success of a new notification system":
  Primary:    7-day retention rate of users who received notification
  Supporting: Click-through rate, downstream conversion rate
  Guardrail:  Unsubscribe rate (<2%), session duration (no decrease)
```

### "Design a metric for [product area]"
```
1. Identify the user goal in that area
2. Identify the business goal
3. Find the metric that captures both
4. Check: is it measurable, actionable, not gameable?
5. Define the denominator carefully
6. Address leading vs lagging (prefer leading when possible)
```

### "Why is [metric] down?"
```
Use the Diagnosis Framework (Section 2):
  1. Validate data quality
  2. Scope: when, which segments, which funnel step
  3. Correlate with product/marketing events
  4. Hypothesize root cause
  5. Quantify the impact per hypothesis
  6. Recommend action
```

### "Estimate [product metric]"
```
Fermi estimation structure:
  Total = Population × Penetration × Usage Rate

Example — estimate daily Uber rides in NYC:
  NYC population:         8M
  Adults w/ smartphones:  6M (75%)
  Use ride-share:         2.4M (40%)
  Average rides/month:    4 rides → 0.13/day
  Daily rides:            2.4M × 0.13 ≈ 300K rides/day

Always: state assumptions, sanity-check with known benchmarks
```

---

## 13. Quick Glossary

| Term | Definition |
|------|-----------|
| MRR | Monthly Recurring Revenue |
| ARR | Annual Recurring Revenue |
| NRR | Net Revenue Retention (expansion - churn) |
| GRR | Gross Revenue Retention (no expansion) |
| LTV | Lifetime Value of a customer |
| CAC | Customer Acquisition Cost |
| ARPU | Average Revenue Per User |
| DAU/MAU | Daily/Monthly Active Users |
| Churn | % customers who cancel in a period |
| K-factor | Virality: (invites sent × conversion rate) |
| PMF | Product-Market Fit |
| JTBD | Jobs to be Done |
| SRM | Sample Ratio Mismatch (A/B test integrity check) |
| MDE | Minimum Detectable Effect (A/B test design) |
| p-value | Probability of result under null hypothesis |
| Cohort | Group of users acquired in same time window |
| NPS | Net Promoter Score (% promoters - % detractors) |
