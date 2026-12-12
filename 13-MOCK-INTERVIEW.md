# 13 — Mock Interview, STAR Bank & Day-Of

---

## 1. The 60-minute mock (do this out loud, timed)

| Min | Segment | Your job |
|---|---|---|
| 0–3 | Intro | 90-second story: present → proof → why Broadridge |
| 3–10 | PO craft | Story, AC, GWT — *write one live* on paper |
| 10–18 | Scrum mechanics | Planning, refinement, sprint goal, velocity, DoR/DoD |
| 18–28 | Domain | Trade lifecycle, clearing vs settlement, T+1, recon |
| 28–36 | Prioritisation | "How do you prioritise?" + a conflict scenario |
| 36–48 | Behavioural | 2 STAR stories — one failure, one influence |
| 48–55 | Case | "Here's a vague ask — break it into slices" |
| 55–60 | Your questions | 3 questions, then close |

**Score yourself after:** did you *structure first*? Did you quantify? Did you ever say "I don't know, I'd validate"? Did every answer end in a decision?

---

## 2. 90-second self-introduction (adapt, don't memorise verbatim)

> "I'm a Product Owner with **[X]** years, mostly in **[post-trade operations / wealth platforms / regulatory reporting]**.
>
> Right now I own **[the backlog for X]** — **[one sentence on what that means in practice: "a squad of six covering trade capture and recon for a mid-size broker"]**. The piece of work I'm proudest of is **[one outcome + number]** — we took **[manual process]** and cut **[metric]** by **[Z%]**, which mattered because **[business consequence: fewer fails, faster close, fewer client queries]**.
>
> Before that I was **[BA / ops analyst]**, which is where I learned this from the inside — I've been the person fixing the breaks at 7am, so I know what "the system is wrong" actually costs.
>
> I'm here because Broadridge's problems are structural rather than cosmetic: a good decision about reconciliation or settlement changes how an entire market operates. That's a much higher leverage per decision than most product roles, and it rewards the thing I'm good at — being rigorous about correctness and edge cases without losing sight of the outcome."

**Delivery notes:** 3 paragraphs, ~200 words, slow down at the number, stop talking after "outcome." Don't add your life story.

---

## 3. STAR story bank — build 6, reuse everywhere

Fill each row with **one real story**. Six is enough to cover 90% of behavioural questions.

| # | Theme | Story hook (yours) | Metric |
|---|---|---|---|
| 1 | **Prioritisation under conflict** | Two stakeholders, competing demands, you published a trade-off | Cycle time / date held |
| 2 | **Saying no / protecting quality** | Stakeholder wanted scope mid-sprint | Defects / sprint goal hit |
| 3 | **Failure / mistake** | Over-scoped release or missed edge case | What changed in your process |
| 4 | **Influencing without authority** | Got ops/eng/compliance to align on a change | Adoption % |
| 5 | **Ambiguity → clarity** | Vague ask turned into a sliced backlog | Shipped in N sprints |
| 6 | **Measurable process improvement** | Recon or onboarding automation | Auto-match % / hours saved |

### STAR template

```
S — Situation   (1 sentence: context + stakes)
T — Task        (1 sentence: what I was accountable for)
A — Action      (3 bullets, "I" not "we", including the trade-off I made)
R — Result      (1 number, plus the business consequence)
L — Learning    (1 sentence: what I'd do differently / what I institutionalised)
```

**Worked example (theme 1):**

> **S** — "Two months before a regulatory go-live, sales committed a client-specific reporting feature to our biggest account, while compliance needed the same squad for the actual filing."
> **T** — "I had one squad and two 'must-haves' — the classic situation where the priority conflict hadn't actually been decided."
> **A** — "I quantified both: filing failure risk versus renewal value, using cost of delay. Then I gave both sponsors three options — a thin version of the client feature, a deferral with a date, or an escalation — rather than choosing silently. And I wrote the decision down so it wouldn't be re-litigated."
> **R** — "We shipped the compliance filing on time and a reduced client feature a sprint later. Neither sponsor felt overruled, because they'd chosen the trade-off themselves."
> **L** — "I now put the cut line on the page in every prioritisation conversation. Most 'we need both' problems are unmade decisions, not impossible ones."

---

## 4. Case exercise framework (for "here's a vague request")

```
1. CLARIFY THE PROBLEM      Who hurts? What do they do today? What does "better" mean?
2. QUANTIFY                 Volume, frequency, cost per instance, error rate, value at risk
3. FIND THE REAL CONSTRAINT Is it data, process, regulation, or capacity?
4. SLICE                    Thinnest vertical slice with demonstrable value (SPIDR)
5. DEFINE SUCCESS           One metric that should move, and its baseline
6. NAME THE RISK            What would make this the wrong thing to build?
```

