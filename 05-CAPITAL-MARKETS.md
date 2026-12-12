# 05 — Capital Markets

> **One-liner:** "Capital markets are where capital is raised and traded — primary markets issue securities, secondary markets let them change hands, and the plumbing between them (clearing, settlement, custody, reconciliation) is where Broadridge lives."

---

## 1. The map

```
                        CAPITAL MARKETS
        ┌──────────────────────┴──────────────────────┐
   PRIMARY MARKET                                SECONDARY MARKET
   (issuance: IPO, bond                          (trading existing
    issue, rights issue)                          securities)
        │                                              │
   Company ──► Underwriter ──► Investors        Investors ◄──► Investors
        │                                              │
        └──────────────► EXCHANGE / VENUE ◄────────────┘
                                │
                     ┌──────────┴──────────┐
                     ▼                     ▼
                  CLEARING              SETTLEMENT
              (CCP: novation,        (CSD/custodian:
               netting, margin)       DVP transfer of
                     │                 securities vs cash)
                     └──────────┬──────────┘
                                ▼
                        CUSTODY / ASSET SERVICING
                     (safe-keeping, corp actions, income,
                      tax, proxy, reporting, reconciliation)
```

**Money market vs capital market**

| | Money market | Capital market |
|---|---|---|
| Tenor | ≤ 1 year | > 1 year |
| Instruments | T-bills, CP, CDs, repo, FX swaps | Equities, bonds, ABS/MBS, convertibles |
| Purpose | Liquidity / funding | Long-term capital formation |
| Risk profile | Low credit/duration risk | Market, credit, duration risk |

---

## 2. Asset classes (know the anatomy of each)

| Asset class | Examples | Key features | Settlement |
|---|---|---|---|
| **Equities** | Ordinary shares, ADRs, ETFs | Ownership, dividends, voting | T+1 (US/India), T+2 (EU/UK) |
| **Fixed income** | Govt bonds, corporates, MBS/ABS, repos | Coupon, maturity, duration, credit spread | T+1/T+2; repo often T+0/T+1 |
| **FX** | Spot, forwards, swaps, NDFs | Currency pairs, no central exchange (OTC) | T+2 spot (CLS) |
| **Commodities** | Futures, options, physical | Deliverable vs cash-settled | Per contract |
| **Derivatives** | Futures, options, swaps, CDS | Leverage, margin, novation to CCP | Variation margin daily |
| **Structured** | CDOs, structured notes, securitisations | Tranches, waterfalls | Complex, bespoke |
| **Funds** | Mutual funds, ETFs, hedge funds | NAV-based, subscriptions/redemptions | Per fund cycle |

**Bond pricing intuition (useful in interviews):** price and yield move inversely; a bond trading at a *discount* has a coupon below market yield; at a *premium*, above. Duration ≈ sensitivity to a 1% yield move.

---

## 3. Participants — who does what

| Participant | Role | Example |
|---|---|---|
| **Buy side** | Manages money, buys securities | Asset managers, pension funds, insurers, hedge funds |
| **Sell side** | Makes markets, executes, sells research | Investment banks, broker-dealers |
| **Exchange / venue** | Matches orders | NYSE, LSE, Nasdaq, Euronext, MTFs, dark pools, ATSs |
| **CCP** | Central counterparty: novates, nets, margins | LCH, ICE Clear, DTCC/FICC, CME |
| **CSD** | Holds and transfers securities | DTCC/DTC, Euroclear, Clearstream |
| **Custodian** | Safekeeps client assets, settles, services | BNY Mellon, State Street, JPM, Citi |
| **Prime broker** | Financing, margin, custody for hedge funds | GS, MS, JPM |
| **Transfer agent** | Maintains issuer's shareholder register | Broadridge (via ICS) |
| **Market data / index** | Prices, benchmarks | Bloomberg, Refinitiv, MSCI, FTSE |
| **Regulator** | Rules & supervision | SEC, FINRA, FCA, ESMA, RBI, SEBI |
| **Trade repository** | Records OTC derivative trades | DTCC GTR, Regis-TR |

