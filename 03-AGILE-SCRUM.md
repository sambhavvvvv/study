# 03 — Agile & Scrum

> **One-liner:** "Scrum is a lightweight framework for delivering value in short, fixed cycles under uncertainty — three roles, five events, three artefacts, and an empirical loop of transparency, inspection and adaptation."

---

## 1. Agile vs Scrum vs everything else

```
 AGILE  = values + principles (the "why")            ── umbrella
   ├── SCRUM      = framework: roles/events/artefacts (most common)
   ├── KANBAN     = flow system: visualise, limit WIP, measure cycle time
   ├── XP         = engineering practices: TDD, pairing, CI
   ├── LEAN       = eliminate waste, optimise flow
   └── SAFe/LeSS/Nexus = scaling frameworks
```

**Agile Manifesto — 4 values (memorise the pairs):**

| We value | …over |
|---|---|
| Individuals and interactions | processes and tools |
| Working software | comprehensive documentation |
| Customer collaboration | contract negotiation |
| Responding to change | following a plan |

*(That is: the right side still has value — it isn't "no documentation", it's "less, and later".)*

**12 principles, compressed to 6 you'd actually quote:**
1. Satisfy the customer through early and continuous delivery of valuable software.
2. Welcome changing requirements, even late — harness change for competitive advantage.
3. Deliver working software frequently (weeks, preferring shorter).
4. Business people and developers work together daily.
5. Working software is the primary measure of progress.
6. Simplicity — maximising the work *not* done — is essential.

---

## 2. Scrum in one diagram

```
                        ┌──────────────────────────────────────────────┐
                        │            PRODUCT BACKLOG                   │
                        │  ordered, refined, DEEP                      │
                        │  (PO owns ORDER — one owner, one order)       │
                        └───────────────┬──────────────────────────────┘
                                        │  Sprint Planning
                                        ▼
   ┌─────────────────────────────────────────────────────────────────────────┐
   │  SPRINT (fixed, 1–4 wks)                                                 │
   │                                                                         │
   │   SPRINT BACKLOG  ──►  Daily Scrum  ──►  Increment (usable, done)        │
   │   (plan: what + how)     15 min/day         │                            │
   │                                            ▼                            │
   └──────────────────────────────────────► Sprint Review ──► Sprint Retro   │
                     feedback / new insight        │                │        │
                                                   ▼                ▼        │
                                        updated backlog      process tweaks   │
                                                   └──────► next sprint ◄────┘
```

---

## 3. The three roles

| Role | Accountability | Owns | Not responsible for |
|---|---|---|---|
| **Product Owner** | Maximising value of the product & the work of the team | Product Backlog: content, order, clarity; the *what* and *why* | How the team builds it; estimates; capacity plan |
| **Scrum Master** | Effectiveness of the team & Scrum process | Removing impediments, coaching, facilitation, protecting the sprint | Being the team's project manager or the PO's admin |
| **Developers** (team) | Delivering a done, usable increment each sprint | Sprint Backlog, technical decisions, estimates, quality | Deciding priority; negotiating scope downward alone |

> **Interview line:** "The PO is one person, not a committee — not because one person has all the answers, but because *one* person must have final ordering authority or the backlog becomes a negotiation forum."

**Three pillars:** Transparency · Inspection · Adaptation.
**Five values:** Commitment · Focus · Openness · Respect · Courage.

---

## 4. The five events (with timeboxes for a 2-week sprint)

| Event | Timebox (2 wk) | Purpose | PO's role | Output |
|---|---|---|---|---|
| **Sprint** | 2 weeks | Container for the other four | Protect the goal; stay available | Increment |
| **Sprint Planning** | ≤ 4 h | Agree *what* (goal + items) and *how* | Bring ordered backlog, sprint goal, answer "why" | Sprint Goal + Sprint Backlog |
| **Daily Scrum** | 15 min | Inspect progress toward the goal, adapt plan | Attend as observer/participant — **not** a status meeting for the PO | Updated plan |
| **Sprint Review** | ≤ 2 h | Inspect the increment with stakeholders, adapt backlog | Accept/reject increment; gather feedback; re-order backlog | Revised backlog, stakeholder feedback |
| **Sprint Retrospective** | ≤ 1.5 h | Inspect process & people | Contribute; don't dominate; own PO-side actions | Improvement actions |

