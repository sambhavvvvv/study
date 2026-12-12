# 10 — Wealth Management & Asset Management

> **One-liner:** "Asset management manufactures investment products for institutions; wealth management distributes advice and products to individuals. Broadridge serves both — the wealth platform and books of record on one side, order management and fund servicing on the other — and they're converging as retail and institutional blur."

---

## 1. The two, side by side

| | **Asset Management** | **Wealth Management** |
|---|---|---|
| **Client** | Institutions: pensions, insurers, sovereigns, funds, family offices | Individuals / households, via advisers or self-directed |
| **Product** | Funds, mandates, ETFs, alternatives | Advice, portfolios, planning, products |
| **Core activity** | Portfolio construction, trading, research | Client acquisition, advice, suitability, servicing |
| **Revenue** | Management fee (% of AUM), performance fee | Advisory fee (% of AUM), transaction/commission, subscription, platform fee |
| **Key metric** | AUM, net flows, investment performance, fee rate (bps) | AUA/AUM, net new assets, adviser productivity, client retention |
| **Regulatory focus** | MiFID II, UCITS/AIFMD, EMIR, SFDR/ESG, fund reporting | Suitability (Reg BI / MiFID II), fiduciary, KYC/AML, disclosure, complaints |
| **Systems** | OMS/EMS, PMS, IBOR, fund accounting, risk, distribution | CRM/adviser desktop, planning, portfolio management, books & records, custody |
| **Horizon** | Long-hold, benchmark-relative | Continuous client servicing, transactions |
| **Broadridge angle** | Order mgmt, fund/portfolio servicing, distribution data, proxy for funds | Wealth Platform, books & records, Wealth in Focus, Sentry, SIS |

**The convergence story (lead with this if you get the chance):** retail investors now buy ETFs and private credit; institutions care about personalisation and reporting; "wealth" and "asset management" share the same underlying securities, the same custody chain and often the same platform. Broadridge's growth thesis depends on serving that continuum.

---

## 2. The value chain

```
  ASSET MANAGEMENT                                WEALTH MANAGEMENT
  ────────────────                                ─────────────────
  Research / idea                                                        Client
       │                                                                  ▲
       ▼                                                                  │
  Portfolio construction  ◄──────── model portfolios / SMAs ──────  Advice & planning
       │                                              ▲                 │
       ▼                                              │                 ▼
  Order management (OMS)                       Rebalancing ◄────  Suitability check
       │                                              ▲                 │
       ▼                                              │                 ▼
  Execution (EMS)  ────────── trades ──────────► Order routing ──►  Best execution
       │                                              │                 │
       ▼                                              ▼                 ▼
  ┌──────────────────── SHARED POST-TRADE & SERVICING ────────────────────┐
  │  allocation · confirmation · clearing · settlement · custody          │
  │  corporate actions · income · tax · recon · reporting · proxy         │
  └───────────────────────────────────────────────────────────────────────┘
       │                                              │
       ▼                                              ▼
  Fund accounting / NAV                        Client reporting, statements,
  Performance & attribution                    tax packs, billing
  Distribution & data                          Regulatory reporting
```

---

## 3. Wealth management — what a PO must know

### Client segments

| Segment | Description | Typical model |
|---|---|---|
| **Mass market** | Small balances | Digital/self-directed, robo |
| **Mass affluent** | ~$100k–$1m | Hybrid adviser + digital |
| **HNW** | ~$1m–$30m | Dedicated adviser, discretionary/advisory |
| **UHNW / family office** | $30m+ | Multi-family office, bespoke, alternatives-heavy |
| **Institutional-adjacent** | Endowments, small institutions | Advisory, OCIO |

### Service models

| Model | Who decides | Fee |
|---|---|---|
| **Execution-only / self-directed** | Client | Transaction/commission, platform fee |
| **Advisory (non-discretionary)** | Client approves each trade; adviser recommends | Advisory fee on AUM |
| **Discretionary / managed** | Manager decides within mandate | Management fee on AUM |
| **Robo / digital advice** | Algorithm within risk profile | Low % fee |
| **Hybrid** | Human + digital | Blended |

### The adviser workflow (where the stories live)

```
 PROSPECT ──► ONBOARD (KYC/AML, suitability, risk profile, agreements)
    │
    ▼
 PLAN (goals, cash-flow, tax)  ──►  PROPOSE (model portfolio / proposal)
    │
    ▼
 EXECUTE (order, suitability check, best ex)  ──►  CONFIRM & SETTLE
    │
    ▼
 SERVICE (reporting, reviews, rebalancing, corporate actions, income, billing)
    │
    ▼
 AT-RISK / RETENTION (alerts, next-best-action, reviews due)
```

### Functional domains (the standard wealth product map)

