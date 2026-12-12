# 06 — Trade Life Cycle

> **One-liner:** "A trade isn't done when it's executed — it's done when it settles and both sides' books agree. The lifecycle is: pre-trade → execution → capture → confirmation → clearing → settlement → post-trade servicing."

---

## 1. The whole lifecycle at a glance

```
  ┌──────────┐  ┌──────────┐  ┌────────┐  ┌──────────┐  ┌──────────┐  ┌────────────┐  ┌──────────┐  ┌────────────┐
  │ PRE-TRADE│─►│ ORDER &  │─►│EXECUTION│─►│ CAPTURE &│─►│ CONFIRM- │─►│  CLEARING  │─►│SETTLEMENT│─►│ POST-TRADE │
  │          │  │ ROUTING  │  │        │  │ ENRICH   │  │  ATION   │  │            │  │          │  │ SERVICING  │
  └──────────┘  └──────────┘  └────────┘  └──────────┘  └──────────┘  └────────────┘  └──────────┘  └────────────┘
   research,      OMS→EMS      venue       booking,     affirm/      CCP novation   DVP: secs      recon, corp
   suitability,   →venue       match,      static data  confirm,     netting,       vs cash,       actions, income,
   limits,        FIX msgs     fills,      enrichment,  allocation   margin,        SSI match,     tax, fees, P&L,
   locate, risk                allocs      validation   (CTM etc.)   risk mgmt      fails          reporting
                                                                     (T+0)          (T+1 / T+2)
  ├────────────────────── FRONT OFFICE ──────────────────────┤├─ MIDDLE OFFICE ─┤├──────── BACK OFFICE ────────┤
  ├────────────────────── TRADE DATE (T) ────────────────────┤├────────── SETTLEMENT DATE (T+1/T+2) ────────────┤
```

---

## 2. Stage by stage

### Stage 0 — Pre-trade

| Aspect | Detail |
|---|---|
| What happens | Research/idea, client suitability check, pre-trade risk & credit limits, restricted-list screening, short-sale locate, best-execution setup |
| Actors | PM/trader, risk, compliance |
| Systems | OMS, risk engine, compliance engine |
| Data | Client mandate, limits, instrument static data, prices |
| Failure modes | Limit breach not caught, unsuitable product sold, no locate for short |
| PO-relevant | Hard blocks vs soft warns; override with reason code + audit |

### Stage 1 — Order origination & routing

| Aspect | Detail |
|---|---|
| What happens | Order created in OMS → routed via EMS to venue/dealer; FIX messages (NewOrderSingle, ExecutionReport) |
| Actors | Trader, OMS/EMS, broker |
| Data | Order id, side, qty, limit price, TIF, venue, algo params |
| Failure modes | Order rejected, duplicate order, stale price, FIX session drop, partial fill handling |
| PO-relevant | Idempotency (no double-send), order state machine, reject reason codes |

### Stage 2 — Execution

| Aspect | Detail |
|---|---|
| What happens | Venue/dealer matches; fills returned; block trade may need **allocation** to underlying accounts |
| Actors | Venue, broker, sell-side desk |
| Artefacts | Execution report / fill, avg price, commission, venue MIC |
| Failure modes | Partial fill not allocated, wrong account, price/qty mismatch vs confirmation |
| PO-relevant | Allocation rules (pro-rata, average price), rounding residuals |

### Stage 3 — Trade capture & enrichment

| Aspect | Detail |
|---|---|
| What happens | Trade booked into the firm's system; enriched with ISIN, SSI, LEI, counterparty, settlement date; validated |
| Actors | Middle office, booking platform |
| Data | Full trade economics + static data |
| Failure modes | **Most breaks originate here**: wrong SSI, missing ISIN mapping, wrong settlement date, duplicate booking |
| PO-relevant | Validation rules, golden-source mapping, exception queue design |

> **Interview line:** "I'd say 60–80% of downstream reconciliation pain is born in capture and enrichment — bad static data, wrong standing settlement instructions, duplicate bookings. So the highest-leverage product work is upstream validation, not downstream break-fixing."

### Stage 4 — Confirmation / affirmation

| Aspect | Detail |
|---|---|
| What happens | Both sides agree the trade economics. Institutional: allocation + **affirmation** (e.g. DTCC CTM, or local matching). Retail: confirmation sent to client |
| Actors | Middle office, counterparty, matching utility |
| Timing | Ideally T+0 — this is the critical path after T+1 |
| Failure modes | Unaffirmed at cut-off → increased fail risk, penalty exposure; mismatched fields (price, qty, fees, settlement date) |
| PO-relevant | Cut-off dashboards, "at-risk" queues, auto-affirm rules, ISO 15022/20022 message handling |

**T+1 changed this stage's importance:** with one day between trade and settlement, affirmation must effectively complete on trade date. Manual affirmation is the biggest T+1 risk — and a large product opportunity.