**Timebox pattern:** Planning 8h, Review 4h, Retro 3h for a 4-week sprint → halve for 2 weeks.

---

## 5. The three artefacts and their commitments

| Artefact | Commitment | Definition |
|---|---|---|
| **Product Backlog** | **Product Goal** | Ordered list of everything that might build the product |
| **Sprint Backlog** | **Sprint Goal** | Selected items + plan for delivering them |
| **Increment** | **Definition of Done** | The sum of completed work; must be usable |

```
Product Goal  ── long-term target state (quarters)  ── gives the backlog direction
Sprint Goal   ── one sentence, outcome-shaped       ── gives the sprint a reason
Definition of Done ── quality gate for "done"       ── prevents fake-done
```

**Writing a Sprint Goal (interview gold):** outcome, not a list.
- ❌ "Deliver stories 12, 13, 14."
- ✅ "Analysts can triage a day's breaks without leaving the dashboard."

---

## 6. Backlog refinement (the PO's real craft)

| Aspect | Guidance |
|---|---|
| Cadence | Weekly, ~1h, or 5–10% of team capacity |
| Goal | Next 1–2 sprints **Ready**; top of backlog clarified; bottom pruned |
| Method | DEEP review, 3 Amigos on top items, split large items, re-order |
| Agenda | 10m review top-of-backlog order → 35m walk new stories → 10m split/estimate → 5m actions |
| Output | Right-sized items with AC, agreed order, estimates on top ~2 sprints |

**DEEP** (Roman Pichler): **D**etailed appropriately · **E**stimated · **E**mergent · **P**rioritised.

```
 Backlog shape (triangle of detail)
 ┌────────────────────────────┐  ← next sprint: full AC, estimated, ready
 ├──────────────────────────┤    ← next 2–3 sprints: rough AC, roughly sized
 ├────────────────────────┤      ← later: epic-level, one-liner
 ├──────────────────────┤        ← ideas / parking lot: title only
 └────────────────────┘
   Refine top-down; never detail the whole backlog
```

---

## 7. Definition of Ready / Definition of Done

| DoR (entry) | DoD (exit) |
|---|---|
| Persona + value stated | Acceptance criteria met |
| AC written & agreed (3 Amigos) | Code reviewed & merged |
| Fits in one sprint | Automated tests pass; coverage gate met |
| Dependencies identified/resolved | Deployed to staging/production |
| Testable; data/access available | Docs/release notes updated |
| Estimated by the team | Security & performance checks passed |
| UX/design attached (if UI) | PO has accepted the increment |

**Caution:** a DoR is a *conversation aid*, not a gate to punish the team. Too rigid a DoR stalls flow; too loose floods the sprint with unknowns.

---

## 8. Estimating & forecasting

| Concept | Meaning | Notes |
|---|---|---|
| **Story points** | Relative size (effort+complexity+risk+uncertainty) | Team-specific; never compare velocity across teams |
| **Planning poker** | Simultaneous reveal to avoid anchoring | Discuss outliers, re-vote once |
| **T-shirt / bucket sizing** | Coarse sizing for epics | Fast triage |
| **Velocity** | Points completed per sprint (trailing 3–6 sprints) | A *forecast input*, not a target |
| **Cycle time** | Start → done for one item | Better for Kanban/flow |
| **Lead time** | Request → done | What customers feel |
| **Throughput** | Items per period | Robust to re-estimation |
| **Burn-down / burn-up** | Remaining work / cumulative done | Burn-up shows scope change honestly |