| Domain | Key features | Common failure |
|---|---|---|
| **Client onboarding & KYC** | Digital onboarding, document capture, screening, risk profiling | Rework, abandoned applications |
| **Suitability & advice** | Risk profile, product risk rating, appropriateness, suitability evidence | Unsuitable sale → regulatory breach |
| **Portfolio management** | Model portfolios, drift monitoring, rebalancing, tax-aware trading | Drift unnoticed; tax inefficiency |
| **Order management & trading** | Order entry, allocation, best execution, block trading | Failed orders, allocation errors |
| **Books & records** | Positions, cost basis, transactions, tax lots | Recon breaks, wrong cost basis |
| **Custody & settlement** | Custodian connectivity, DVP, corporate actions | Settlement fails, entitlement errors |
| **Reporting & statements** | Client reporting, performance, tax packs, regulatory | Late/inaccurate statements |
| **Billing & compensation** | Fee calculation, adviser comp, revenue sharing | Fee disputes (highly visible) |
| **Digital engagement** | Portal/app, notifications, omnichannel comms | Low adoption |
| **Alternatives / private credit** | Subscription docs, capital calls, valuations, illiquidity | Manual processing, valuation lag |

**Broadridge specifics to mention:** *Wealth Platform* (modular front-to-back), *Wealth in Focus* (omnichannel investor engagement, 6m+ accounts), *Sentry* (private credit/alternatives — growing with private-credit demand), books-and-records platforms (RPM, Dataphile, BPSC, SIS), and **200+ vendor integrations**.

### Private credit / alternatives — the hot topic

Why it matters: retail and wealth clients are allocating to private credit and other illiquid alternatives; the operational model is document-heavy (subscription agreements, capital calls, K-1s, valuations, side letters) and historically manual. **This is one of the best "I have an opinion" topics for a wealth PO interview.**

> "The alternatives problem in wealth isn't allocation, it's the *operational tail*: subscription documents, capital calls, periodic valuations and illiquidity reporting don't fit a T+1, continuous-pricing world. So the product opportunity is standardising the document and cash-flow lifecycle — which is exactly what Sentry-type platforms are for."

---

## 4. Asset management — what a PO must know

### The investment process

```
 RESEARCH ──► PORTFOLIO CONSTRUCTION ──► TRADING ──► SETTLEMENT ──► SERVICING ──► REPORTING
 (ideas,      (weights, risk,          (OMS/EMS,    (custody,      (NAV, perf,    (client,
  models)      constraints, ESG)        algos,       recon)         attribution)   regulatory)
                                        TCA)
```

### Book-of-record distinctions (this is a favourite interview probe)

| | **IBOR** (Investment Book of Record) | **ABOR** (Accounting Book of Record) |
|---|---|---|
| Purpose | Decisions, positions, risk, intraday | Financials, NAV, audit |
| Timing | Intraday, near-real-time | End-of-day, official |
| Content | Positions, exposures, P&L (front-office view) | Trade date + settlement date accounting, accruals, GAAP/IFRS |
| Users | PMs, traders, risk | Finance, fund accounting, auditors |
| Tolerance for error | Low, but self-correcting | Zero — it's the audited number |

**Why they diverge:** different valuation sources, accrual vs cash, trade-date vs settlement-date accounting, corporate action treatment, FX rates. **Reconciliation between IBOR and ABOR is a permanent product problem** — and a great thing to mention.

### Fund mechanics

| Concept | Meaning |
|---|---|
| **NAV** | (Assets − Liabilities) ÷ shares outstanding; struck at a cut-off |
| **Subscription / redemption** | Investor buys/redeems at NAV (with cut-off and settlement lag) |
| **Swing pricing / dilution levy** | Protects existing holders from transaction costs of flows |
| **Equalisation** | Fair allocation of performance fees across investors entering at different times |
| **Total expense ratio (TER)** | Fund cost as % of assets |
| **Tracking difference vs error** | ETF performance vs index |
| **Fund accounting** | Daily/monthly NAV, accruals, income, expenses |
| **Distribution vs accumulation** | Income paid out vs reinvested |

### Asset manager revenue & economics

```
 Management fee = AUM × fee rate (bps)
 Net revenue    ≈ AUM × fee rate − fee compression − rebates
 Growth         = market movement + net flows + fee rate change
```

Fee compression is the structural pressure — which is why **scale, data, distribution insight and operational efficiency** are the products that matter. That's precisely Broadridge's pitch to asset managers (distribution data, fund servicing, order management).

---

## 5. Regulatory themes across both

| Theme | Wealth | Asset management |
|---|---|---|
| **Suitability / best interest** | Reg BI (US), MiFID II suitability, appropriateness | Product governance (target market) |
| **Cost & charges disclosure** | Ex-ante/ex-post costs, inducements banned (MiFID II) | Fund TER, research unbundling |
| **ESG** | SFDR classification, sustainability preferences | SFDR Art. 6/8/9, TCFD, taxonomy |
| **Data privacy** | GDPR, DPDP, client consent | Investor data, marketing consent |
| **Operational resilience** | Outsourcing rules (e.g. EBA/UK), DORA | Same |
| **Market abuse** | Personal account dealing, insider lists | Restricted lists, wall-crossing |
| **Tax reporting** | 1099 / CRS / FATCA, cost basis | Fund tax, withholding |

