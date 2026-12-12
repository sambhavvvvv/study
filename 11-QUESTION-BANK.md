# 11 — Question Bank (with model answers)

> **How to drill:** cover the answer, say yours out loud, then compare. Aim for *structure first, detail second*. If you can give the first line of each answer from memory, you pass.
>
> Model answers are compressed — in the room, say the **bolded** structure, then one example.

---

# A. Opening & motivation

**A1. Tell me about yourself.**
> Present → proof → why here.
> "I'm a Product Owner with **[X]** years in **[post-trade ops / wealth / regulatory reporting]**. I currently own **[scope]** for **[team/squad]**, and the work I'm proudest of is **[one concrete outcome with a number]**. Before that I was **[BA/ops]** which is where I learned the domain from the inside — I've sat on the side that has to fix the breaks at 7am. I'm here because Broadridge's problems are structural: a good decision about reconciliation or settlement changes how an entire market operates, and I want my decisions to have that kind of leverage."

**A2. Why Broadridge?**
> Three reasons: **leverage** (market-wide impact per decision), **domain depth** (post-trade is where correctness actually matters), **timing** (stable utility core + genuinely open frontier in wealth, tokenisation, AI). Then one specific: "I was struck that DLR is settling nearly $400bn a day in tokenised repo — that's not a pilot, that's infrastructure."

**A3. Why are you leaving / why now?**
> Forward-looking, never bitter. "I've taken **[thing]** as far as it goes in the current structure; the next step needs a bigger domain and harder correctness constraints. Post-trade at scale is the natural next step."

**A4. What do you know about Broadridge?**
> Two segments, revenue quality, growth vectors, one risk. (See `09-BROADRIDGE.md` §2/§4.) End with: "The thing I find most interesting is that roughly two-thirds of revenue is recurring and much of it is position-based — so growth arrives with the market, and the product question is retention and regulatory relevance, not just new features."

**A5. Why should we hire you over someone with more domain experience?**
> "Two things I'd bring on day one: a method for turning ambiguous operational pain into testable slices, and the habit of quantifying — break counts, auto-match rate, cycle time. Domain I'll close in weeks because I've done it before in **[adjacent domain]**. Method and judgement are slower to teach."

---

# B. User stories

**B1. What is a user story?**
> Short, conversation-provoking statement of need: **who, what, why** — small enough to build and test in a sprint, confirmed by acceptance criteria. Three Cs: **Card, Conversation, Confirmation**. It's a placeholder for a conversation, not a spec.

**B2. What makes a good user story?**
> **INVEST** — Independent, Negotiable, Valuable, Estimable, Small, Testable. Plus a real persona and an outcome in the *so that*.

**B3. Write me a user story.**
> Use the formula, then immediately add AC. Example: "As a reconciliation analyst, I want breaks sorted by value × age so that I work the highest-risk items first — not just the oldest." Then 2 GWT scenarios. **Always add AC unprompted** — it's the differentiator.

**B4. How do you split a large story?**
> **SPIDR** — is it Paths, Data, Interfaces, Rules (or a Spike) making it big? Then take the thinnest vertical slice with demonstrable value. Example: recon — view breaks → filter → assign → resolve → audit, each independently demoable.

**B5. What's the difference between an epic, feature and story?**
> Epic = outcome over weeks/months spanning sprints; feature = a capability inside an epic; story = demoable slice inside a sprint. Test: can we demo it Friday?

**B6. Do you write technical stories?**
> "Rarely as 'technical stories' — I prefer an outcome story with the technical work as tasks inside it. The exception is a genuine enabler (platform upgrade for compliance) where there's no user, and then I link it explicitly to the story it unblocks so it doesn't float free of value."

**B7. How do you write stories for regulatory requirements?**
> Structure as **obligation → control → evidence**. AC references the rule, the reason code, the retention period and the export. (See `02-ACCEPTANCE-CRITERIA-GWT.md` §7.)

**B8. What's a spike? When do you use one?**
> A timeboxed investigation whose output is a *decision*, not working software. Use when uncertainty is high enough that estimating is guessing: "2 days to benchmark fuzzy-match accuracy on 10k historical breaks."

**B9. How do you handle non-functional requirements in stories?**
> Make them measurable and attach them to the story that creates the risk: "p95 < 3s at 50k breaks", "99.9% uptime", "all writes audited with before/after". Never "should be fast".

