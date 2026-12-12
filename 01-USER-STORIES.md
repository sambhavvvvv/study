# 01 — User Stories

> **One-liner for the interview:** "A user story is a promise of a conversation, sized so it can be built and tested inside a sprint — it captures *who* wants *what* and *why*, and defers the detail to a conversation confirmed by acceptance criteria."

---

## 1. The anatomy

```
        ┌──────────────────────────────────────────────────────┐
        │  As a   <persona / role>                             │
        │  I want <capability / action>                        │
        │  So that<outcome / value>                            │
        └──────────────────────────────────────────────────────┘
                 who            what              why
                                   │
                     ┌─────────────┴─────────────┐
                     │   + Acceptance Criteria    │  ← proof it works
                     │   + Conversation           │  ← the real requirement
                     └───────────────────────────┘
```

**The 3 Cs (Ron Jeffries)** — the story is only ⅓ of the artefact:

| C | What it is | Where it lives |
|---|---|---|
| **Card** | Short written placeholder — the *index card* | Backlog item title + description |
| **Conversation** | The discussion that fills in the detail | Refinement, 3 Amigos, comments |
| **Confirmation** | The tests that prove it's done | Acceptance criteria / scenarios |

> **Interview line:** "If a story needs a 5-page spec, it isn't a story — I've moved the conversation into the wrong place. The card should be small enough that the conversation is *necessary*."

---

## 2. INVEST — the quality checklist

| Letter | Criterion | Test question | Failure smell |
|---|---|---|---|
| **I** | Independent | Can it ship without another story? | "Story A must ship before B" |
| **N** | Negotiable | Is there room to discuss *how*? | It's a fixed spec |
| **V** | Valuable | Does a user/business get value? | "Refactor the data layer" |
| **E** | Estimable | Can the team size it? | "Improve performance" |
| **S** | Small | Does it fit in a sprint? | "Build reconciliation" |
| **T** | Testable | Can we write pass/fail checks? | "Make it user-friendly" |

**Common interview trap:** they ask "is this a good story?" and expect you to *use INVEST as a diagnostic*, not recite it.

> "This story fails **S** and **T** — it's really an epic. I'd split it by workflow step so each slice is independently demonstrable, and I'd attach Given-When-Then to make it testable."

---

## 3. Hierarchy — where stories sit

```
THEME            "Reduce post-trade operational risk"            (strategic, quarters)
  └── EPIC       "Automate reconciliation break workflow"        (weeks–months, spans sprints)
        └── FEATURE / CAPABILITY  "Break ageing dashboard"       (sprint–2 sprints)
              └── STORY   "As a recon analyst I want to filter breaks by age bucket"   (days)
                    └── TASK  "Add age_bucket column + index"    (hours, team-owned)
```

| Level | Owner | Horizon | Test |
|---|---|---|---|
| Theme | Leadership / PO | Quarter+ | Is the business better? |
| Epic | PO | 1–3 months | Can we demo an outcome? |
| Story | PO + team | ≤ 1 sprint | Can we demo it Friday? |
| Task | Team | Hours | Does the build pass? |

**Rule of thumb:** a story you can't finish in a sprint is an epic wearing a story's clothes.

---

## 4. Vertical slicing (the single most useful idea)

Slice through *all layers* to deliver a thin end-to-end outcome, rather than building one layer at a time.

```
 ❌ HORIZONTAL (no value until the end)          ✅ VERTICAL (value each slice)
 ┌──────────┬──────────┬──────────┐              ┌──────────┐
 │  DB      │  API     │    UI    │              │ Slice 1  │ → "see 10 breaks, read-only"
 │ layer    │ layer    │  layer   │              ├──────────┤
 ├──────────┼──────────┼──────────┤              │ Slice 2  │ → "+ filter by age"
 │ sprint 1 │ sprint 2 │ sprint 3 │              ├──────────┤
 └──────────┴──────────┴──────────┘              │ Slice 3  │ → "+ assign to analyst"
   Nothing demo-able until sprint 4              └──────────┘
                                                   Demo every sprint
```

---

## 5. Story-splitting patterns (name these — it signals experience)

| Pattern | Split by | Example (recon) |
|---|---|---|
| **Workflow steps** | Sequence of the process | View breaks → filter → assign → resolve → audit trail |
| **Business rule** | Each rule separately | Tolerance = 0 first; then tolerance by asset class |
| **Happy path first** | Thin slice, then edge cases | Exact match only → then fuzzy match → then multi-leg |
| **Data variation** | One data type at a time | Equities → then fixed income → then FX |
| **CRUD** | Operations | Read breaks → create note → update status → delete/close |
| **Persona** | Different user types | Analyst view → supervisor approval view |
| **Interface** | Channel/device | Desktop → API for downstream |
| **Defer performance** | Correct first, fast later | Naïve match → optimised match |
| **SPIDR** (Mike Cohn) | **S**pikes, **P**aths, **I**nterfaces, **D**ata, **R**ules | mnemonic to pick the axis |

> **Interview line:** "SPIDR is my checklist when a story feels big — is it the *path* (too many scenarios), the *data* (too many instrument types), or the *rules* (too many policies) making it large?"

---

## 6. Story vs other artefacts (they love this distinction)

