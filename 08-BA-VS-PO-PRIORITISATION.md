# 08 — BA vs PO & Prioritisation Techniques

> **One-liner:** "A BA removes *ambiguity* — elicits and specifies what the business needs. A PO removes *uncertainty* — decides what's worth doing first and owns the outcome. Same person often, different decision rights."

---

## 1. BA vs PO — the honest comparison

| Dimension | Business Analyst | Product Owner |
|---|---|---|
| **Core question** | "What exactly is needed, and how does it behave?" | "What is most worth doing, and why now?" |
| **Primary output** | Requirements, specs, process maps, AC, data definitions | Ordered backlog, sprint goals, roadmap, decisions |
| **Authority** | Recommends | **Decides** ordering and acceptance |
| **Time horizon** | Current change / project | Product life / quarters |
| **Success metric** | Requirements complete, defects low, stakeholders signed off | Value delivered, outcome moved, adoption |
| **Relationship to team** | Supports the team with detail | Accounts for the team's value |
| **Relationship to stakeholders** | Facilitates and reconciles | Negotiates and says no |
| **Risk they own** | *Build the wrong thing wrong* | *Build the right thing at the wrong time* |
| **Typical artefacts** | BRD, FRD, use cases, wireframe notes, data mapping | Vision, roadmap, stories, WSJF scores, release notes |
| **Failure mode** | Becomes a scribe; gold-plates the spec | Becomes a project manager; chases dates |

### The overlap (be honest — interviewers respect nuance)

```
        ┌────────────────────────────────────────────┐
        │            SHARED GROUND                   │
        │  elicitation · stakeholder comms ·         │
        │  process analysis · AC writing ·           │
        │  domain knowledge · test support           │
        └────────────────────┬───────────────────────┘
              ┌──────────────┴──────────────┐
              ▼                             ▼
     BA-LEANING                        PO-LEANING
     "make it precise"                 "make it count"
     as-is/to-be, data, rules          value, order, outcome
```

> **Interview line:** "In small teams I'm both — I write the AC *and* decide the order. What I never blur is the decision: if there's disagreement about priority, I don't hide behind 'the business said so', I own the call and explain the trade-off. And I never let a BA-style spec substitute for a conversation with the team."

**If asked "are you a BA or a PO?"** → "I've done both, and the distinction I hold onto is decision rights. My instinct is analytical — I like to understand the data — but my accountability is the outcome. I write AC because it makes me a better decision-maker, not because I want to own the specification."

---

## 2. Prioritisation — the master approach

```
        ┌──────────────────────────────────────────────────────────┐
        │  STEP 1  Is it a GATE? (legal / regulatory / security)    │
        │          → yes: date-driven, not scored                   │
        ├──────────────────────────────────────────────────────────┤
        │  STEP 2  Is it a BET? (value uncertain, cheap to learn)    │
        │          → yes: timebox a spike / thin slice               │
        ├──────────────────────────────────────────────────────────┤
        │  STEP 3  Is it a VALUE item? → score & rank                │
        │          WSJF / RICE / Kano / value-vs-effort              │
        ├──────────────────────────────────────────────────────────┤
        │  STEP 4  Is it a HYGIENE item? (tech debt, support load)   │
        │          → reserve a fixed % of capacity (e.g. 20%)        │
        └──────────────────────────────────────────────────────────┘
```

**Why this matters:** most candidates recite a framework. Strong ones say *frameworks are for the middle band* — gates aren't scored, and hygiene shouldn't compete with features every sprint.

---

## 3. The frameworks

### (a) MoSCoW — for scoping a release

| | Meaning | Test |
|---|---|---|
| **M**ust | Without it the release is not viable / non-compliant | "Can we ship without it legally/operationally?" |
| **S**hould | Important, painful workaround exists | "Is there a tolerable manual workaround?" |
| **C**ould | Nice, low impact | "Would anyone notice within a month?" |
| **W**on't | Explicitly out of scope **this time** | Prevents silent scope creep |

**Caveat to state:** "MoSCoW is a *scoping* tool, not a ranking tool — everything Must-have is equal, so it can't order within Must. I use it to lock a release boundary, then WSJF inside the boundary."

### (b) WSJF (Weighted Shortest Job First) — SAFe

```
 WSJF =  Cost of Delay            CoD = User/Business Value
         ─────────────────              + Time Criticality
         Job Size (effort)              + Risk Reduction / Opportunity Enablement
```

**Worked example**

| Item | Biz value | Time crit | Risk/Enabler | **CoD** | Size | **WSJF** |
|---|---|---|---|---|---|---|
| Auto-affirm rules | 8 | 13 | 5 | **26** | 8 | **3.25** |
| Break dashboard | 5 | 5 | 3 | **13** | 3 | **4.33** |
| DLT repo POC | 3 | 2 | 13 | **18** | 20 | **0.90** |
| Fee engine fix | 13 | 8 | 2 | **23** | 13 | **1.77** |

→ Order: Break dashboard (4.33) → Auto-affirm (3.25) → Fee fix (1.77) → DLT POC (0.90).

**Why it works:** it forces you to express *cost of delay* (what you lose per unit time) rather than just "value", and it rewards small high-value items. **Why it fails:** relative scoring is subjective; don't fake precision to two decimals.

### (c) RICE — for many candidate ideas