**B10. Who writes the stories?**
> I'm accountable; they're co-created. I bring the problem and value framing; the team shapes the solution; QA sharpens the AC. Accountability isn't authorship.

**B11. What if the team says a story is too big mid-sprint?**
> Re-slice, don't squeeze. Take the part that still serves the sprint goal, move the rest to backlog with the learning captured. If the goal itself is at risk, I re-plan with the team and tell stakeholders immediately.

**B12. Give an example of a badly written story you fixed.**
> Pattern: it was a solution ("add a dropdown"), not a problem. Rewrote as "analysts need to record why a break happened so we can find the top causes", AC'd with root-cause code capture + Pareto report. Result: we could finally prioritise the *causes* instead of the symptoms.

---

# C. Acceptance criteria & Given-When-Then

**C1. What are acceptance criteria?**
> The testable conditions a story must satisfy to be accepted. They define **"done right"** — as opposed to the Definition of Done which defines **"done"**.

**C2. Write AC for [some feature].**
> Pick the format deliberately: GWT for conditional behaviour, checklist for field lists/permissions/NFRs. Then cover **happy path, alternative, error, boundary, permission, audit**.

**C3. What is Given-When-Then?**
> A scenario structure: **Given** context/preconditions, **When** the single action, **Then** the observable outcome. One behaviour per scenario. Declarative, not imperative.

**C4. How many AC per story?**
> As few as needed to remove ambiguity — usually 2–6 scenarios. If it's 15, the story is too big.

**C5. AC vs Definition of Done?**
> AC is per-story business behaviour; DoD is a standing quality bar (reviewed, tested, deployed, documented) applied to every story. A story can meet AC and fail DoD.

**C6. AC vs test cases?**
> AC = the acceptance conditions; test cases = exhaustive execution steps including permutations, test data and negatives. QA derives test cases from AC.

**C7. What makes acceptance criteria bad?**
> Untestable words ("fast", "user-friendly", "correctly"), implementation detail ("call the API"), compound assertions (five ANDs), and missing negative paths.

**C8. Who writes AC?**
> PO accountable, co-created in the **3 Amigos** (PO + dev + QA). That's the cheapest defect prevention available.

**C9. Can AC change mid-sprint?**
> Only through me, and only if the sprint goal survives. If the change alters the goal, we re-plan rather than smuggle it in.

**C10. What are the 3 Amigos?**
> PO (intent, rules), developer (feasibility, design), QA (testability, edge cases). 15–30 min per story, live, before or during refinement.

**C11. Do you automate AC?**
> Where regression risk justifies it — settlement-date logic, suitability rules, fee calculations: yes. One-off layout: no. GWT written in an automatable style costs nothing extra.

**C12. Write a scenario with boundary values.**
> Cut-off logic. Show a `Scenario Outline` with **Examples** covering 15:59 / 16:00 / 16:01 — inclusive boundary, one minute past. (See `02-ACCEPTANCE-CRITERIA-GWT.md` §5.)

**C13. How do you handle AC for something non-deterministic (e.g. an AI suggestion)?**
> Define the *contract*, not the output: "suggestions include a confidence score and at least one reason code", "precision ≥ 85% on the golden set", "analyst can reject with a reason and the rejection is logged for tuning", "no action is taken without human confirmation."

---

# D. Agile & Scrum

**D1. What is Scrum?**
> Lightweight framework for delivering value in fixed cycles under uncertainty. **3 roles, 5 events, 3 artefacts**, and an empirical loop of transparency–inspection–adaptation.

**D2. Scrum vs Agile?**
> Agile is the values/philosophy; Scrum is one concrete framework implementing it. You can be agile without Scrum.

**D3. Name the roles and what each owns.**
> PO → value & backlog order. Scrum Master → effectiveness & process. Developers → sprint backlog, technical decisions, quality.

**D4. Name the five events and timeboxes.**
> Sprint, Sprint Planning (≤8h for a one-month sprint → ~4h for 2 weeks), Daily Scrum (15m), Sprint Review (≤4h → ~2h), Retrospective (≤3h → ~1.5h). Rule of thumb: halve the standard timebox for a 2-week sprint.

**D5. What's the purpose of the Daily Scrum?**
> Inspect progress toward the sprint goal and adapt the plan. Not a status report to the PO or manager.

