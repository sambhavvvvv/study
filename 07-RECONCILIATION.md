# 07 — Reconciliation

> **One-liner:** "Reconciliation is proving that two independently maintained records of the same thing agree — and where they don't, finding out why before it costs money. A *break* is a mismatch; the product problem is reducing manual investigation, not reducing the number of breaks on the report."

---

## 1. Why it exists

Two systems can never be assumed to agree. They have different sources, timings, granularities and owners.

```
   YOUR BOOK                     THEIR BOOK
 ┌──────────────┐             ┌──────────────┐
 │ Trade capture│             │ Custodian    │
 │ IBOR/ABOR    │   ???       │ CCP          │
 │ Sub-ledger   │◄───────────►│ Counterparty │
 │ GL           │             │ Exchange     │
 └──────────────┘             └──────────────┘
        │                            │
        └──────────┬─────────────────┘
                   ▼
          RECONCILIATION
     "Do these two agree? If not, why,
      how much, and who fixes it by when?"
```

**The four questions recon answers:**
1. Do the quantities agree? (positions, trades, cash)
2. Do the valuations agree? (price, FX, accruals)
3. Is the difference explainable? (timing, fees, rounding, mapping)
4. Is it within tolerance — and if not, who owns the fix?

---

## 2. Types of reconciliation

| Type | Compares | Example | Break looks like |
|---|---|---|---|
| **Position / holdings** | Qty held per instrument | Internal book vs custodian statement | 100 shares extra at custodian |
| **Transaction / trade** | Trade-by-trade | Internal blotter vs counterparty/CCP | Trade missing on one side |
| **Cash** | Balances & movements | Nostro statement vs cash ledger | $12,000 unexplained |
| **Nostro / vostro** | Bank account balances | Our record vs bank statement | Timing differences |
| **Stock / depot** | Securities balances | Depot vs internal | Settlement not yet booked |
| **Inter-system** | Two internal systems | OMS vs IBOR vs GL | Mapping/static data gap |
| **P&L / valuation** | Computed vs reported P&L | Front office vs finance | Price source difference |
| **Static data** | Reference data | ISIN/SSI vs golden source | Stale/duplicate mapping |
| **Regulatory** | Report vs underlying | MiFID/EMIR report vs source | Missing/mismatched field |
| **Portfolio (EMIR)** | OTC portfolios between parties | Bilateral portfolio recon | Valuation/dispute difference |
| **Fee / billing** | Charged vs entitled | Advisory fee vs schedule | Over/under charge |

**Interview framing:** "There are really only three questions — *what* are we reconciling (position, cash, trade, data), *against whom* (custodian, CCP, counterparty, internal system, regulator), and *how often* (intraday, EOD, T+1). Every recon design falls out of those three."

---

## 3. The reconciliation process

```
 ┌─────────┐   ┌──────────┐   ┌───────┐   ┌───────┐   ┌───────────┐   ┌─────────┐   ┌────────┐
 │ EXTRACT │──►│ NORMALISE│──►│ MATCH │──►│ SPLIT │──►│ INVESTIGATE│──►│ RESOLVE │──►│ REPORT │
 └─────────┘   └──────────┘   └───────┘   └───────┘   └───────────┘   └─────────┘   └────────┘
  pull both     standardise    apply       matched     root cause        post             KPIs,
  sides         keys, dates,   matching    vs breaks   analysis,         adjustment,      audit,
                sign, FX,      rules &                 assign owner      sign-off         sign-off
                rounding       tolerances              & SLA
```

### Stage detail

| Stage | What good looks like | Failure mode |
|---|---|---|
| **Extract** | Complete, on time, checksummed, idempotent re-run | Partial file loaded silently; late feed |
| **Normalise** | Canonical keys (ISIN+account+date+currency), sign conventions, FX applied consistently | Sign errors, date-format drift, FX inconsistency |
| **Match** | Deterministic first, then tolerance, then fuzzy; every match explainable | Over-aggressive fuzzy matching hiding real breaks |
| **Split** | Matched / unmatched / *probable* match with reason | Everything dumped in one "unmatched" bucket |
| **Investigate** | Root-cause codes, owner, SLA, linked evidence | Endless manual spreadsheet archaeology |
| **Resolve** | Journal/adjustment with maker-checker, or escalate | Silent write-offs |
| **Report** | Break count, value, age, auto-match %, root-cause mix, sign-off | Reporting only counts, not value or age |

> **Interview line:** "The metric that matters isn't break count — it's *manual touches per break* and *break age*. A team with 200 breaks and 95% auto-resolution is healthier than one with 20 breaks and 20 manual investigations."

---

## 4. Matching strategies (be specific — this is where you sound like a practitioner)

