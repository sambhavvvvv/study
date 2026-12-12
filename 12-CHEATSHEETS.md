# 12 — Cheatsheets (final 24-hour recall)

> Read this last. Everything here is designed to be drawn from memory on a whiteboard or said in 20 seconds.

---

## 1. Whiteboard drill 1 — Trade lifecycle

```
PRE-TRADE → ORDER/ROUTE → EXECUTE → CAPTURE+ENRICH → CONFIRM/AFFIRM → CLEAR → SETTLE → POST-TRADE
  risk,       OMS→EMS       venue     static data,     CTM /          CCP     DVP,      recon, corp
  limits,     FIX           match     ISIN/SSI/LEI     allocation     novate  SSI,      actions,
  suitability                         validation                      net,    fails     income, tax,
                                                                      margin            fees, regs
├──────── FRONT ────────┤├──── MIDDLE ────┤├──────────── BACK OFFICE ────────────┤
├──────────────── TRADE DATE (T) ─────────┤├────── SETTLEMENT DATE (T+1/T+2) ──────┤
```

**Say this:** "Value is only real at settlement, and most breaks are born upstream in capture and static data."

---

## 2. Whiteboard drill 2 — Recon process

```
EXTRACT → NORMALISE → MATCH → SPLIT → INVESTIGATE → RESOLVE → REPORT
  complete   canonical    exact    matched/     root cause    journal/   KPIs,
  & timed    keys, FX,    then     unmatched/   + owner       adjust     audit,
             signs       tolerance probable      + SLA        +4-eyes    sign-off
```

**Break taxonomy:** TIMING (self-clears) · VALUE (real money) · DATA (wrong record).

**Metrics:** auto-match %, open break *value*, ageing, manual touches/break, MTTR, escaped breaks.

**Say this:** "Volume is timing and rounding; value is economic and static data. Tune the engine for volume, manage the workflow for value."

---

## 3. Whiteboard drill 3 — Scrum

```
        PRODUCT BACKLOG (ordered, DEEP)
                 │ planning
                 ▼
   ┌─────────── SPRINT (1–4 wks) ───────────┐
   │  SPRINT BACKLOG → Daily (15m) → INCREMENT│
   └──────┬────────────────────────┬─────────┘
          ▼                        ▼
     Sprint Review            Retrospective
     (inspect increment)      (inspect process)
          └──────► backlog updated ◄──────┘
```

**3 roles:** PO (value/order) · SM (effectiveness/process) · Developers (how/quality)
**5 events:** Sprint · Planning · Daily · Review · Retro
**3 artefacts:** Product Backlog→Product Goal · Sprint Backlog→Sprint Goal · Increment→DoD
**3 pillars:** Transparency · Inspection · Adaptation

---

## 4. Whiteboard drill 4 — Story → AC

```
CARD:      As a <persona> I want <capability> so that <outcome>
CONVERSATION: 3 Amigos, refinement
CONFIRMATION: GIVEN <context> WHEN <action> THEN <observable outcome>
```

**INVEST:** Independent, Negotiable, Valuable, Estimable, Small, Testable
**SPIDR:** Spike, Paths, Interfaces, Data, Rules
**Coverage checklist:** happy · alternative · error · boundary · permission · idempotency · volume · audit

---

## 5. Formulas

| Formula | Use |
|---|---|
| **WSJF = CoD ÷ Job Size**; CoD = value + time criticality + risk/opportunity | Ordering with cost of delay |
| **RICE = (Reach × Impact × Confidence) ÷ Effort** | Triage long lists |
| **Opportunity score = Importance × (1 − Satisfaction)** | Find underserved needs |
| **Velocity range** = min–max of last 3–6 sprints | Forecast, not target |
| **Capacity** = (people × days − leave − ceremonies − BAU) × focus factor (0.7–0.85) | Sprint realism |
| **Auto-match rate** = auto-matched ÷ total items | Recon efficiency |
| **MTTR** = total resolution time ÷ breaks resolved | Recon health |
| **Net flows** = subscriptions − redemptions | AUM growth |
| **NAV** = (assets − liabilities) ÷ shares | Fund pricing |
| **Management fee** = AUM × fee bps | Asset mgmt revenue |

---

## 6. Numbers that matter

### Broadridge (FY25, year to 30 Jun 2025)