> **Interview line:** "The two questions that unlock any capital-markets story are: *whose balance sheet is at risk*, and *who holds the record of truth*? Buy side owns risk; the CSD/custodian owns the asset record; the firm's own book of record is a copy that must be reconciled."

---

## 4. Market structure essentials

| Concept | Meaning | Relevance |
|---|---|---|
| **Lit vs dark** | Displayed vs non-displayed liquidity | Best execution, MiFID II transparency |
| **Order types** | Market, limit, stop, IOC, FOK, iceberg, pegged | Order-management stories |
| **Smart order routing** | Chooses venues for best execution | Reg NMS / MiFID II obligations |
| **Best execution** | Best terms for the client | Needs venue/price evidence stored |
| **NBBO** | National Best Bid & Offer (US) | Reg NMS trade-through rule |
| **RFQ** | Request for quote (common in bonds) | Fixed income is largely quote-driven |
| **TCA** | Transaction cost analysis | Post-trade performance measurement |
| **Short selling / locate** | Selling borrowed securities | Locate & recall workflows |

**Equities vs fixed income market structure** — a great differentiator to mention:

| | Equities | Fixed income |
|---|---|---|
| Execution | Centralised, exchange-based | Mostly OTC, dealer/RFQ-driven |
| Liquidity | Deep, visible | Fragmented, relationship-based |
| Data | Consolidated tape | Fragmented; TRACE/MSRB post-trade |
| Broadridge angle | Post-trade processing, proxy, disclosure | Trade processing, recon, **DLT repo** |

---

## 5. Front / middle / back office

```
 ┌──────────────┬────────────────────┬─────────────────────────────┐
 │ FRONT OFFICE │ MIDDLE OFFICE      │ BACK OFFICE                 │
 ├──────────────┼────────────────────┼─────────────────────────────┤
 │ Research     │ Trade confirmation │ Settlement & clearing       │
 │ Idea gen     │ /affirmation       │ Custody & safekeeping       │
 │ Pricing      │ Risk & limits      │ Corporate actions           │
 │ Execution    │ P&L / valuation    │ Income & tax                │
 │ Position mgmt│ Collateral/margin  │ Reconciliations             │
 │              │ Compliance checks  │ Books & records, reporting  │
 ├──────────────┼────────────────────┼─────────────────────────────┤
 │ Revenue      │ Control            │ Accuracy & completion       │
 │ "Should we   │ "Are we allowed &  │ "Did it actually settle     │
 │  trade?"     │  what's our risk?" │  and does our record agree?"│
 └──────────────┴────────────────────┴─────────────────────────────┘
       OMS/EMS        Risk, limits,        Settlement, custody,
                      IBOR                 recon, fund accounting
```

**Key book-of-record idea:** the *IBOR* (investment book of record) supports decisions and is intraday; the *ABOR* (accounting book of record) supports NAV and financials and is end-of-day, audited. They *will* diverge — which is precisely why reconciliation exists.

---

## 6. Regulations you should be able to name (one line each)

| Reg | Region | What it forces |
|---|---|---|
| **Reg NMS** | US | Best execution across venues, trade-through protection, consolidated tape |
| **MiFID II / MiFIR** | EU/UK | Best execution, transaction reporting (RTS 27/28→ now CTP), suitability, research unbundling |
| **EMIR** | EU | OTC derivative clearing & reporting to trade repositories, margin |
| **Dodd-Frank** | US | Swap clearing/margin, Volcker, reporting (CFTC/SEC) |
| **CSDR** | EU | Settlement discipline: **cash penalties for fails, mandatory buy-ins** |
| **SEC Rule 15c6-1** | US | **T+1 settlement** (since May 2024) |
| **SFDR / TCFD** | EU/global | ESG disclosure, classification (Art. 6/8/9) |
| **Basel III/IV** | Global | Capital & liquidity adequacy |
| **SOX** | US | Financial controls & audit evidence for listed firms |
| **GDPR / DPDP** | EU/India | Personal data handling, retention |
| **CAT / Consolidated Audit Trail** | US | Order lifecycle reporting |
| **Reg BI** | US | Broker-dealer best interest standard |