**D6. What happens in a Sprint Review?**
> Inspect the increment against the goal with stakeholders, gather feedback, adapt the backlog. It's a working session, not a demo theatre.

**D7. Why fixed-length sprints?**
> Rhythm creates predictability, bounds risk, forces slicing, and makes feedback regular.

**D8. What is velocity and how do you use it?**
> Points completed per sprint, trailing 3–6 sprints. Used as a **forecast range**, never a target, never compared across teams.

**D9. How do you forecast a delivery date?**
> Velocity range × remaining backlog, adjusted for capacity (leave, support, ceremonies), re-forecast at each review, expressed with confidence: "80% confident by mid-March, assuming no scope change and the SSI dependency lands."

**D10. Scrum vs Kanban?**
> Scrum: fixed cadence, sprint goal, backlog pulled in batches. Kanban: continuous flow, WIP limits, cycle time. Scrum for discovery/feature work; Kanban for unpredictable operational queues. Hybrid is common.

**D11. What is SAFe / PI planning?**
> Scaling framework: portfolio → ART → team; quarterly PI planning produces a programme board, dependencies, risks and PI objectives. As a PO I bring prioritised features and negotiate dependencies.

**D12. How do you measure whether the team is healthy?**
> Cycle time trend, sprint goal success rate, escaped defects, change failure rate, and whether the retro produces changes that stick. Not velocity.

**D13. What's the difference between output and outcome?**
> Output = features shipped. Outcome = behaviour or result changed (breaks auto-resolved, adviser time saved). I write sprint goals as outcomes so we can tell the difference.

**D14. Team keeps missing sprint commitments. What do you do?**
> Diagnose before prescribing: Are stories too big? Is unplanned support work eating capacity? Is the DoR too loose? Is the goal actually one goal? Then fix the constraint — usually slicing and protecting capacity, not "working harder."

**D15. How do you handle a mid-sprint emergency (production incident)?**
> Protect the sprint goal explicitly: swap out the lowest-value item, record it, and keep the goal if possible. Emergency work is legitimate; silently absorbing it is what destroys forecasts.

---

# E. PO role, planning & refinement

**E1. What does a Product Owner do?**
> Accountable for maximising value: owns the **what** and **why**, orders the backlog, defines acceptance, and makes the trade-off decisions. Not the **how**, not estimation, not project management.

**E2. What's your role in sprint planning?**
> Bring an ordered backlog, a proposed sprint goal and explicit trade-off options. Team forecasts and plans the how. My job is making the *why* unmistakable and the cut lines visible.

**E3. What's your role in refinement?**
> Turn the top of the backlog into Ready items — right-sized, testable, AC agreed in the 3 Amigos — and prune stale items. Success test: the team can pull the top item Monday without asking me a blocking question.

**E4. Walk me through your refinement agenda.**
> 5m re-order top 10 → 10m walk story intent → 10m 3 Amigos draft AC → 10m split/estimate → repeat → 5m actions. Weekly, ~1h, 5–10% of capacity.

**E5. What is a good sprint goal?**
> One sentence, outcome-shaped: "Analysts can triage a day's cash breaks without leaving the dashboard." If I can't write one sentence, either the backlog is incoherent or I'm hiding a priority conflict.

**E6. How do you estimate?**
> I don't — the team does. Planning poker for relative size, discussion of outliers, re-vote once. I use the result to forecast, not to judge.

**E7. How do you manage a backlog of 400 items?**
> DEEP: detailed at the top, estimated near the top, emergent, prioritised. Ruthless pruning monthly — anything with no owner and 90 days of age gets killed or promoted. The bottom of the backlog is a *parking lot*, not a promise.

**E8. How do you say no to a stakeholder?**
> "Not now, because X — and here's what would change that." Always with the visible trade-off: "I can add it; something comes out. Which do you want?"

**E9. Stakeholder wants to add scope mid-sprint.**
> Two options, not one answer: swap something out, or schedule it next sprint with a date. Never "the team will try."

**E10. How do you handle competing priorities from two senior stakeholders?**
> Make the trade-off explicit and hand them the decision with options and consequences. If they still conflict, escalate *with* options — that's not going around them, it's giving them a decision they can actually make.