| Strategy | How it works | Use when | Risk |
|---|---|---|---|
| **Exact / deterministic** | All key fields equal | Clean, standardised data (same-system recon) | Brittle to formatting drift |
| **Key-based** | Match on a defined key, compare attributes | Trade/position recon | Key choice can hide errors |
| **Tolerance** | Match if the difference is ≤ threshold (cash, qty, price bps) | Rounding, FX, fees | Tolerances too wide hide real loss |
| **Fuzzy / probabilistic** | Similarity scoring, best candidate | Free-text counterparty names, missing IDs | False positives |
| **Rule-based / conditional** | Match if condition set holds (e.g. same ISIN, dates within 1 day) | Timing differences | Rule sprawl; needs governance |
| **One-to-many / allocation** | One aggregate vs many components | Block trades, netted settlements | Ambiguity in which components |
| **Many-to-many / netting** | Aggregate netting sets | CCP/clearing recon | Complexity |
| **Two-sided vs one-sided** | Both sides submit (true recon) vs compare to a statement | Regulatory port rec vs custodian rec | One-sided can't explain *why* |

**Matching order (a good default to describe):**

```
 1. EXACT on full key            → highest confidence, no tolerance
 2. EXACT on key + tolerance     → rounding/FX noise
 3. KEY + timing window (±1 day) → settlement timing
 4. REFERENCE/ALIAS match        → alternate IDs, name aliases
 5. FUZZY (scored) + manual      → escalate anything below threshold
 6. UNMATCHED                    → break, with reason code
```

**Critical design principle:** *never let a match rule silently absorb value.* If you widen a tolerance, you must know the maximum loss it can hide.

---

## 5. Break taxonomy — classify before you fix

```
                          BREAK
        ┌───────────────────┼───────────────────┐
        ▼                   ▼                   ▼
    TIMING              VALUE               DATA/STATIC
 (will self-clear)   (real difference)     (record wrong)
        │                   │                   │
  settlement lag,     fees, FX rate,      wrong ISIN/SSI,
  unbooked trade,     price source,       duplicate, mapping
  T+1 vs T+2          accrual, tax        error, missing LEI
        │                   │                   │
   auto-resolve      journal/adjust       correct at source
   next cycle        + investigate        + reprocess
```

| Break category | Typical root cause | Fix owner |
|---|---|---|
| **Timing** | Unbooked settlement, different cut-offs, holiday mismatch | Ops (auto-clear) |
| **Value / economic** | Fee, commission, FX rate, price, accrual, tax withholding | Ops + Finance |
| **Static / reference** | Wrong ISIN, bad SSI, duplicate security, missing mapping | Data team |
| **Quantity** | Partial fill, allocation error, corp action not applied | Ops + Product |
| **Missing record** | Trade not booked, feed dropped, cancelled not reflected | Ops + Tech |
| **Duplicate** | Double booking, replayed file | Tech (idempotency) |
| **Rounding** | Decimal conventions, FX conversion order | Config/tolerance |

**The 80/20 insight to state in interview:** "Typically the *volume* is dominated by timing and rounding breaks that auto-clear, while the *value* is concentrated in a small number of economic and static-data breaks. So you tune the engine for volume and manage the exception workflow for value — two different product problems."

---

## 6. Worked example (position recon)

**Setup:** internal book vs custodian statement, value date 12 Jun 2026, account ACC-001.

**Left side (internal)**

| ISIN | Instrument | Qty | Price | MV |
|---|---|---|---|---|
| US0378331005 | AAPL | 10,000 | 210.00 | 2,100,000 |
| GB0002634946 | BAE | 5,000 | 1,320.00 GBp | 66,000 |
| XS1234567890 | Corp bond 5% 2030 | 1,000,000 | 98.50 | 985,000 |

**Right side (custodian)**

| ISIN | Instrument | Qty | Price | MV |
|---|---|---|---|---|
| US0378331005 | AAPL | 9,900 | 210.00 | 2,079,000 |
| GB0002634946 | BAE | 5,000 | 1,320.00 GBp | 66,000 |
| XS1234567890 | Corp bond 5% 2030 | 1,000,000 | 98.55 | 985,500 |
| US5949181045 | MSFT | 2,000 | 430.00 | 860,000 |

**Result**

| Break | Type | Value | Likely cause | Action |
|---|---|---|---|---|
| AAPL −100 | Quantity | 21,000 | Partial settlement / unbooked sale | Check settlement status; if sold, book it; else escalate |
| Corp bond price 98.50 vs 98.55 | Valuation | 500 | Different price source/rounding | Tolerance (5bp) → auto-match; else align source |
| MSFT +2,000 | Missing record | 860,000 | Custodian booked a transfer we haven't | Investigate transfer instruction; book or dispute |

**What a good PO takes from this:** the *value* is in the MSFT line, the *volume* in the price tolerance, and the AAPL line needs a settlement-status check — so the product needs (a) tolerance config by asset class, (b) linkage to settlement status, (c) value-weighted prioritisation, not just count.

---

## 7. KPIs and SLAs

