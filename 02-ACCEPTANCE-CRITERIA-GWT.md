# 02 — Acceptance Criteria & Given-When-Then

> **One-liner:** "Acceptance criteria are the testable conditions a story must satisfy to be accepted by me — written as Given-When-Then scenarios where behaviour is conditional, or as a rule checklist where it's tabular."

---

## 1. Where AC sits

```
  USER STORY  ──────►  ACCEPTANCE CRITERIA  ──────►  TEST CASES
  (intent)              (what "right" means)         (how we prove it, incl. negatives)
                              │
                              └── drives TDD / BDD automation
```

| | Acceptance Criteria | Definition of Done | Test Case |
|---|---|---|---|
| Scope | One story | Every story | One criterion or sub-case |
| Author | PO + team (3 Amigos) | Team / org standard | QA / engineers |
| Content | Business behaviour | Quality bar (review, CI, docs, security) | Steps + data + expected |
| Changes per story? | Yes | No (stable) | Yes |
| Example | "Then the order is blocked with reason code `UNSUITABLE`" | "Unit + integration tests pass, code reviewed, deployed to staging" | 12 permutations of risk profile × instrument |

**Interview trap:** "Is DoD part of acceptance criteria?" → No. AC is *story-specific acceptance*; DoD is the *standing quality gate*. A story can meet AC and fail DoD (e.g. no tests).

---

## 2. Given-When-Then anatomy

```
 GIVEN  ── the context / preconditions / starting state      (arrange)
 WHEN   ── the single action or event under test             (act)
 THEN   ── the observable, verifiable outcome(s)             (assert)
 AND    ── additional Givens or Thens (same clause type)
 BUT    ── a negative/exception Then
```

```
┌──────────────────────────────────────────────────────────────┐
│ Scenario: Reject order that breaches client risk profile      │
├──────────────────────────────────────────────────────────────┤
│ GIVEN  a client with risk profile = CONSERVATIVE              │
│  AND   the client's account is ACTIVE                         │
│ WHEN   the adviser submits a BUY of 100 sh HIGH-RISK-ETF      │
│ THEN   the order is REJECTED with code UNSUITABLE_RISK        │
│  AND   the rejection reason is shown to the adviser           │
│  AND   the attempt is written to the suitability audit log    │
│  AND   no order is sent to the market                         │
└──────────────────────────────────────────────────────────────┘
        context            action                outcome
```

**Non-negotiable rules**

1. **One behaviour per scenario.** If your `WHEN` has an "and then I also…", split it.
2. **Declarative, not imperative.** Describe *what the system does*, never *how* ("then the system calls `POST /orders`" ✗).
3. **Observable outcomes only.** "Then the record is valid" ✗ → "Then `status = CONFIRMED` and it appears in the confirmed blotter" ✓.
4. **Third person, present tense.** "Then the break is assigned" not "Then I should see…".
5. **No UI mechanics** unless the UI *is* the requirement. "Then the Save button is disabled" is brittle; "Then the order cannot be submitted" is durable.
6. **Every `THEN` must be testable by someone who wasn't in the room.**

---

## 3. Three formats — pick with a reason

### (a) GWT / Gherkin — for behaviour with conditions

```gherkin
Feature: Break assignment

  Background:
    Given I am logged in as a reconciliation supervisor

  Scenario: Assign a break to an analyst
    Given an open break for account "ACCT-001" aged 3 days
    When I assign it to analyst "priya"
    Then the break owner is "priya"
    And the break appears in Priya's work queue
    And the assignment is logged with my user id and a timestamp

  Scenario: Cannot assign an already-closed break
    Given a break with status CLOSED
    When I attempt to assign it
    Then the assignment is refused with code BREAK_ALREADY_CLOSED
    And the break owner is unchanged

  Scenario Outline: Age bucket boundaries
    Given a break aged <days> days
    Then its age bucket is <bucket>

    Examples:
      | days | bucket |
      | 0    | 0-1    |
      | 1    | 0-1    |
      | 2    | 2-5    |
      | 5    | 2-5    |
      | 6    | 6+     |
```

**Use the `Scenario Outline` + `Examples` table whenever a rule varies by input.** Interviewers love seeing boundary values (0, 1, 2, 5, 6) — it shows you think in edge cases.

### (b) Rule / checklist AC — for tabular or non-behavioural needs

```
AC1. Break dashboard shows, per row: account, counterparty, currency,
     amount, value date, age in days, owner, status.
AC2. Default filter = open breaks, value date = today.
AC3. Sort default = age descending.
AC4. Export to CSV includes all rows currently filtered, max 100k rows.
AC5. p95 page load < 3s at 50,000 breaks.
AC6. Role-based access: Analysts see own + unassigned; Supervisors see all.
```

Best for: field lists, permissions matrices, performance budgets, data-retention rules, report contents.

### (c) Plain-language bullets — for simple, single-outcome stories

```
- The confirmation file is produced by 17:00 local time each business day.
- If the file is late, an alert fires to the ops distribution list.
- The file contains every trade with status CONFIRMED for that value date.
```

Best for: SLAs, simple enablement, internal tooling. **Weakest of the three** — use only when behaviour is genuinely unconditional.

---

## 4. Good vs bad — side by side