### Stage 5 — Clearing

| Aspect | Detail |
|---|---|
| What happens | Trade submitted to CCP; **novation** replaces counterparties with the CCP; **netting** reduces obligations; **margin** (initial + variation) called; risk managed |
| Actors | Clearing member, CCP, clearing broker |
| Systems | Clearing house platforms (LCH, ICE Clear, DTCC/FICC, CME) |
| Failure modes | Trade not accepted (ineligible, wrong account), margin shortfall, give-up/allocate-to-clear failures |
| PO-relevant | Give-up agreements, allocation to clearing accounts, margin/collateral views |
| Non-cleared | Bilateral margining (UMR), dispute handling, portfolio reconciliation (EMIR) |

### Stage 6 — Settlement

| Aspect | Detail |
|---|---|
| What happens | Instructions sent to CSD/custodian; **SSI matching**; securities and cash move on **DVP** (delivery versus payment) or FOP; positions updated at custodian |
| Actors | Custodian, CSD (DTC, Euroclear, Clearstream), agent |
| Cycle | US equities **T+1** (since May 2024); EU/UK T+2 (T+1 targeted Oct 2027); India T+1 with T+0 optional |
| Failure modes | **Fails**: missing/wrong SSI, insufficient securities, cash shortfall, instruction mismatch, cut-off missed, corporate-action entitlement dispute |
| Penalties | **CSDR** cash penalties for fails (EU); mandatory buy-in regime |
| PO-relevant | Fail prediction, SSI validation, cut-off alerts, buy-in workflow, penalty reporting |

**DVP vs FOP**

```
 DVP  ── securities delivered if and only if cash paid   ← standard, removes principal risk
 FOP  ── securities move with no cash leg                ← transfers, collateral, some corp actions
```

### Stage 7 — Post-trade servicing (where the money and the risk live)

| Function | What it does | Why it matters |
|---|---|---|
| **Reconciliation** | Prove internal book vs custodian/CCP/counterparty/GL | Detects breaks before they become losses (see file 07) |
| **Corporate actions** | Dividends, splits, mergers, rights, tender offers; entitlement calculation, elections, claims | Massive value at risk; date-sensitive |
| **Income & tax** | Coupon/dividend collection, withholding tax, reclaims | Direct P&L impact |
| **Fees & commissions** | Brokerage, custody, management/advisory fees, trailer fees | Billing errors are client-visible and litigious |
| **P&L & valuation** | Mark-to-market, accruals, NAV (funds) | Financial reporting |
| **Regulatory reporting** | MiFID II transaction reporting, EMIR, CAT, CSDR, best execution | Non-reporting = fines |
| **Custody & safekeeping** | Asset servicing, proxy voting, statements | Broadridge's home turf (ICS) |
| **Books & records** | IBOR/ABOR, sub-ledgers, GL postings | Audit and control |

---

## 3. Corporate actions — the mini-lifecycle

```
 ANNOUNCEMENT ──► EX-DATE ──► RECORD DATE ──► PAYMENT / SETTLEMENT DATE
 (terms known)   (buyer no     (holders on     (cash or stock delivered;
                  longer        record get      claims for late trades)
                  entitled)     entitlement)
```

| Type | Example | Break risk |
|---|---|---|
| Mandatory | Cash dividend, stock split | Entitlement qty wrong, wrong rate, tax |
| Voluntary | Rights issue, tender, proxy vote | Election deadline missed, instructions lost |
| Choice | Dividend: cash or stock | Default election applied incorrectly |

**Golden interview nugget:** "Corporate actions are where *date arithmetic* meets *position accuracy*. If your position is wrong on record date, or your ex-date logic is off by a day, you get entitlement claims — and those are expensive and hard to unwind."

---

## 4. Asset-class variations (know the differences)

| Asset class | Distinguishing lifecycle feature |
|---|---|
| **Equities** | Standard T+1/T+2 DVP; proxy voting and dividends; CCP-cleared |
| **Fixed income** | OTC, dealer/RFQ execution; accrued interest in price; repo legs; less standardised confirms |
| **Repo** | Two legs (open + close), collateral substitution, haircuts; intraday/24-7 DLT variants |
| **FX** | No central CSD; CLS settlement (PvP), T+2 spot; **T+1 equities pushes FX to T+0** |
| **Listed derivatives** | Daily variation margin, expiry/exercise/assignment, position transfers |
| **OTC derivatives** | Bilateral confirmations, ISDA, collateral (CSA), EMIR reporting, portfolio reconciliation |
| **Funds** | Order placed → NAV struck → shares issued at NAV; subscription/redemption cut-offs; dilution levies |

**CLS / PvP:** payment-versus-payment removes FX settlement risk — both currency legs settle together or not at all.

---

## 5. The settlement-date arithmetic (be precise, it impresses)