| KPI | Definition | Why it matters | Typical target direction |
|---|---|---|---|
| **Auto-match rate** | % items matched without human touch | Core efficiency metric | ↑ (95%+ for clean books) |
| **Break count** | Open breaks at a point in time | Volume; can be gamed | ↓ trend |
| **Break value** | Absolute value of open breaks | Risk exposure | ↓, and value-weighted |
| **Break ageing** | Days outstanding, bucketed (0-1, 2-5, 6-30, 30+) | Risk & SLA | ↓; zero >30d |
| **MTTR / MTBF** | Mean time to resolve; mean time between fails | Operational health | ↓ |
| **Manual touches per break** | Investigations ÷ breaks | True cost driver | ↓ |
| **False positive rate** | Auto-flagged breaks that weren't real | Trust in the engine | ↓ |
| **Recon completion time** | When sign-off happens | Downstream dependency | Before SLA cut-off |
| **Escaped breaks** | Found later (e.g. by client or auditor) | Control failure | → zero |

**Sign-off / controls:** maker-checker on adjustments, immutable audit trail, evidence retention (often 7 years), SOX control mapping, segregation of duties.

> **Interview line:** "I'd instrument four things before touching the matching engine: auto-match rate, value of open breaks, ageing distribution, and manual touches per break. If I can't show the current cost of a break, I can't defend the roadmap."

---

## 8. Designing recon product features (story-ready backlog)

```
 EPIC: Reduce manual break investigation in cash recon

 Slices (vertical):
 1. Break list with value + age, sorted by value-weighted risk
 2. Root-cause code capture (dropdown + free text) on resolution
 3. Tolerance configuration by currency (UI, not code)
 4. Suggested-match panel: top 3 candidate matches with score & reason
 5. Auto-resolve rules for timing breaks (with audit summary)
 6. Supervisor approval for write-offs above threshold
 7. Ageing dashboard + SLA breach alerts
 8. Root-cause Pareto report (which causes cost us most)
```

**Sample story + AC**

```gherkin
Feature: Value-weighted break prioritisation

  Scenario: Breaks sorted by risk exposure
    Given 40 open breaks for value date today
    When the analyst opens the break queue
    Then breaks are sorted by (value × age factor) descending
    And each row shows value, currency, age in days, and root-cause code
    And the queue header shows total open value in base currency

  Scenario Outline: Age factor thresholds
    Given a break aged <days> days
    Then its age factor is <factor>

    Examples:
      | days | factor |
      | 0    | 1.0    |
      | 3    | 1.5    |
      | 6    | 2.5    |
      | 30   | 5.0    |
```

---

## 9. Tools & landscape

| Category | Examples |
|---|---|
| Dedicated recon platforms | SmartStream TLM/Reconciliations, Duco, AutoRek, Gresham, FIS IntelliMatch |
| Post-trade suites with recon | Broadridge post-trade processing, custodians' own recon services |
| Collateral / securities finance | Broadridge Gloss, OSTTRA, CloudMargin |
| Data quality / control | Duco, GoldenSource, Refinitiv/ LSEG data platforms |
| In-house | Excel + macros (the real competitor — and the thing you're replacing) |

**Be careful not to overclaim product specifics in interview.** Say "Broadridge's post-trade and controls stack" and offer to validate the exact module. That reads as accurate, not vague.

---

## 10. Common interview scenarios

**"Breaks are piling up — what do you do?"**
> "First separate the two problems: *are we creating more breaks* (upstream capture/static data) or *are we resolving slower* (workflow, ownership, tooling)? I'd look at the root-cause Pareto and the ageing distribution — a spike in 0–1 day breaks is a data or feed problem, a spike in 30+ is a process and ownership problem. Then I'd fix upstream first, because it's cheaper per break, and instrument the workflow second."

**"How would you reduce manual matching by 50%?"**
> "Three levers, in order of leverage: fix static data at source (kills a whole break class), add tolerance and timing rules for the classes that are genuinely noise, and add a suggested-match workflow so what's left takes seconds not minutes. I'd baseline auto-match rate and manual touches per break first so the 50% is measurable."

**"How do you handle a break that's been open 6 months?"**
> "Escalate by value and root cause. If it's unresolvable, it needs an explicit, approved provision or write-off with a control narrative — the worst outcome is a silent, permanent 'known difference' that nobody owns. I'd make aged items a named-owner report in the weekly ops review."

**"What's the difference between recon and control?"**
> "Recon detects a difference after the fact; a control prevents or catches it in-process (four-eyes approval, validation at capture). Good product design reduces reliance on recon by moving control upstream."

---

## 11. Elevator answers

**"What is reconciliation?"** → "Proving two independent records of the same obligation agree — position, cash, trade or data — and explaining every difference before it becomes a loss."

**"What's a break?"** → "A mismatch between the two records. It's either timing (self-clears), economic (real money), or static data (wrong record). Classifying it determines who fixes it and how fast."

**"Why does recon matter commercially?"** → "It's the control that makes settlement, NAV, P&L and regulatory reporting trustworthy. Unreconciled breaks are unrecognised losses — and unreconciled books fail audits."

**"How does this connect to Broadridge?"** → "Post-trade processing is only credible if the books reconcile. Broadridge sits at the centre of the industry's post-trade flows, so recon and exception management are the difference between a processing utility and a trusted record of truth."