**PO implication:** every one of these creates *data retention, audit trail, reporting and reconciliation* requirements. That's a large share of Broadridge's product surface — and it's why "regulatory change" is a permanent roadmap driver.

---

## 7. Instrument identifiers & static data (a real PO pain point)

| Identifier | Scope | Note |
|---|---|---|
| **ISIN** | Global security ID | 12 chars; the workhorse |
| **CUSIP** | US/Canada | 9 chars |
| **SEDOL** | UK | 7 chars |
| **Ticker** | Venue-specific | Reused over time — dangerous as a key |
| **FIGI** | Open standard | Bloomberg-originated |
| **LEI** | Legal entities | 20 chars, GLEIF |
| **BIC/SWIFT** | Institutions | 8/11 chars |
| **MIC** | Trading venues | 4 chars |

**Why POs care:** bad static data causes the majority of reconciliation breaks. "Instrument not found", "SSI missing", "currency mismatch", "duplicate ISIN mapping" are *data* problems wearing an *ops* costume.

---

## 8. Typical data flows in a trade (so you can draw it)

```
 ORDER            EXECUTION         CONFIRMATION       CLEARING        SETTLEMENT
 ─────            ─────────         ────────────       ────────        ──────────
 Client → OMS  →  Venue/dealer   →  Trade capture   →  CCP novation →  CSD/custodian
 FIX message      Fill/exec report  Affirm/allocate    Netting          DVP
                    │                  │                 Margin           SSI match
                    ▼                  ▼                 ▼                ▼
                 EMS/ blotter      Middle office      Clearing broker   Custody position
                                                                          │
                                                          ┌───────────────┘
                                                          ▼
                                              BOOKS & RECORDS / IBOR / ABOR
                                                          │
                                                          ▼
                                              RECONCILIATION vs counterparty,
                                              custodian, CCP, GL, sub-ledger
```

---

## 9. How Broadridge fits (the bridge to file 09)

| Market function | Broadridge relevance |
|---|---|
| Trade processing / post-trade | GTO: multi-asset trade processing, matching, settlement, books & records |
| Investor communications | ICS: proxy, regulatory disclosure, fund documents, tax reporting |
| Trading & connectivity | Itiviti-derived: order/quote management, FIX connectivity, test automation |
| Wealth | Front-to-back wealth platform, adviser desktop, custody/books & records |
| Asset management | Order management, distribution & data, fund/portfolio servicing |
| Reconciliation & controls | Post-trade recon, position/cash matching, exception workflows |
| DLT / tokenisation | Distributed-ledger repo platform (intraday repo, 24/7 settlement) |
| Data & analytics | Benchmarking, distribution data, regulatory reporting |

> **Interview line:** "Broadridge is essentially the market's shared utility for the parts of the trade lifecycle nobody wants to build twice — communications, post-trade processing and reconciliation. That's a network business: value rises with the number of participants, and regulatory change is a permanent tailwind."

---

## 10. Rapid-fire definitions

| Term | Definition |
|---|---|
| **Long / short** | Own it (profit when price rises) / borrowed and sold (profit when it falls) |
| **Bid / ask spread** | Difference between buy and sell prices; the cost of immediacy |
| **Liquidity** | Ability to trade size without moving price |
| **Slippage** | Difference between expected and executed price |
| **Mark-to-market** | Revaluing positions at current market prices |
| **Counterparty risk** | Risk the other side fails to pay/deliver |
| **Novation** | Replacing the original counterparties with a CCP |
| **Netting** | Offsetting obligations to reduce gross flows |
| **Repo** | Sell securities now, buy back later (secured short-term funding) |
| **Haircut** | Collateral discount applied by a lender/CCP |
| **Corporate action** | Event affecting a security: dividend, split, merger, rights issue |
| **Ex-date / record date** | When entitlement is determined; drives entitlements & claims |
| **Proxy** | Voting on behalf of a shareholder — core Broadridge business |
| **Nostro / vostro** | "Our money at your bank" / "your money at our bank" |
| **Fail** | Settlement obligation not met on intended date |
| **Short squeeze** | Forced buying by short sellers, driving prices up |
| **Prime brokerage** | Bundled financing, custody, securities lending for hedge funds |