**E11. How do you know you're doing a good job as a PO?**
> Outcome metrics move (auto-match rate, cycle time, adoption), the team rarely blocks on me, stakeholders accept my ordering without re-litigating it, and my "not now" list is defensible and written down.

**E12. What's the difference between a PO and a proxy PO?**
> A proxy PO relays decisions and lacks authority — the backlog stalls because every question escalates. I've seen it cause more damage than a vacant PO, because the team thinks it has a decision-maker.

**E13. How do you work with a Scrum Master?**
> Clean split: I own value and order, they own process and impediments. I don't chair ceremonies or chase status; they don't order the backlog. When we overlap, we agree who owns the outcome in advance.

**E14. What's in your Definition of Ready?**
> Persona + value, AC agreed with 3 Amigos, fits one sprint, dependencies identified, testable, data/access available, estimated by the team. Kept light — it's a conversation aid, not a gate to punish the team.

**E15. How do you onboard yourself to a new domain in 30 days?**
> Week 1: shadow the users doing the actual work (not the demo), read the incident log and top 20 support tickets. Week 2: map the process end to end, find where the data breaks. Week 3–4: publish a domain map + a "first 10 things I'd fix" list and validate it with ops and engineering. The fastest route to credibility is being right about their pain before proposing anything.

---

# F. Capital markets

**F1. What are capital markets?**
> Where capital is raised and traded: **primary** market issues securities (IPO, bond issue), **secondary** market lets them change hands. The plumbing — clearing, settlement, custody, recon — is where most operational work lives.

**F2. Money market vs capital market?**
> Tenor: ≤1 year vs >1 year. Money market = liquidity/funding (T-bills, CP, repo); capital market = long-term capital (equities, bonds, ABS).

**F3. Name the asset classes.**
> Equities, fixed income, FX, commodities, derivatives, structured products, funds. For each: what it is, how it settles, what's distinctive.

**F4. Buy side vs sell side?**
> Buy side manages money (asset managers, pensions, hedge funds). Sell side makes markets and executes (banks, broker-dealers). Different P&L, different controls, different systems.

**F5. Who are the key market participants?**
> Buy side, sell side, exchanges/venues, **CCP**, **CSD**, custodians, prime brokers, transfer agents, market data, regulators, trade repositories. (See `05-CAPITAL-MARKETS.md` §3.)

**F6. What's the difference between an exchange and a CSD?**
> Exchange matches trades. CSD holds and transfers the securities and effects settlement (DTC, Euroclear, Clearstream). Different risk, different rules.

**F7. What does a custodian do?**
> Safekeeps client assets, settles on their behalf, processes corporate actions and income, provides reporting and often securities lending. The custodian's statement is the usual external side of a recon.

**F8. What's a CCP and why does it exist?**
> Central counterparty: novates itself into both sides of a trade, nets obligations, collects margin. It exists to remove bilateral counterparty risk — if one side defaults, the CCP stands in.

**F9. Front / middle / back office?**
> Front: research, pricing, execution, positions — revenue. Middle: confirmation, risk, limits, P&L, compliance — control. Back: settlement, custody, corporate actions, recon, books — accuracy and completion.

**F10. What's the difference between IBOR and ABOR?**
> IBOR = investment book of record, intraday, decisions and risk. ABOR = accounting book of record, end-of-day, audited NAV and financials. They diverge by design — different valuation sources, accrual vs cash, trade-date vs settlement-date — which is why recon between them is permanent.

**F11. What is a corporate action? Name types.**
> An event affecting a security. Mandatory (dividend, split), voluntary (rights, tender, proxy vote), choice (cash or stock dividend). Date-sensitive: announcement → ex-date → record date → payment.

**F12. What is short selling?**
> Selling borrowed securities, hoping to buy back cheaper. Needs a locate/borrow; carries recall and squeeze risk.

**F13. Why is fixed income different from equities operationally?**
> OTC and quote-driven (RFQ) rather than exchange-matched; fragmented liquidity; accrued interest in pricing; less standardised confirms; TRACE/MSRB post-trade transparency rather than a consolidated tape.

**F14. What's a repo?**
> Sell securities now with an agreement to buy them back later at a set price — secured short-term funding. Two legs, collateral and haircuts, and intraday variants. Broadridge's DLR is a tokenised repo platform.

