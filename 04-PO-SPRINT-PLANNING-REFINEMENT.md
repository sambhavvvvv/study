# 04 — The PO in Sprint Planning & Refinement

> **One-liner:** "In refinement I turn options into ordered, testable, right-sized items — *what* and *why*; in planning I bring that order plus a sprint goal and let the team decide *how much* and *how*."

---

## 1. What the PO actually owns

```
        ┌──────────────────────────────────────────────────────┐
        │                    PRODUCT OWNER                     │
        │  accountable for MAXIMISING VALUE of the product     │
        └───────┬───────────────┬───────────────┬──────────────┘
                │               │               │
         ┌──────▼─────┐  ┌──────▼──────┐  ┌─────▼──────────┐
         │ WHAT & WHY │  │   ORDER     │  │  ACCEPTANCE    │
         │ value,     │  │ sequence &  │  │ what "right"   │
         │ outcome,   │  │ priority,   │  │ means, accept/ │
         │ scope      │  │ trade-offs  │  │ reject work    │
         └────────────┘  └─────────────┘  └────────────────┘
                │               │               │
                └──────┬────────┴────────┬──────┘
                       ▼                 ▼
              NOT the PO's job:   "HOW" — architecture, design,
              estimates, task breakdown, capacity maths, QA plan
```

### Decision rights (know where the line is)

| Decision | PO | Team | Notes |
|---|---|---|---|
| What gets built next | **Decides** | Inputs (cost, risk) | Single ordering authority |
| How it's built | Informed | **Decides** | PO does not design |
| Estimate / size | Informed | **Decides** | PO never assigns points |
| Sprint goal | **Proposes, co-agrees** | **Agrees** | Negotiated, not imposed |
| How much fits in sprint | Negotiates | **Forecast** | Team's capacity call |
| Accept increment | **Decides** | Demonstrates | Against AC + DoD |
| Release timing | **Decides with** eng/compliance | Advises | Regulatory windows matter |
| Definition of Done | Inputs | **Owns** | PO shouldn't weaken it |

> **Interview line:** "The cleanest test I use: if a developer asks 'should we use a queue or a cron?', that's theirs. If they ask 'do we need to support FX breaks in slice one?', that's mine."

---

## 2. The PO's week (a realistic rhythm)

| Day | PO activity | Output |
|---|---|---|
| Mon | Stakeholder syncs; triage inbound requests | Updated backlog candidates |
| Tue | Refinement prep (draft stories, AC) | Stories ready to discuss |
| Wed | **Refinement** (1h) + 3 Amigos | Ready items with AC |
| Thu | Data/analysis (break counts, adoption, support tickets) | Evidence for ordering |
| Fri | Planning (next sprint), review/retro depending on cadence | Sprint goal, decisions logged |
| Daily | 15m standup as participant; unblock decisions; answer "why" | Decisions, not status |

**Rule:** the PO's calendar should be dominated by *learning and deciding*, not by ceremony attendance.

---

## 3. Backlog management — the mechanics

```
 ORDERING SIGNALS
 ┌───────────────┐ ┌───────────────┐ ┌───────────────┐ ┌───────────────┐
 │ Value /       │ │ Risk &        │ │ Cost of delay │ │ Effort /      │
 │ revenue /     │ │ compliance    │ │ (what we lose │ │ dependency    │
 │ cost saved    │ │ exposure      │ │ per week late)│ │               │
 └───────┬───────┘ └───────┬───────┘ └───────┬───────┘ └───────┬───────┘
         └─────────────────┴─────────┬───────┴─────────────────┘
                                     ▼
                          ORDERED PRODUCT BACKLOG
                                     │
              ┌──────────────────────┼──────────────────────┐
              ▼                      ▼                      ▼
        Top: Ready              Middle: shaped         Bottom: ideas
        (full AC, sized)        (epic/rough)           (titles, prune)
```

**Hygiene checklist (monthly):**
- Is every top-20 item still worth doing? Delete ruthlessly.
- Does each item have a persona and a value statement?
- Are there zombie items older than 90 days with no owner? Kill or promote.
- Is the order defensible in one sentence per item?
- Are compliance/regulatory items visible and dated?

---

## 4. Refinement — a repeatable agenda

**Purpose:** reduce uncertainty so the top of the backlog is *Ready* — small, clear, testable, estimable.