- **T** = trade date. **T+1** = one *business* day later in the relevant market calendar.
- Business days depend on **both** currencies'/markets' holidays. A US/UK trade near a US holiday can settle later than expected.
- **Intended Settlement Date (ISD)** is agreed at trade; the **actual** settlement date may slip → that's a *fail*.

```
 Example: US equity, T+1
 Trade date      Mon 08 Jun 2026
 Settlement      Tue 09 Jun 2026
 If Tue is a US holiday → settles Wed 10 Jun (market calendar rule)

 Example: cross-border, T+1 vs T+2 mismatch
 US leg settles T+1, EUR leg T+2 → FX exposure window of 1 day
 → Sec lending / funding desk must cover the gap
```

**Why T+1 matters commercially:** compresses the window to fix mistakes, increases the value of *automation* (affirmation, SSI, matching), increases fails and funding pressure, and forces FX to compress to T+0 for many flows. That is *exactly* a product opportunity — which is why it's a good thing to raise.

---

## 6. Fails, buy-ins and penalties

```
 Intended settlement date passed, obligation unmet
                    │
                    ▼
              ┌───────────┐
              │   FAIL    │  flagged, aged, escalated
              └─────┬─────┘
        ┌───────────┴────────────┐
        ▼                        ▼
  Resolve manually        Regulatory consequence
  (chase counterparty,    (CSDR cash penalty per day;
   fix SSI, borrow stock)  escalating; buy-in possible)
```

| Metric | Meaning |
|---|---|
| Fail rate | Fails / total instructions |
| Fail age | Days outstanding; drives penalties |
| Buy-in count | Forced close-outs |
| Penalty accrual | CSDR cash penalties payable/receivable |
| Root cause mix | SSI / stock / cash / instruction / counterparty |

---

## 7. Systems map (what sits where)

| Layer | Typical systems | Broadridge relevance |
|---|---|---|
| Order/execution | OMS, EMS, FIX engine | Trading & connectivity (NYFIX, Tbricks, Ullink heritage) |
| Trade capture / booking | Trade processing platforms | GTO multi-asset processing |
| Confirmation | CTM, matching utilities, in-house | Post-trade matching & affirmation |
| Clearing | CCP portals, clearing broker systems | Clearing & settlement processing |
| Settlement | Custodian/CSD connectivity (SWIFT MT5xx/ISO 20022) | Settlement & SSI processing |
| Books & records | IBOR, ABOR, sub-ledgers, GL | Books & records, wealth & asset mgmt platforms |
| Reconciliation | Recon engines, exception managers | Recon & controls |
| Collateral | Collateral mgmt, securities finance | Gloss (securities finance/collateral) |
| Reporting | Reg reporting, client reporting | Reg & investor communications |

---

## 8. Where things break — the PO's diagnostic table

| Symptom | Likely stage | Root cause | Product fix |
|---|---|---|---|
| Trade settles a day late | Settlement | Wrong ISD / holiday calendar | Calendar service + validation |
| Cash break at custodian | Settlement / recon | Wrong SSI / FX rate | SSI golden source + tolerance |
| Duplicate position | Capture | Double booking / re-send | Idempotency keys, dedupe rules |
| Client complains about confirm | Confirmation | Late/unaffirmed trades | At-risk queue + auto-chase |
| Dividend shortfall | Post-trade | Wrong position on record date | Entitlement recon, ex-date validation |
| Fee dispute | Post-trade | Billing rule error | Fee engine + transparent statements |
| Penalty charge | Settlement | Aged fail | Fail prediction + escalation |
| Regulatory query | Reporting | Missing/incomplete fields | Field-level validation at source |

---

## 9. Elevator answers

**"Walk me through the trade lifecycle."**
> "Pre-trade checks, then order routing and execution, then capture and enrichment where static data is attached, then confirmation with the counterparty — which under T+1 must effectively finish on trade date — then clearing where the CCP novates and margins, then settlement on a DVP basis at the CSD or custodian, then the long tail of post-trade servicing: reconciliation, corporate actions, income, tax, fees and regulatory reporting. The two things I always emphasise: value is only real at settlement, and most failures are born upstream in capture and static data."

**"What changed with T+1?"**
> "It compressed the error-correction window from two days to one, so affirmation becomes trade-date work, SSIs must be right first time, and FX funding compresses correspondingly. It shifted the value of automation from 'nice efficiency' to 'the only way to stay compliant', and it increased the cost of every manual touch."

**"What's the difference between clearing and settlement?"**
> "Clearing is the risk and obligation management — novation to a CCP, netting, margining — it happens between execution and settlement. Settlement is the actual exchange of securities for cash. Clearing manages *who owes what*; settlement *delivers it*."

**"Where does Broadridge sit?"**
> "Across post-trade: trade processing, matching and affirmation, settlement, books and records, reconciliation and collateral, plus the investor communications layer — proxy, disclosure, tax — that sits alongside custody and asset servicing."