```
 RICE = (Reach × Impact × Confidence) / Effort
 Reach      = users/cases affected per period
 Impact     = 3 massive, 2 high, 1 medium, 0.5 low, 0.25 minimal
 Confidence = 100% / 80% / 50% (evidence quality)
 Effort     = person-months
```

**Example:** 400 analysts × impact 2 × confidence 0.8 ÷ 3 pm = **213**. Compare with another idea and rank.

**When to use:** triaging a long list of ideas fast. **Weakness:** Reach ignores *depth* of value; it can favour broad-and-shallow.

### (d) Kano — for satisfaction vs investment

```
 Satisfaction
    ▲
    │            Delighters (unexpected, wow)
    │         ╱
    │      ╱        Performance (more = better, linear)
    │   ╱
────┼──────────────────────────────► Functionality provided
    │        Basic / Must-be (absence = anger, presence = ignored)
```

| Category | Behaviour | Strategy |
|---|---|---|
| **Must-be** | Absence infuriates, presence ignored | Just do it, don't over-invest |
| **Performance** | Linear satisfaction | Compete here; invest proportionally |
| **Delighter** | Unexpected wow; decays to performance over time | Small bets, differentiate |
| **Indifferent** | Nobody cares | Don't build |
| **Reverse** | Some hate it | Segment carefully |

**Interview use:** "For a recon tool, 'breaks don't get lost' is Must-be — table stakes. A *suggested-match with reasoning* is a delighter today and will be performance in two years."

### (e) Value vs Effort (2×2) — for a fast, visual conversation with stakeholders

```
 Effort
   High │  BIG BETS            │  MONEY PIT
        │  (plan, split)       │  (avoid)
        ├──────────────────────┼───────────────────
   Low  │  QUICK WINS  ◄───────│  FILL-INS
        │  (do first)          │  (if capacity)
        └──────────────────────┴───────────────────
          High value            Low value
```

### (f) Cost of Delay — the underlying economics

```
 CoD per week = Value per week lost by NOT doing it
 CD3  = Cost of Delay Divided by Duration  → the shape of the value curve
```

| Curve | Shape | Example |
|---|---|---|
| **Standard** | Linear decay | Efficiency gain accruing weekly |
| **Urgent** | Cliff at a date | Regulatory deadline, T+1 go-live |
| **Fixed date** | Zero until near date, then cliff | Regulatory, contractual, event |
| **Intangible** | Low, uncertain | Nice-to-have UX |

**This is the strongest thing you can say in a prioritisation answer:** "It's not just *how much* value, it's the *shape of the curve* — a regulatory deadline has a cliff, so it beats a higher-total-value item that decays linearly."

### (g) Other tools worth naming

| Technique | Use |
|---|---|
| **Story mapping** | Slice a release by user journey; prioritise *across* the spine, then *down* |
| **Impact mapping** | Goal → actors → impacts → deliverables (why-chain) |
| **Opportunity scoring** | Importance × (1 − Satisfaction) — find underserved needs |
| **Weighted scoring model** | Multi-criteria matrix with stakeholder-agreed weights |
| **Buy a feature** | Stakeholder budget game — reveals real preferences |
| **Dot voting / cumulative voting** | Fast group convergence in workshops |
| **Eisenhower matrix** | Personal/urgent-vs-important triage |
| **RICE vs WSJF vs Kano cheat** | RICE = breadth, WSJF = speed of value, Kano = satisfaction shape |

---

## 4. The "how do you prioritise?" answer (rehearse this)

> "Four layers. First, **gates** — regulatory, legal, security: those are date-driven and not scored, they just get sequenced. Second, I score the middle band — usually **WSJF**, because cost of delay matters more than raw value and it stops me hoarding big items. Third, I protect a fixed slice of capacity for **hygiene** — tech debt and support load — so it never loses to shiny features. Fourth, uncertainty gets a **spike or thin slice**, not a big commitment.
>
> Then the human part: I put the ordered list in front of stakeholders *with the cut line visible*, so they argue about the line, not the list. And I keep a written 'not now, and here's why' list — because a decision you can't explain later isn't a decision, it's a drift."

**If pushed: "what if two things are both Must?"**
> "Then they're not both Must — something is downstream of something else. I'd ask what breaks first if we defer each one, and I'd look at the cost-of-delay curve: the one with a cliff wins. If it's genuinely a tie, it's an escalation with options, not a coin flip."

---

## 5. Saying no (the actual skill)

| Situation | Response pattern |
|---|---|
| "Add this to the sprint" | "Yes — what comes out? Here are two swaps." |
| "Client X needs it" | "What's the value/renewal risk? If it's material, I can re-order; here's what slips." |
| "It's small, just squeeze it in" | "Small items are how sprints die. I'll size it and it goes in the next order." |
| "We promised it" | "Then let's look at what we promised *and* what we now know. Here's the re-plan." |
| "Everyone wants it" | "Then it's probably a delighter — let's validate with 5 users before building." |

**Tone rule:** never "no". Always "**not now, because X; here's when Y would change that**."

---

## 6. Elevator answers

**"BA vs PO?"** → ambiguity vs uncertainty; specify vs decide; recommender vs accountable.

**"How do you prioritise?"** → gates → score (WSJF) → hygiene reserve → spike uncertainty → publish the cut line.

**"How do you say no?"** → "not now, because…", with a named condition that would change it, and a visible trade-off.

**"What's your favourite framework?"** → "WSJF, because cost of delay is the thing stakeholders actually feel — but I'd rather have a rough model everyone believes than a precise one nobody does."