**Pre-work (PO, 30–60 min):** draft 3–6 candidate stories, gather data (break volumes, ticket themes, user quotes), note open questions.

| Time | Item | Who | Output |
|---|---|---|---|
| 0–5 | Review order of top 10 | PO + team | Agreed sequence/any re-order |
| 5–15 | Walk story 1: intent + why | PO | Shared understanding, questions |
| 15–25 | 3 Amigos: draft AC together | PO, dev, QA | Agreed GWT scenarios |
| 25–35 | Split if > 1 sprint; estimate | Team | Right-sized items + points |
| 35–50 | Repeat for stories 2–3 | All | More ready items |
| 50–60 | Capture questions/dependencies; assign owners | PO | Actions with dates |

**Anti-patterns in refinement**

| Anti-pattern | Symptom | Fix |
|---|---|---|
| "Grooming the whole backlog" | Nothing ever reaches Ready | Only top 2 sprints |
| PO reads a spec aloud | Team passive | Ask questions, don't broadcast |
| Solutions before problems | Team designs to PO's sketch | State the problem + constraints |
| No QA present | Missing negative cases | Mandatory 3 Amigos |
| Estimating everything | Waste on items that'll change | Estimate top ~2 sprints only |
| Refinement becomes a status meeting | No AC produced | Timebox per story, output-driven |

> **Interview line:** "My refinement success test isn't 'did we discuss stories' — it's 'can the team pull the top item on Monday without asking me a blocking question'."

---

## 5. Sprint Planning — the PO's script

**Inputs the PO must bring**

1. An **ordered** backlog, top items Ready (AC, size, no blocking dependencies).
2. A **proposed sprint goal** — one sentence, outcome-shaped.
3. **Context:** last sprint's outcome, stakeholder asks, regulatory dates, known risks.
4. **Trade-off options:** "if we can't do all three, here's the order I'd cut."

**Two-part structure**

```
 PART 1 — WHAT  (why this sprint matters)
 ┌──────────────────────────────────────────────────────────────┐
 │ 1. PO: sprint goal + why now + what changed since last time   │
 │ 2. Team: clarifying questions on top items                    │
 │ 3. Agree the goal (one sentence, negotiable wording)          │
 │ 4. Select items that serve the goal — pull, don't push        │
 └──────────────────────────────────────────────────────────────┘
 PART 2 — HOW  (team-led; PO present, mostly listening)
 ┌──────────────────────────────────────────────────────────────┐
 │ 5. Decompose into tasks; identify dependencies/risks          │
 │ 6. Capacity check: leave, support rota, ceremonies, holidays  │
 │ 7. Confirm forecast vs velocity range; surface risks          │
 │ 8. PO confirms: is the goal still achievable? adjust scope    │
 └──────────────────────────────────────────────────────────────┘
```

**Capacity maths (team does it; PO should recognise it)**

```
 Gross days        = people × sprint days
 − leave/training  − public holidays
 − ceremonies      (planning, review, retro, refinement)
 − BAU/support     (ops rota, on-call, incidents)
 = Net dev days
 × focus factor    (0.7–0.85 typical)
 = Realistic capacity  → compare to velocity range, not a single number
```

**Sprint goal examples**

| ❌ Weak | ✅ Strong |
|---|---|
| "Complete stories 21–27" | "Analysts can triage a full day's cash breaks without leaving the dashboard." |
| "Work on recon improvements" | "Cut manual break investigation for equities by half, for a pilot desk." |
| "Fix bugs" | "Zero P1 settlement-fail defects open at sprint end." |

> **Interview line:** "A sprint goal is a *decision about what matters this fortnight*. If I can't write one sentence, either the backlog is incoherent or I'm hiding a priority conflict I should escalate."

---

## 6. Negotiating scope (the PO's hardest skill)

```
 FIXED:      Sprint length, team, quality bar (DoD), compliance deadlines
 VARIABLE:   Scope, and occasionally the goal's ambition
 NEVER:      DoD, testing, security  ← protecting these is the PO's job
```

**When the team says "we can't fit it":**

1. Ask *why* — is it size, unknown, or dependency? (Different fixes.)
2. Offer three options, not one answer:
   - **De-scope:** ship slice 1 now, slice 2 next sprint.
   - **Defer:** swap in a lower-value item; goal still met?
   - **De-risk:** timebox a spike, commit the build next sprint.