```
Revenue $6,889m (+6%)      Recurring $4,508m (+7% cc)     Adj EPS $8.55 (+11%)
Op margin 17.3%            Adj op margin 20.5%            Backlog $430m
ICS $5,113m (rec $2,732m)  GTO rec $1,776m
   ↳ CM $1,115m (+6%)         ↳ Wealth & IM $661m (+12%)
FY26 guide: recurring +5–7% cc, adj EPS +8–12%
FY26–28 targets: organic 5–8%, adj EPS CAGR 9–13%
DLR ~$397bn ADV, ~$7.7tn/month (Nov 2026)
Wealth: 15/15 top NA firms, $15tn+ custodied, UBS since 2018, RBC US 2021
AI: $800bn on AI voting engine, ~25% ops productivity, $100m+/yr by FY29
```

### Market mechanics

| | |
|---|---|
| US equities settlement | **T+1** (since May 2024) |
| EU/UK settlement | T+2, T+1 targeted **Oct 2027** |
| India | T+1 (T+0 optional) |
| FX spot | T+2, CLS for PvP |
| Repo | Often T+0 / intraday |
| Fail penalty regime | **CSDR** cash penalties, buy-in |
| Proxy digitisation | ~91% already digital |

---

## 7. Full acronym list

| A–E | F–M | N–S | T–Z |
|---|---|---|---|
| **ABOR** accounting book of record | **FIX** financial information exchange | **NAV** net asset value | **TCA** transaction cost analysis |
| **AC** acceptance criteria | **FOP** free of payment | **NBBO** national best bid/offer | **TER** total expense ratio |
| **AIFMD** alternative investment fund managers directive | **GWT** given-when-then | **NDF** non-deliverable forward | **TIF** time in force |
| **AML** anti-money laundering | **IBOR** investment book of record | **OMS/EMS** order/execution mgmt system | **UCITS** EU fund regime |
| **ART** agile release train | **ICS** (Broadridge) investor communication solutions | **OTC** over the counter | **UMA** unified managed account |
| **AUM/AUA** assets under mgmt/admin | **ISD** intended settlement date | **PvP** payment versus payment | **UMR** uncleared margin rules |
| **BA** business analyst | **ISIN** international securities ID | **RACI** responsible/accountable/consulted/informed | **VaR** value at risk |
| **BIC** bank identifier code | **KYC** know your customer | **RFQ** request for quote | **WM** wealth management |
| **BPO** business process outsourcing | **LEI** legal entity identifier | **RICE** reach/impact/confidence/effort | **WSJF** weighted shortest job first |
| **BTCS** Broadridge trading & connectivity solutions | **LIBOR/SOFR** interest benchmarks | **SMA** separately managed account | **YTD** year to date |
| **CAT** consolidated audit trail | **MIC** market identifier code | **SOX** Sarbanes-Oxley | |
| **CCP** central counterparty | **MiFID II** markets in financial instruments directive | **SSI** standing settlement instructions | |
| **CDO/CLO** collateralised debt/loan obligation | **MoSCoW** must/should/could/won't | **STP** straight-through processing | |
| **CDS** credit default swap | **MTTR** mean time to resolve | **SFDR** sustainable finance disclosure reg | |
| **CoD** cost of delay | | **SIS** (Broadridge) Kyndryl securities industry services | |
| **CP** commercial paper | | **SRD II** shareholder rights directive | |
| **CSD** central securities depository | | | |
| **CSDR** central securities depositories reg | | | |
| **CTM** (DTCC) central trade manager | | | |
| **DLR/DLX** distributed ledger repo / digital asset platform | | | |
| **DoD/DoR** definition of done / definition of ready | | | |
| **DVP** delivery versus payment | | | |
| **DEEP** detailed/estimated/emergent/prioritised | | | |

---

## 8. The five sentences to have loaded

1. **Story:** "A story is a placeholder for a conversation — card, conversation, confirmation — small enough to build and test in a sprint, with acceptance criteria as the proof."
2. **AC:** "Acceptance criteria define done *right* for one story; the Definition of Done defines *done* for everything."
3. **PO:** "I own the what and the why — value, order and acceptance. The team owns the how."
4. **Lifecycle:** "Value is only real at settlement, and most failures are born upstream in capture and static data."
5. **Recon:** "Recon proves two records agree; the product problem is reducing manual investigation, not reducing the number of breaks on the report."

---

## 9. Phrases that signal seniority

- "Let me separate two things — whether we *create* the problem or *resolve* it slowly."
- "What's the cost of delay here, and what's the shape of the curve?"
- "If I can't write the sprint goal in one sentence, there's a priority conflict I'm hiding."
- "Every tolerance has a maximum hidden loss — so who owns that number?"
- "I'd baseline it first, otherwise I can't prove the improvement."
- "That's a decision for the team; what I need to be clear on is the trade-off."
- "I don't know — I'd validate that with ops before writing the AC."