| ❌ Bad | Why | ✅ Better |
|---|---|---|
| "User should be able to filter breaks easily." | "Easily" isn't testable | "Given 5,000 breaks, when I apply age bucket 6+, then only breaks with age ≥ 6 days are returned, and the count label updates." |
| "Then the API returns 200." | Implementation, not behaviour | "Then the break status is updated and visible to the supervisor within 2 seconds." |
| "Given a trade, when I validate it, then it validates correctly." | No data, no observable | "Given a trade missing settlement instructions, when validation runs, then the trade is rejected with code `MISSING_SSI`." |
| "Then the screen looks good and is responsive." | Subjective + compound | Split: "Then all columns are visible at 1280px width" + "Then p95 load < 3s at 50k rows". |
| 14 `AND`s in one Then | Multiple behaviours | Split into 3 scenarios. |
| "Then the system should probably flag it." | "Should probably" = no decision | "Then the system flags it as `PENDING_REVIEW`." |

**Rule:** if you can't write a failing test for it, it isn't an acceptance criterion — it's a hope.

---

## 5. Covering the negative and the boundary

Interviewers use AC questions to check whether you think beyond the happy path. Use this checklist:

```
FOR EVERY STORY, ASK:
  ┌─ Happy path ────────────── one clean scenario
  ├─ Alternative path ─────── valid but different route (e.g. manual override)
  ├─ Error / exception ────── bad input, missing data, downstream down
  ├─ Boundary ─────────────── 0, 1, max, max+1, exactly-on-cutoff
  ├─ Permission ───────────── each role that can/can't act
  ├─ Idempotency ──────────── same request twice (double-submit)
  ├─ Volume / performance ─── realistic peak data
  └─ Audit / regulatory ───── what must be recorded and retained
```

Worked boundary example (settlement cut-off):

```gherkin
Scenario Outline: Settlement instruction cut-off
  Given a trade with intended settlement date <isd>
  And the instruction is received at <time> on <received>
  Then the instruction is <result>

  Examples:
    | isd         | received | time  | result   |
    | 2026-06-15  | 2026-06-13 | 15:59 | ACCEPTED |
    | 2026-06-15  | 2026-06-13 | 16:00 | ACCEPTED |   ← boundary inclusive
    | 2026-06-15  | 2026-06-13 | 16:01 | REJECTED |
    | 2026-06-15  | 2026-06-14 | 10:00 | REJECTED |   ← after cut-off date
```

---

## 6. AC for non-functional requirements

Make them numbers, with a measurement condition.

| NFR | Weak AC | Strong AC |
|---|---|---|
| Performance | "Fast" | "p95 API latency < 300ms at 50 rps; batch of 100k breaks completes < 20 min" |
| Availability | "Always up" | "99.9% monthly uptime; RTO 1h, RPO 15min for the recon service" |
| Security | "Secure" | "Only role `RECON_SUPERVISOR` can approve write-off; all access attempts logged to immutable audit" |
| Auditability | "Auditable" | "Every field change stores before/after, user, timestamp; retained 7 years; exportable to CSV" |
| Data quality | "Accurate" | "Position recon auto-match rate ≥ 98% on the golden dataset; zero unmatched caused by known static-data gaps" |

---

## 7. AC for regulatory stories (Broadridge-relevant)

Structure: **obligation → control → evidence**.

```gherkin
Feature: Best-execution evidence (MiFID II Art. 27)

  Scenario: Capture and retain execution venue data
    Given an equity order executed on a trading venue
    When the execution report is received
    Then venue MIC, price, quantity and timestamp are stored with the execution
    And the record is retained for 5 years (7 on request)
    And the record is retrievable by order id for 5 years
    And the daily best-execution report includes this execution
```

> **Interview line:** "For regulatory stories I write AC against the *evidence*, not the intention. A regulator doesn't accept 'we intended to block it' — they want the log line, the reason code and the retention period."

---

## 8. AC → automation (why it matters commercially)

```
 GWT scenario  ──►  step definitions  ──►  automated regression suite
        (BDD: Cucumber / SpecFlow / Behave)
                        │
        ┌───────────────┴───────────────┐
        │ benefit: living documentation  │
        │ benefit: regression safety net │
        │ benefit: PO and QA share a     │
        │          single source of truth │
        └───────────────────────────────┘
```

**Be honest in interview:** "I write GWT in a style that *can* be automated, but I don't force automation on every scenario — the cost/benefit depends on regression risk. For settlement-date logic I absolutely automate; for one-off UI layout I don't."

---

## 9. The 3 Amigos

| Amigo | Brings | Catches |
|---|---|---|
| **PO / BA** | Intent, value, business rules | Ambiguity, missing "why" |
| **Developer** | Feasibility, design, data model | Impossible/unclear AC |
| **QA / tester** | Testability, edge cases | Missing negative paths, untestable wording |

**Cadence:** before refinement or as part of it, 15–30 min per story, AC drafted live on the whiteboard. Output: agreed scenarios, shared understanding, no hand-off.

> **Interview line:** "The 3 Amigos is the cheapest defect-prevention tool I have — most of my bad stories die there, before a line of code."

---

## 10. Rapid-fire

| Question | Answer |
|---|---|
| Who writes AC? | PO accountable; co-created with dev + QA (3 Amigos) |
| How many per story? | As few as needed to be unambiguous — usually 2–6 scenarios |
| Can AC change mid-sprint? | Only via the PO, and only if the sprint goal survives; otherwise re-plan |
| AC vs test cases? | AC = acceptance conditions; test cases = exhaustive execution steps including negatives |
| AC vs DoD? | Per-story behaviour vs standing quality bar |
| What if a story has no AC? | It isn't ready — don't pull it into a sprint |
| GWT vs checklist? | GWT for conditional behaviour; checklist for field lists/permissions/NFRs |
| What makes AC bad? | Untestable words ("fast", "user-friendly"), implementation detail, compound assertions |