| Artefact | Answers | Example |
|---|---|---|
| **Business requirement** | What the business needs | "Ops must reconcile cash daily by 10:00" |
| **User story** | Who needs what, and why | "As a cash ops analyst I want an auto-match run by 09:30 so I start the day with only real breaks" |
| **Use case** | Actor–system interaction sequence | Fully-dressed flow with pre/post-conditions |
| **Acceptance criteria** | How we know it's right | GWT scenarios |
| **Definition of Done** | Organisation-wide quality bar | Code reviewed, tested, deployed, docs updated |
| **Task** | How we build it | "Add `match_status` enum" |

**Do not** put acceptance criteria in the Definition of Done. AC is per-story; DoD is per-increment and reusable.

---

## 7. Worked examples — Broadridge-flavoured

### Example A — Reconciliation break triage

```
EPIC: Reduce mean-time-to-resolve for post-trade breaks

STORY 1 (thin slice)
As a reconciliation analyst
I want to see all open breaks for today's cash accounts on one screen
So that I stop switching between spreadsheets and the legacy system

AC:
  Given I am logged in with the Recon Analyst role
  When I open the Break Dashboard for value date = today
  Then I see every open break with: account, counterparty, currency, amount, age (days)
  And the total count matches the overnight recon run summary (±0)
  And the page loads in under 3 seconds for 5,000 breaks

STORY 2 (filter — split by rule)
As a reconciliation analyst
I want to filter breaks by age bucket (0-1, 2-5, 6+ days)
So that I work the oldest, highest-risk items first

STORY 3 (assignment)
As a recon supervisor
I want to assign a break to an analyst with a due date
So that ownership is explicit and nothing is orphaned

STORY 4 (audit)
As a risk officer
I want every status change on a break to be logged with user, timestamp and reason
So that I can evidence SOX controls during audit
```

### Example B — Trade confirmation (affirmation) status

```
As a middle-office analyst
I want to see which trades are unaffirmed past the 18:00 cut-off
So that I can chase counterparties before the settlement deadline

AC:
  Given a trade with status UNAFFIRMED and trade date = today
  When the local time passes 18:00
  Then the trade appears in the "At Risk" queue
  And the queue shows counterparty contact and elapsed time
  And an alert is sent to the desk owner
```

### Example C — Wealth: suitability check

```
As an adviser
I want the system to block an order that breaches the client's risk profile
So that we never place an unsuitable trade and breach Reg BI / MiFID II suitability

AC (rule-based, table-driven):
  | Client risk profile | Instrument risk rating | Expected |
  | Conservative        | High                   | Blocked  |
  | Conservative        | Low                    | Allowed  |
  | Balanced            | Medium                 | Allowed  |
  | Balanced            | High                   | Warn + override w/ reason |
```

---

## 8. Writing style that survives review

| Do | Don't |
|---|---|
| Name a real persona ("recon analyst", "adviser") | "As a user" |
| State the *outcome* in the so-that | "So that the story is complete" |
| Keep the card to 1–3 sentences | Paste a spec into the description |
| Put detail in AC / conversation | Put detail in the title |
| One behaviour per story | Bundle 5 behaviours "while we're here" |
| Use domain vocabulary the users use | Invent internal jargon |

**Title formula:** `<Verb> <object> <qualifier>` → "Filter breaks by age bucket", "Block unsuitable orders".

---

## 9. Anti-patterns you should be able to name

| Anti-pattern | Why it hurts | Fix |
|---|---|---|
| **Technical story with no user** | No value test, no priority anchor | Reframe as outcome, or mark as enabler with a linked story |
| **Epic masquerading as story** | Never finishes in a sprint | Split (SPIDR) |
| **Spec-in-a-story** | Kills conversation, team becomes order-takers | Move to AC or a spike |
| **"As a user"** | No persona → no design empathy | Segment personas |
| **Story with no AC** | Untestable, argument at review | Write GWT |
| **Everything Must-have** | No real prioritisation | Force rank, apply WSJF/CoD |
| **Story as status report** | Backlog becomes a diary | Keep backlog about *intent* |

---

## 10. Stories for non-obvious work (regulation, NFRs, data)

- **Regulatory story:** tie to the *obligation* and the *evidence*: "As a compliance officer I want a report showing all blocked orders with reason codes so that we can evidence MiFID II Art. 25 suitability controls." AC references the rule, the retention period, the audit export.
- **Non-functional story:** make it measurable. "Given 50k breaks, when the dashboard loads, then p95 < 3s." Never "should be fast".
- **Enabler / spike story:** timeboxed, output = decision. "Spike: evaluate fuzzy-match library options — 2 days — output: recommendation with accuracy benchmark on 10k historical breaks."
- **Data migration story:** state source, target, reconciliation proof, and rollback.

---

## 11. Elevator answers (memorise the shape)

**"What is a user story?"**
> "A short, conversation-provoking statement of user need — who, what, why — that's small enough to build and test in a sprint, with acceptance criteria as the confirmation. It's a placeholder for a conversation, not a specification."

**"How do you know a story is ready?"**
> "INVEST plus our Definition of Ready: clear persona and value, acceptance criteria agreed with the 3 Amigos, no external dependency unresolved, and the team can estimate it without guessing."

**"How do you split a big story?"**
> "I use SPIDR — is it paths, data, interfaces or rules making it big? Then I take the thinnest vertical slice that produces demonstrable value, usually the happy path on one data type, and defer the edge cases."

**"Who writes stories?"**
> "I'm accountable for them; they're co-created. I bring the problem and the value framing, the team and I shape the solution, QA and I sharpen the acceptance criteria. If the team writes a story and it's good, I'll take it — accountability isn't authorship."