**Say out loud:** "Before I design anything I'd want to know what the current cost of this problem is — otherwise I can't tell whether the fix is worth building."

**Worked mini-case — "automate settlement fail prediction":**

| Step | Answer |
|---|---|
| Problem | Fails are discovered too late, penalties accrue, ops firefight |
| Quantify | Fails/month, penalty accrual, average fix time, % predictable from existing signals |
| Constraint | Signal availability (SSI completeness, stock availability, counterparty history) |
| Slices | (1) risk score on settlement queue → (2) explainability → (3) pre-emptive alerts → (4) suggested actions → (5) feedback loop on whether the intervention prevented the fail |
| Success | Fail rate ↓ X%, penalty accrual ↓ Y%, prediction precision ≥ Z% |
| Risk | Score becomes a self-fulfilling excuse ("it was flagged, so we ignored it") — mitigate with unexplained-fail review |

---

## 5. Questions to ask them (pick 3)

1. "How do you split PO time between regulatory-driven work and platform modernisation — and is that split explicit in capacity planning?"
2. "For post-trade, what does 'done' look like when a defect is a market event? How does the Definition of Done change at industry scale?"
3. "Where does the wealth platform roadmap get driven by client-specific asks versus multi-tenant investment?"
4. "Does tokenisation reduce the need for reconciliation, or change what needs reconciling?"
5. "What separates a good PO from a great one on this team six months in?"
6. "What's the biggest source of unplanned work for the squad today?"

---

## 6. Red flags to avoid

| Don't | Do instead |
|---|---|
| Recite frameworks without applying them | Name it, then say where it breaks |
| "As a user…" | Name a real persona |
| Claim precision you don't have | Give a range and the assumption behind it |
| Blame stakeholders or previous employers | Describe the system that caused it |
| Talk about "we" for your achievements | "I decided / I proposed / I shipped" |
| Pretend to know Broadridge's internals | "I'd expect X — I'd validate with ops" |
| Answer a domain question with a process answer | Answer the domain question, then add the product angle |
| Over-answer (3+ minutes) | 60–90 seconds, then "want me to go deeper?" |
| No questions at the end | Always 3 |

---

## 7. Day-of checklist

**Night before**
- [ ] Re-read `12-CHEATSHEETS.md` only. Nothing new.
- [ ] Draw trade lifecycle + recon flow from memory once, on paper.
- [ ] Skim the latest Broadridge earnings headline (broadridge-ir.com).
- [ ] Charge laptop/phone; note the interviewer names and time zone.

**Morning**
- [ ] Say the 90-second intro out loud twice.
- [ ] Say the five loaded sentences (`12-CHEATSHEETS.md` §8).
- [ ] Have paper + pen for drawing the lifecycle (doodling a diagram while answering looks expert).
- [ ] One glass of water. Don't over-caffeinate.

**In the room / on the call**
- [ ] Ask for the interviewer's context first: "What does the team own today?" — it lets you tailor every answer.
- [ ] When asked something you don't know: "I don't know — here's how I'd find out, and here's what I'd do meanwhile."
- [ ] Draw. A whiteboard lifecycle or a 2×2 for prioritisation beats three paragraphs.
- [ ] End with: "Is there anything in my answers you'd like me to go deeper on?" — it invites the objection so you can address it.

---

## 8. Last-minute 30-minute warm-up

| Min | Drill |
|---|---|
| 0–5 | Draw the trade lifecycle from memory. Label front/middle/back and T/T+1. |
| 5–10 | Write one user story + 3 GWT scenarios for a recon break dashboard. |
| 10–15 | Say the prioritisation answer (gates → WSJF → hygiene → spike → publish cut line). |
| 15–20 | Say the recon answer (extract → normalise → match → split → investigate → resolve → report; volume vs value). |
| 20–25 | Two STAR stories out loud, timed at 90 seconds each. |
| 25–30 | Broadridge numbers: $6.9bn, $4.5bn recurring, ICS/GTO, DLR $397bn/day, 15/15 wealth. |

---

## 9. If it goes badly

Three recovery moves:
1. **"Let me restructure that"** — pause, restart with a frame. Better than rambling.
2. **"What I'd actually do is…"** — convert a theoretical answer into a decision.
3. **"Can I ask what you're testing for with that question?"** — legitimate, and it lets you answer the real question.

And after: send a short thank-you note referencing **one specific thing** they said, and one thought you had after the call. Specificity is the whole game.