**F15. Name three regulations and what they force operationally.**
> **CSDR** → settlement discipline, cash penalties for fails, buy-ins. **MiFID II** → best execution evidence, transaction reporting, suitability. **SEC 15c6-1** → T+1 settlement. Each one becomes a data-capture, retention and reporting requirement.

---

# G. Trade lifecycle

**G1. Walk me through the trade lifecycle.**
> Pre-trade → order/routing → execution → capture & enrichment → confirmation/affirmation → clearing → settlement → post-trade servicing. Emphasise: value is only real at settlement, and most breaks are born upstream in capture and static data.

**G2. When is a trade "done"?**
> When it settles and both sides' books agree. Execution is an intention; settlement is the fact.

**G3. What is trade capture and why does it matter?**
> Booking the trade into the firm's systems and enriching it with static data (ISIN, SSI, LEI, calendars). It's where most downstream pain originates — wrong SSI, missing mapping, duplicate booking.

**G4. Confirmation vs affirmation?**
> Confirmation = exchange and agreement of trade details. Affirmation = the institutional step where the allocatable details are agreed with the counterparty (e.g. via DTCC CTM). Under T+1, affirmation is effectively trade-date work.

**G5. Clearing vs settlement?**
> Clearing manages the obligation and the risk — novation, netting, margin. Settlement delivers securities versus cash. "Who owes what" vs "here it is."

**G6. What is novation?**
> The CCP steps in as counterparty to both sides, replacing the original bilateral exposure.

**G7. What is DVP vs FOP?**
> Delivery versus payment: securities move only if cash moves — removes principal risk. Free of payment: securities move with no cash leg (transfers, collateral).

**G8. What's an SSI and why do they cause fails?**
> Standing Settlement Instructions — where and how to deliver cash/securities. Stale, missing or mismatched SSIs are a leading cause of settlement fails.

**G9. What is a settlement fail?**
> An obligation not met on the intended settlement date. Causes: SSI, stock, cash, instruction mismatch, cut-off. Consequences: penalties (CSDR), buy-ins, funding cost, client impact.

**G10. What changed with T+1?**
> Compressed the error-correction window to one day: affirmation must complete on T, SSIs must be right first time, FX funding compresses, and automation stops being optional. It raised the value of every manual-touch reduction.

**G11. How do you determine settlement date?**
> Trade date + n business days in the relevant **market calendars** (and currency calendars for cross-border). Holidays on either leg push it; a mismatch between legs creates an FX exposure window.

**G12. Where do corporate actions fit?**
> Post-trade servicing, driven by position on record date. Wrong position or wrong ex-date logic causes entitlement claims — expensive and hard to unwind.

**G13. What's the difference between a trade and a position?**
> A trade is an event; a position is the accumulated state. Recon can pass on trades and fail on positions if corporate actions or transfers aren't applied.

**G14. Where does Broadridge sit in the lifecycle?**
> Post-trade processing and books & records (GTO capital markets), matching/affirmation/settlement, recon and controls, collateral/securities finance (Gloss), front-office connectivity (BTCS), tokenised settlement (DLR/DLX), plus investor communications (ICS) alongside custody and asset servicing.

---

# H. Reconciliation

**H1. What is reconciliation?**
> Proving two independently maintained records of the same obligation agree — position, cash, trade or data — and explaining every difference before it costs money.

**H2. What is a break?**
> A mismatch between the two records. Classify it: **timing** (self-clears), **economic** (real money), **static/data** (wrong record). The classification determines owner and urgency.

**H3. Walk me through the recon process.**
> Extract → normalise → match → split matched/unmatched → investigate → resolve → report. Each stage has a characteristic failure; extract and normalise cause more silent damage than matching does.

**H4. What matching strategies do you know?**
> Exact, key-based, tolerance, fuzzy/probabilistic, rule-based/timing window, one-to-many allocation, many-to-many netting. Order them from highest to lowest confidence and escalate anything below threshold.

**H5. Why use tolerances?**
> To absorb genuine noise — rounding, FX conversion, fee pennies — without drowning analysts. But every tolerance has a maximum hidden loss, so tolerances must be configured, versioned and reviewed, not hard-coded wide "to make breaks go away."

**H6. Dangers of fuzzy matching?**
> False positives: you match the wrong pair and hide a real break. Mitigate with confidence scores, human confirmation above a value threshold, and periodic sampling audits.