3. Decide, and record the decision + rationale in the backlog item.
4. Tell the stakeholder *before* they find out at review — bad news early is cheap.

**When a stakeholder demands an addition mid-sprint:**

> "I can add it — something has to come out, because the goal is X this fortnight. Two options: swap out story 24, or I schedule it for the next sprint with a date. Which do you want?" *(Never silently absorb. Never say "the team will try".)*

---

## 7. PO in the other ceremonies

| Ceremony | PO behaviour | Failure mode to avoid |
|---|---|---|
| **Daily Scrum** | Listen for blockers; answer "why" questions after | Turning it into a status interrogation |
| **Sprint Review** | Frame the goal, demo the *value* not the clicks, invite real users, capture feedback into backlog | Reading a slide deck of story titles |
| **Retrospective** | Speak last; own PO-side actions; don't defend | Getting defensive about scope churn you caused |
| **PI Planning (SAFe)** | Bring prioritised features, negotiate dependencies, agree objectives | Over-committing to keep stakeholders happy |

**Review agenda that works (60 min):**
1. 2 min — goal + why it mattered.
2. 20 min — demo against the goal, using real data.
3. 10 min — metrics: adoption, cycle time, break counts, defects.
4. 15 min — stakeholder questions; capture asks.
5. 5 min — what's next, and the trade-off.

---

## 8. Stakeholder management for POs

| Stakeholder | Cares about | How to keep them aligned |
|---|---|---|
| Ops / COO | Risk, breaks, SLA, headcount | Weekly metric snapshot; early warning on fails |
| Compliance / Risk | Evidence, audit trail, regulatory dates | Immutable logs; dated roadmap for obligations |
| Engineering | Clear problems, stable priorities | Ready stories, decisive trade-offs, protected DoD |
| Sales / Client | Dates, feature parity, client-specific asks | Published roadmap + explicit "not now" list |
| Finance | Cost, ROI, run-rate | Cost of delay, benefit realisation |

**RACI for a feature (typical):**

```
 Feature: Auto-match engine v2
 R  Product Owner            (drives the backlog & decisions)
 A  Head of Post-Trade Product (accountable for the outcome)
 C  Ops SME, Compliance, Architecture, Client rep
 I  Sales, Support, Exec sponsors
```

**Influence without authority:** the PO has no direct reports over the team — you influence through *clarity of why*, *quality of evidence*, and *consistency of decisions*. That's the actual job.

---

## 9. PO anti-patterns (say these out loud — they signal maturity)

| Anti-pattern | What it looks like | Consequence |
|---|---|---|
| **Proxy PO** | BA who can't decide; every question escalates | Backlog stalls, team idles |
| **Scribe PO** | Writes tickets others specify | No ownership of value |
| **Project-manager PO** | Chases dates, runs status meetings | Team loses self-management |
| **Absent PO** | Unavailable for questions | Team guesses; rework at review |
| **Committee PO** | "The steering group decides priority" | No single order → chaos |
| **Everything-is-urgent PO** | 40 Must-haves | No real prioritisation |
| **Solution-selling PO** | Brings the design, not the problem | Team disengages |
| **Scope-creep PO** | Quietly adds "small" items | Sprint goal dies, trust erodes |

---

## 10. Elevator answers

**"What's your role in sprint planning?"**
> "I bring an ordered backlog, a proposed sprint goal and the trade-off options. The team owns the forecast and the task breakdown. My job in the room is to make the *why* unmistakable and to make the cut-lines explicit, so when capacity bites we de-scope deliberately instead of dropping quality."

**"What's your role in refinement?"**
> "Turn the top of the backlog from ideas into Ready items — right-sized, testable, with AC agreed in the 3 Amigos — and prune what's gone stale. Success is the team pulling the top item on Monday without needing me."

**"How do you handle a stakeholder who wants everything?"**
> "I make the trade-off visible and hand them the choice: 'here's what fits, here's what slips, which do you want?' Most 'everything is urgent' is actually an unmade decision. If it's genuinely a conflict above my level, I escalate with options, not complaints."

**"How much of the sprint do you plan in detail?"**
> "Enough to commit to the goal, not the task list. The team re-plans daily; I re-forecast at review. Detailed planning beyond the current sprint is waste because the backlog is emergent."