**PO translation:** "Almost every wealth regulation turns into a *data capture + evidence + disclosure* problem. So my AC always includes: what we capture, where it's stored, how it's evidenced, and how long we keep it."

---

## 6. Tech landscape (name-drop accurately)

| Layer | Vendors |
|---|---|
| **Wealth front-to-back** | **Broadridge Wealth Platform**, Temenos, Avaloq, SEI, Envestnet, FNZ, InvestCloud, Objectway |
| **Wealth books & records** | Broadridge (RPM, Dataphile, BPSC, SIS), FNZ, Pershing (BNY), LPL |
| **Portfolio mgmt / planning** | Addepar, Orion, Morningstar, Envestnet, Practifi |
| **Asset mgmt OMS/PMS** | BlackRock Aladdin, Charles River (State Street), Bloomberg AIM, SimCorp, Eze, Enfusion |
| **Fund accounting / admin** | State Street, BNY, Citi, Northern Trust, SS&C, Broadridge |
| **Distribution data** | Broadridge (Global Demand Model), ISS, mFriday, Dakota |
| **Alternatives ops** | Broadridge **Sentry**, iCapital, Allfunds, Satuit |
| **Custody** | BNY, State Street, JPM, Citi, Northern Trust, Pershing |

---

## 7. Worked product scenarios (practise these)

### Scenario A — Rebalancing engine

**Request:** "Advisers want model portfolios rebalanced automatically."

**PO decomposition**
```
Problem: drift from target weights creates unintended risk and breaches mandates.
Value:  mandate compliance + adviser time saved + better risk outcomes.

Slices:
 1. Drift report: show current vs target weights, drift %, breach flags   (read-only, evidencable)
 2. Manual rebalance proposal: generate trades to close drift, adviser approves
 3. Pre-trade checks: cash sufficiency, min trade size, tax-lot awareness, suitability
 4. Scheduled auto-rebalance for discretionary mandates only, with audit
 5. Tax-aware rebalancing: prefer lots with losses; avoid wash sales
```

**Sample AC**
```gherkin
Scenario: Drift breach detection
  Given a model portfolio with target 60% equity / 40% fixed income
  And a tolerance band of ±3 percentage points
  When overnight prices update the portfolio
  Then the portfolio is flagged IN_BREACH if any sleeve drifts beyond the band
  And the drift report shows target weight, actual weight, drift and breach status
```

### Scenario B — Fee billing accuracy

**Request:** "Clients are disputing advisory fees."

**PO decomposition**
```
Root cause hypotheses: wrong AUM basis (daily vs month-end), householding
not applied, proration on joins/leaves, double-charging on transferred accounts,
missing fee schedule tier breakpoints.

Slices:
 1. Fee calculation transparency: show inputs (AUM basis, rate schedule, days) per account
 2. Household aggregation with explicit inclusion rules
 3. Proration for mid-period account events
 4. Pre-billing exception report: accounts with unusual delta vs prior period
 5. Fee reversal/adjustment workflow with approval
```

**Golden AC (the one that wins the interview):**
> "Every billed fee must be explainable line-by-line from AUM basis × rate schedule × days, and any variance above 10% vs prior period must be reviewed before billing runs."

---

## 8. Wealth vs asset management — the one-table answer

If asked "what's the difference?", give this in 45 seconds:

> "Asset management is *manufacturing*: build portfolios, trade them, price them, report performance — the client is an institution and the unit of work is a mandate or a fund. Wealth management is *distribution and advice*: onboard a person, understand their goals and risk, recommend and execute, then service them for decades — the unit of work is a household. The overlap is the plumbing: both settle through custodians, both need books and records, corporate actions, reconciliation and reporting. Broadridge's advantage is that it owns the plumbing for both, so as retail and institutional converge — ETFs, private credit in wealth accounts — it's positioned on both sides of the same trade."

---

## 9. Rapid-fire

| Term | Meaning |
|---|---|
| AUM / AUA | Assets under management (discretionary) / under administration (serviced) |
| Net new assets / net flows | New money minus withdrawals; the growth engine |
| SMA / UMA | Separately managed account / unified managed account |
| Model portfolio | Standardised target allocation advisers apply to many clients |
| Drift / tolerance band | Deviation from target weights / allowed range |
| Rebalancing | Trading back to target weights |
| Wash sale | Selling at a loss and rebuying within 30 days (US tax rule) |
| Cost basis / tax lot | Purchase cost / individual parcel for tax |
| Householding | Aggregating accounts for fees/tiers/reporting |
| Suitability | Whether a recommendation fits the client's profile |
| Discretionary mandate | Manager trades without prior client approval |
| Capital call | Drawdown of committed private-fund capital |
| Side letter | Bespoke investor terms in a private fund |
| Swing pricing | NAV adjustment to protect holders from flow costs |
| Equalisation | Fair performance-fee allocation across entry dates |
| OCIO | Outsourced CIO — delegated institutional portfolio management |