**H7. What KPIs would you track?**
> Auto-match rate, open break count **and value**, ageing distribution, manual touches per break, MTTR, recon completion time vs SLA, false-positive rate, escaped breaks. Value and age matter more than count.

**H8. Break count is falling but risk is rising — how?**
> Classic: people are writing off or netting small breaks, or widening tolerances. Check break *value* and *ageing*, and audit the write-off approvals. A falling count with rising age means you've stopped working them.

**H9. How would you reduce manual matching?**
> Three levers in leverage order: fix static data at source (kills a whole break class), add tolerance/timing rules for genuine noise, then a suggested-match workflow so the residue takes seconds. Baseline first so the improvement is measurable.

**H10. How do you prioritise which breaks to fix?**
> Value-weighted and age-weighted. A £2m break aged 3 days beats 40 rounding breaks. Root-cause Pareto tells you which *fixes* pay back fastest — usually the top two causes are 60–70% of volume.

**H11. What controls surround recon?**
> Maker-checker on adjustments, four-eyes on write-offs, immutable audit trail, segregation of duties, evidence retention (often 7 years), SOX control mapping, and independent review of aged items.

**H12. Recon vs control?**
> Recon detects differences *after* the fact; a control prevents or catches them *in process*. Good product design moves control upstream so recon is a safety net, not the primary defence.

**H13. How does tokenisation change recon?**
> In principle, shared ledger state reduces the *need* for post-hoc matching because both parties see the same record (DLR explicitly markets "eliminate reconciliations between counterparties"). In practice you still need recon against legacy books, custodians and accounting — so the near-term effect is fewer counterparty breaks but more *system-of-record* reconciliation between on-chain and off-chain.

**H14. You inherit a recon team with 300 open breaks and a 3-day SLA breach. First 30 days?**
> Week 1: baseline — value, age, root-cause mix, who owns what. Week 2: attack value, not volume; assign named owners to the top 20 by value. Week 3: fix the largest single root cause upstream and instrument it. Week 4: introduce value-weighted prioritisation and a daily aged-item review. Success = value of open breaks down 50%, not count down 10%.

---

# I. BA vs PO & prioritisation

**I1. BA vs PO?**
> BA removes **ambiguity** (elicits, analyses, specifies); PO removes **uncertainty** (decides, orders, owns outcome). Different decision rights; often the same person. Risk owned: "wrong thing wrong" vs "right thing at the wrong time."

**I2. How do you prioritise?**
> Four layers: **gates** (regulatory/legal/security — date-driven, not scored) → **score** the middle band (WSJF, because cost of delay matters) → **reserve capacity** for hygiene (tech debt/support) → **spike** the uncertain. Then publish the cut line so stakeholders argue about the line, not the list.

**I3. Explain WSJF.**
> Cost of Delay ÷ Job Size, where CoD = business value + time criticality + risk reduction/enabler. Rewards small high-delay-cost items. Walk through a 4-item table. Caveat: relative scores are subjective — don't fake precision.

**I4. Explain RICE.**
> (Reach × Impact × Confidence) ÷ Effort. Fast triage of a long list; weakness is it rewards breadth over depth.

**I5. What is Kano?**
> Must-be (absence angers, presence ignored), Performance (linear), Delighter (unexpected wow, decays to performance), Indifferent, Reverse. Use it to decide where *not* to over-invest.

**I6. What is cost of delay?**
> The value lost per unit time by not doing something. Its *shape* matters: standard (linear), urgent (cliff), fixed-date (zero then cliff), intangible. A regulatory deadline's cliff beats a higher-total-value linear item.

**I7. Two things are both Must-have. Now what?**
> Then one is downstream of the other, or it's an unmade decision. Ask what breaks first if we defer each; compare cost-of-delay curves; if genuinely tied, escalate with options rather than flip a coin.

**I8. How do you prioritise tech debt?**
> As a fixed capacity reserve (e.g. 20%) plus a risk-based case: what's the cost of *not* fixing it (incident frequency, MTTR, velocity drag, audit finding)? Reframe debt in the language stakeholders fund — risk and speed, not code quality.

**I9. How do you prioritise a client-specific ask?**
> Value (renewal/expansion risk) vs genericity (does it help others?) vs cost. Small and generic → build. Small and bespoke → config or professional services. Large and bespoke → commercial conversation; don't let one client's workflow become the product's architecture.