```
 Velocity (last 5 sprints):  34, 38, 31, 40, 37   → range 31–40, mean 36
 Next sprint forecast:       ~34–38 pts (not "36 exactly")
 Capacity adjust:            minus 2 days leave, minus 1 day support rota
```

> **Interview line:** "I quote velocity as a range and I re-forecast at every review. If someone asks for a date, I give a confidence level and say what would have to be true for it."

---

## 9. Scrum vs Kanban vs Scrumban

| | Scrum | Kanban | Scrumban |
|---|---|---|---|
| Cadence | Fixed sprints | Continuous flow | Flow with optional cadence |
| Change mid-cycle | Discouraged | Allowed (capacity permitting) | Limited, by policy |
| Roles | PO/SM/Devs | None prescribed | PO + flow manager |
| Key metric | Velocity, sprint goal | Cycle time, WIP, throughput | Both |
| Best when | Product discovery, unclear scope | Operational/support work, steady inflow | Ops-heavy product teams |
| Broadridge fit | Feature delivery | Recon/ops support queues, BAU | Hybrid — very common in practice |

**If asked "would you use Scrum for a recon ops team?"** → "Probably Kanban for the BAU break queue — arrival is unpredictable and you can't batch a same-day fail — and Scrum for the platform build. A hybrid is normal; the point is to match the method to the *type of work*."

---

## 10. Scaling (know the names, one line each)

| Framework | Shape | Vocabulary |
|---|---|---|
| **SAFe** | Portfolio → ART → Team; quarterly PI Planning | PI, ART, WSJF, Feature, Enabler |
| **LeSS** | One product, many teams, one backlog, one PO (with area POs) | Requirement areas |
| **Nexus** | 3–9 Scrum teams + Nexus Integration Team | Integration team |
| **Spotify model** | Squads / Tribes / Chapters / Guilds | Not a framework, an org pattern |

**PI Planning in 30 seconds:** "Every 8–12 weeks the train's teams plan together, produce a programme board, identify dependencies and risks, and commit to PI objectives. As a PO I bring a prioritised feature backlog, negotiate dependencies, and leave with team objectives aligned to the product goal."

---

## 11. Metrics that matter vs vanity metrics

| Good | Why | Vanity / dangerous |
|---|---|---|
| Cycle time, lead time | Predictability | Velocity as a target (Goodhart) |
| Escaped defects | Quality in the wild | "Story points delivered" |
| Change failure rate / DORA | Delivery health | Utilisation % |
| Sprint goal success rate | Focus & outcome | Individual velocity comparisons |
| Adoption / task completion | Real value | Lines of code |
| Break auto-match %, MTTR | Domain outcome | Number of tickets closed |

**DORA four:** deployment frequency, lead time for change, change failure rate, mean time to restore.

---

## 12. Failure modes you should be able to diagnose

| Symptom | Root cause | PO action |
|---|---|---|
| Team always "almost done" at review | Stories too big; DoD not enforced | Split smaller; enforce DoD |
| Sprint scope changes daily | No sprint goal; weak PO | Write an outcome goal; say no |
| Stakeholders bypass PO | PO seen as admin | Publish decisions; own the roadmap narrative |
| Refinement never happens | No protected time | Book it; 5–10% capacity |
| Retro actions never land | No owner/date | Max 2 actions, named owner |
| Velocity used as a whip | Management misuse | Reframe to forecast + outcomes |
| "Agile" but big-bang releases | Org constraint | Surface as an impediment; slice releases |

---

## 13. Elevator answers

**"What is Scrum?"** → framework, 3-5-3, empirical loop, purpose = deliver value under uncertainty with short feedback cycles.

**"What's the difference between Scrum and Agile?"** → Agile is the values/philosophy; Scrum is one concrete framework that implements it. You can be agile without Scrum.

**"Why fixed-length sprints?"** → rhythm creates predictability and a forcing function for slicing; it bounds risk and makes feedback regular.

**"What does 'done' mean?"** → DoD: potentially shippable, tested, reviewed, documented to our standard — agreed by the team, and the same for every story.