**I10. What's your favourite prioritisation framework and why?**
> "WSJF — because cost of delay is the thing stakeholders actually feel, and it forces the conversation onto *when* value arrives, not just *how much*. But I'd rather use a rough model everyone believes than a precise one nobody does."

---

# J. Broadridge & domain

**J1. What does Broadridge do?**
> Two segments: ICS (investor communications — proxy, disclosure, fund data, issuer, customer comms) and GTO (post-trade processing, wealth & investment management platforms, BTCS front office, DLR/DLX tokenisation). ~$6.9bn revenue, ~two-thirds recurring.

**J2. How does Broadridge make money?**
> Recurring (subscription/processing, often position-based), event-driven (proxy contests, fund communications), and distribution (postage pass-through, low margin). Recurring is the quality of the model.

**J3. Who are Broadridge's competitors?**
> In-house builds (the real competitor), custodians' own platforms, FIS, Fiserv, SS&C, Envestnet, Temenos/Avaloq, Bloomberg, ION, SmartStream for recon, plus new point solutions. The deeper moat is switching cost and network participation, not feature parity.

**J4. Why is Broadridge hard to displace?**
> Network effects (both sides of a communication must participate), regulatory embeddedness, multi-year migrations, and the fact that a defect is a market event — so clients pay for stability.

**J5. What's the biggest risk to the business?**
> Tokenisation and AI eroding the utility layer — if someone else owns the data standard or the record, the middle thins. Also client concentration, and regulatory scrutiny of book-of-record practices.

**J6. What is DLR?**
> Distributed Ledger Repo — tokenised repo and collateral movement on a shared ledger; ~$397bn average daily volume (Nov 2026), ~$7.7tn settled in the month. Value proposition: intraday liquidity, collateral mobility, atomic settlement, fewer counterparty reconciliations.

**J7. What's the difference between ICS and GTO from a PO perspective?**
> ICS is high-volume, low-variance, compliance-communications — success is accuracy, timeliness, cost per item and digital migration. GTO is workflow-heavy, client-configurable processing — success is correctness, straight-through processing and exception reduction. Very different definitions of "done."

**J8. How would you describe Broadridge's wealth business?**
> Modular front-to-back platform plus books of records; 15 of the top 15 North American wealth firms, $15tn+ custodied, UBS anchor since 2018, RBC US since 2021, Sentry for private credit, SIS for Canada. Growth thesis: modernise the stack, then monetise data and digital assets.

**J9. What would you do in your first 90 days?**
> 30: learn — shadow users doing the real work, read incidents, map the process, baseline the metrics. 60: publish a domain map and a value-ordered set of opportunities, validated with ops and engineering. 90: have shipped one thin slice that proves the loop and moved one metric.

**J10. How would you handle a defect that affected every client?**
> Severity first (client money/regulatory exposure), then communicate early and specifically, then fix forward with a rollback option, then blameless post-mortem with a *systemic* fix in the DoD — because at industry scale, "add a test" is a product decision, not a team one.

**J11. Why product and not operations?**
> "I've done the operational side and I'm good at it, but the leverage is in changing the system rather than absorbing it. As a PO I can still sit with the ops team — I just also get to fix the cause."

**J12. What questions do you have for us?**
> Pick 3 from `09-BROADRIDGE.md` §8. Never zero questions.

---

# K. Behavioural (STAR — fill in your own specifics)

> Structure: **S**ituation (1 line) → **T**ask (1 line) → **A**ction (3 bullets, "I" not "we") → **R**esult (number) → **L**earning (1 line).

**K1. Tell me about a time you said no to a senior stakeholder.**
> Make the trade-off visible, offer options, protect the quality bar. Result: they chose the deferral themselves. Learning: the "no" is easier when you bring the alternative.

**K2. Tell me about a prioritisation conflict you resolved.**
> Use cost of delay, publish the cut line, escalate with options. Result: sequencing agreed without escalation to a steering committee.

**K3. Tell me about a time you were wrong.**
> Pick a real one with a cost: over-scoped a release, under-tested an edge case, mis-read a stakeholder. Then: what changed in your *process*, not just the outcome.

**K4. Tell me about influencing without authority.**
> PO classic: no direct reports over the team or the business. Evidence + clarity of why + consistency of decisions.

**K5. Tell me about a release that went badly.**
> Own the decision, not just the incident. Show the systemic fix (DoD change, rollout gate, monitoring) and the metric that improved.

**K6. Tell me about working with a difficult stakeholder.**
> Diagnose the underlying interest (incentives, fear, past burn). Change the *format* of the conversation — 1:1, data-first, options not problems.

**K7. How do you handle ambiguity?**
> "I make the smallest possible decision that reduces the most uncertainty, then say what I'd need to change my mind. Ambiguity isn't solved by analysis, it's solved by cheap experiments."

**K8. Tell me about a time you improved a process measurably.**
> Numbers: auto-match rate 72% → 94%; manual touches down 60%; cycle time 5 days → 1.5.

**K9. How do you handle feedback?**
> Specific example of someone telling you something uncomfortable and what you changed.

**K10. Where do you want to be in 3 years?**
> Deeper domain ownership, probably owning a product line rather than a squad — and explicitly: "I'd rather be the person who understands post-trade deeply than a generalist who's shipped more features."

---

# L. Curveballs & case exercises

**L1. "You have one sprint and three stakeholders who each want a different feature. What do you do?"**
> Score with cost of delay, show the three, and make one of them say no to the other two in the room. If they can't, escalate with options. Never pick silently.

**L2. "Our reconciliation breaks are up 40% this month. Diagnose."**
> Split creation vs resolution: is it new breaks (upstream data/feed/volume) or slower resolution (capacity/ownership)? Check root-cause Pareto, ageing buckets, upstream change log, and volume. Then act on the biggest bucket.

**L3. "Design the backlog for automating settlement fail prediction."**
> Slices: (1) fail-risk score on the settlement queue using existing signals (SSI completeness, stock availability, counterparty history); (2) explainability — why is this trade at risk; (3) pre-emptive alerting to the right owner; (4) action suggestions (chase, borrow, amend SSI); (5) feedback loop — did the intervention prevent the fail? Metrics: fail rate, penalty accrual, prediction precision.

**L4. "A regulator asks for evidence of a control. You have none. What do you do?"**
> Immediate: reconstruct what exists, be transparent about the gap, and don't fabricate a narrative. Structural: the control needs evidence *by design* — logging, retention, export — and that becomes AC in every control-related story going forward.

**L5. "How would you improve adviser productivity in our wealth platform?"**
> Measure first (time per task, tasks per day, drop-off points). Then target the biggest time sink — usually onboarding/KYC rework, or rebalancing/papework for alternatives. Ship a thin slice that removes one manual step, measure adoption, iterate.

**L6. "Estimate this feature for me by Friday."**
> "I can give you a range and the assumptions it depends on, from the team, after refinement. A single number before we've discussed it would be a guess dressed as a commitment — that's how dates get broken."

---

# Rapid-fire one-liners (60 seconds each)

| Question | One-line answer |
|---|---|
| Story vs requirement | Story = user value + conversation; requirement = business need |
| AC vs DoD | Behaviour of one story vs quality bar for all |
| Spike | Timeboxed investigation; output is a decision |
| Velocity | Forecast input, never a target |
| Sprint goal | One outcome sentence for the fortnight |
| Refinement | Make the top of the backlog Ready |
| 3 Amigos | PO + dev + QA draft AC together |
| WSJF | Cost of delay ÷ size |
| MoSCoW | Release scoping, not ranking |
| Kano | Satisfaction shape: must-be / performance / delighter |
| Cost of delay | Value lost per unit time; watch the curve shape |
| Break | Mismatch between two records |
| Auto-match rate | % items matched with no human touch |
| DVP | Securities move only with cash |
| Novation | CCP becomes counterparty to both sides |
| CCP | Central counterparty: nets, margins, de-risks |
| CSD | Holds and transfers securities |
| T+1 | Settle one business day after trade |
| Fail | Obligation unmet on intended settlement date |
| SSI | Standing settlement instructions |
| IBOR vs ABOR | Intraday decisions vs audited accounting |
| NAV | (Assets − liabilities) ÷ shares |
| ICS vs GTO | Communications/governance vs post-trade/wealth platforms |
| DLR | Tokenised repo, ~$397bn/day |
| Broadridge moat | Network effects + regulatory embeddedness + switching cost |
